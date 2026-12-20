# MCP Bridge for VASSAL 0.5.0-beta4 — Windows (x64) ベータ版 導入手順

English: [INSTALL.en.md](INSTALL.en.md)

VASSAL Player で開いているゲームを、Claude から見たり動かしたりするための部品です。
**非公式の第三者製です。VASSAL の開発元とは関係がなく、承認も支援も受けていません。**
ベータ版なので、**導入できたか・疎通できたか**を確かめていただくのが一番の目的です。

この資料は Windows (x64) 向けです。Windows と macOS で操作が違う箇所には、**【Windows】** **【macOS】** の印を付けてあります(この資料には、Windows (x64) の分だけが入っています)。

## 入っているもの

| 場所 | 内容 |
|---|---|
| `plugin/vassal-mcp-bridge.vmdx` | VASSAL に入れる拡張(ブリッジ)。VASSAL Player の中で動き、Claude 側とやりとりする窓口になります |
| `vassal-mcp-plugin-0.5.0-beta4-win-x64.mcpb` | Claude Desktop に MCP Server を入れる拡張(中に MCP Server の実行ファイルが入っています) |
| `bin/vassal-mcp-cli` | コマンドで VASSAL を操作する CLI。疎通確認と、Claude Code からの利用に使います |
| `skills/*.zip` | Claude に、ツールでできること・できないこと、調べる順番、注意点を教える Skill |
| `LICENSE`、`THIRD-PARTY-NOTICES.md` | このソフトウェアのライセンス(MIT)と、含まれている、またはビルドに使っている第三者のソフトウェアとそのライセンス |
| `BUILD-INFO.txt` | この版の出どころ(不具合の連絡に添えてください) |

Node・bun・JDK などは**要りません**。必要なのは次の 2 つです。

- VASSAL **3.8.2 以上**(beta4 は 3.8.4 で確認。3.8.2 での確認は beta3 まで)
- Claude Desktop(または Claude Code)

## どの使い方にするか

Claude から VASSAL へ届く道は 3 通りあります。使いたいものに合わせて、手順を選んでください。

![Claude が VASSAL Player の中のブリッジへ届く 3 つの道(①②③)](docs/architecture-ja.png)

(画像が表示されない環境では、下の表が同じ内容です。①②③ の番号は、案内ページと同じです。)

| 使い方 | 届く道 | 必要な手順 |
|---|---|---|
| ① Claude Desktop のチャットから使う | MCP Server(stdio) | 1 → 2 → 3 → 4 → 6 |
| ② 別の PC のコーディングエージェントから使う | MCP Server(Streamable HTTP) | 1 → 3 → 5 → 6 |
| ③ Claude Code(同じ PC)から使う。Desktop の Code タブを含む | CLI | 1 → 2(CLI を PATH に入れる) → 4 → 6 |

- 手順 1(VASSAL に拡張を入れる)は、どの使い方でも必要です。手順 6(動作確認)は、どの使い方でも最後に行います。
- CLI は、**VASSAL を動かしている PC の中**でだけ使えます。別の PC からは、MCP Server に HTTP でつなぎます(道 ②、手順 5)。

## 1. 拡張(.vmdx)を VASSAL に入れる

`plugin/vassal-mcp-bridge.vmdx` を、VASSAL の `plugins` フォルダにコピーします。フォルダが無ければ作ってください。

**【Windows】** 場所は `%APPDATA%\VASSAL\plugins`、具体的には `C:\Users\あなたの名前\AppData\Roaming\VASSAL\plugins` です(エクスプローラーのアドレス欄に貼ると開きます。`AppData` は隠しフォルダです)。

- 古い版(`vassal-mcp-bridge-0.x.x.vmdx` など)が入っていたら消してください。2 つ読み込まれます。
- ファイル名は変えないでください(保存ゲームにプラグイン名として記録されるため)。

VASSAL を起動し、**Player でゲームモジュールを開きます**(Editor ではなく Player)。拡張は自動で読み込まれます。

## 2. 疎通確認を行う

Claude を使わずに、VASSAL とブリッジが話せているかを、CLI(`vassal-mcp-cli`)で確かめます。VASSAL Player でモジュールを開いたまま、ターミナルで次を実行します。

**【Windows】** `bin\vassal-mcp-cli.exe` のあるフォルダで PowerShell を開き:

```
.\bin\vassal-mcp-cli.exe ping
.\bin\vassal-mcp-cli.exe info
```

初回に「WindowsによってPCが保護されました」と出たら、「詳細情報」→「実行」を選びます(署名していないためです)。

- `ping` で VASSAL とブリッジの版が出れば、疎通できています。
- `info` で、開いているモジュールの名前などが出れば成功です。
- 「ブリッジが見つかりません」と出たら、VASSAL Player でモジュールを開いているか、手順 1 のコピー先が合っているかを確かめてください。

### Claude Code から CLI を使用する(道 ③、任意)

Claude Code(Claude Desktop の Code タブを含む)から `vassal-mcp-cli` を使うには、実行ファイルを**決まった場所に置いて PATH に入れて**おきます。そうすると、Claude が場所を探し回らずに `vassal-mcp-cli` と呼べ、展開したフォルダを毎回指定する必要もなくなります。

**【Windows】** PowerShell で、展開したフォルダ(`bin` のある場所)から:

```powershell
$dir = "$env:LOCALAPPDATA\Programs\vassal-mcp"
New-Item -ItemType Directory -Force $dir | Out-Null
Copy-Item .\bin\vassal-mcp-cli.exe $dir
$p = [Environment]::GetEnvironmentVariable("Path", "User")
if (($p -split ";") -notcontains $dir) { [Environment]::SetEnvironmentVariable("Path", ($p.TrimEnd(";") + ";" + $dir), "User") }
```

そのあと Claude Desktop を、タスクトレイのアイコンからも終了して(完全に終了して)起動し直し(PATH は起動時に読まれます)、Claude Code に「`vassal-mcp-cli ping` を実行して」と頼んでください。

- 見つからないと言われたら、Claude に「`vassal-mcp-cli` が見つからない。`bin` を展開したフォルダは ●● です」と場所を教えてください。同梱の Skill には、場所が分からないときはディスク全体を探さずに聞く、と書いてあります。
- 毎回の実行許可を省きたいときは、Claude Code の許可ルールに `vassal-mcp-cli` を登録します。
- この使い方では、手順 3(MCP Server の登録)は要りません。Skill(手順 4)は入れてください。

## 3. Claude に MCP Server を登録する

ここで登録するのは、**MCP Server `mcp-bridge-for-vassal`** です。VASSAL の中のブリッジと話し、`vassal_` で始まるツール(地図や駒を見る、駒を動かす、ボタンを押す、操作の記録を読む、など)を Claude に渡します。道 ①(Claude Desktop のチャット)と、道 ②(別の PC から HTTP で使う場合。手順 5)に必要です。CLI だけを使うなら要りません。

登録の方法は 2 つです。

- **Claude Desktop**: `.mcpb` の拡張として入れます(次の節)。
- **Claude Code(手動)**: `.mcpb` が使えないとき、または Claude Code に直接登録したいとき(その次の節)。

### Claude Desktop(.mcpb)

Claude Desktop の「設定」→「拡張機能」を開き、`vassal-mcp-plugin-0.5.0-beta4-win-x64.mcpb` をそこにドラッグ&ドロップします。インストールのダイアログが出るので、内容を確かめて「インストール」を選んでください。

- 「この拡張機能にコンピュータ上のすべてのデータへのアクセス権が付与されます。表示されている開発元情報は Anthropic によって検証されていません」という警告が出ます。署名していない拡張に出る、通常の表示です。この拡張は、同梱の実行ファイルとして自分の PC 上でだけ動き(手順 5 の HTTP を使わない限り)、VASSAL とは 127.0.0.1 で話します。
- 「プラグインをアップロード」の画面(`.zip` `.plugin` `.skill` `.md` だけを受け付ける画面)は別の機能です。`.mcpb` はそこには上げられません。
- 「拡張機能」が見当たらない、または取り込めない場合は、次の「手動で登録する」を使います。

インストールしたら、**Claude Desktop を完全に終了して**起動し直します。**【Windows】** ウィンドウを閉じるだけでなく、タスクトレイのアイコンからも終了してください。設定の「拡張機能」に `MCP Bridge for VASSAL` が「有効」で出ていれば、登録できています。

**0.5.0-beta1 を入れていた方へ**: beta1 の拡張の名前は `VASSAL MCP` でした。名前を変えたため、別の拡張として入ります。先に「拡張機能」から `VASSAL MCP` を削除してください(HTTP の設定とトークンは引き継がれないので、必要なら入れ直します)。

### 手動で登録する(.mcpb が使えないとき、Claude Code)

`.mcpb` は zip です。**【Windows】** 拡張子を `.zip` に変えて展開すると、`server/` の中に実行ファイル(`vassal-mcp-server`)があります。それを好きな場所に置いて、フルパスで指定します。登録する名前は `mcp-bridge-for-vassal` にしてください(.mcpb と同じ名前です)。

**【Windows】** Claude Desktop は `%APPDATA%\Claude\claude_desktop_config.json`(具体的には `C:\Users\あなたの名前\AppData\Roaming\Claude\claude_desktop_config.json`)の `mcpServers` に足します(`\` は JSON では `\\` と重ねて書きます)。

```json
{
  "mcpServers": {
    "mcp-bridge-for-vassal": {
      "command": "C:\\Users\\あなたの名前\\Documents\\vassal-mcp-server.exe"
    }
  }
}
```

Claude Code の場合:

```
claude mcp add mcp-bridge-for-vassal -- "C:\Users\あなたの名前\Documents\vassal-mcp-server.exe"
```

## 4. Skill を入れる

`skills/` の 2 つの zip には、ツールで何ができて何ができないか、どの順で調べ、何に気をつけるか、というこのツールの領域知識が入っています。Claude がツールや CLI を正しく使うために、入れておくことをお勧めします。

- **Claude Desktop(Code タブを含む)**: 画面の「プラグイン」を開き、Skills の追加から「プラグインをアップロード」の画面へ進み、2 つの zip をまとめてドロップして「アップロード」します(「プラグイン」が見えない場合は、組織の設定で無効かもしれません)。**Desktop の Code タブだけで使うなら、`.claude/skills/` へのコピーは要りません**(ここで入れた Skill が、Code タブでも読まれます)。
- **Claude Code(端末で単独に動かす場合)**: zip を展開して、フォルダごと `~/.claude/skills/` に置きます。
- 同じ名前の Skill を 2 か所に入れると、古いほうが使われることがあります。入れ直すときは、両方を新しくするか、片方を消してください。

## 5. 別の PC から使う(道 ②、任意)

別の PC(AI サーバーなど)のコーディングエージェントから、VASSAL を使うための手順です。ふつうの導入には要りません。

### つなぎ方の概要

この場合に使うのは、CLI ではなく **MCP Server への接続**です。CLI は、VASSAL を動かしている PC の中でしか使えません。

```
別の PC(エージェント)  ── HTTP(Streamable HTTP) ──▶  VASSAL を動かす PC
                          http://<IP>:8765/mcp           MCP Server ─ 127.0.0.1 ─▶ ブリッジ ─▶ VASSAL Player
                          Authorization: Bearer <トークン>
```

- **VASSAL を動かす PC 側**で、MCP Server に HTTP でも待ち受けさせます(手順 5-1〜5-4)。待ち受けは、Claude Desktop に入れた拡張(手順 3)の設定でオンにします。Claude Desktop が起動している間だけ開き、終了すると閉じます。MCP Server の起動と終了は、Claude Desktop が管理します(手で起動する方法は、このベータ版では案内しません)。Claude Desktop 自身は、これまで通りこの PC の中(stdio)でつながります。
- **別の PC 側**では、MCP クライアントに、接続先の URL とトークンを設定します(手順 5-5)。
- 通信は暗号化されません(平文)。信頼できる LAN の中だけで使ってください。このトークンを知っている人は、駒を動かせます。

以下は、VASSAL を動かす **Windows** の PC での手順です。前提として、上の手順 1(VASSAL に拡張を入れる)と手順 3(.mcpb の拡張)は済んでいるものとします。

**【Windows】手順 5-1. トークンを決める**

24 文字以上のランダムな文字列を作ります。PowerShell で:

```powershell
$b = New-Object byte[] 24
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
($b | ForEach-Object { $_.ToString('x2') }) -join ''
```

表示された 48 文字を、メモ帳などに控えておきます(相手の PC に設定するときと、次の手順で使います)。**チャットや Claude には貼らないでください。**

**【Windows】手順 5-2. 拡張の設定で、HTTP の待ち受けをオンにする**

1. この PC の LAN 側の IP を調べます。PowerShell で `ipconfig` を実行し、使っているネットワークの「IPv4 アドレス」(例: `192.168.1.2`)を控えます。
2. Claude Desktop の「設定」→「拡張機能」→ `MCP Bridge for VASSAL` →「設定」を開き、次を入れます。
   - `Also listen over HTTP (to use it from another PC)`(HTTP でも待ち受ける): オン
   - `HTTP listen IP`(HTTP の待受 IP): 上で調べた IP(`0.0.0.0` は使えません)
   - `HTTP token (24 or more characters)`(HTTP のトークン): 手順 5-1 の文字列
   - `HTTP port`(HTTP のポート): 変えるときだけ(既定 8765)
   - 設定画面の項目名と説明は、英語で表示されます。
3. Claude Desktop を、タスクトレイのアイコンからも終了して(完全に終了して)起動し直します。設定を変えたら、毎回これが要ります。
4. 待ち受けが開いたかを確かめます。PowerShell で:

   ```powershell
   Get-NetTCPConnection -LocalPort 8765 -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess
   ```

   `LocalAddress` に手順 5-2 の 1 で控えた IP が出れば、開いています。Claude Desktop は拡張を 2 つ起動するので、プロセスが 2 つ見えることがありますが、ポートを持つのは片方です(持っているほうが先に終わると、もう一方が約 15 秒以内に引き継ぎます)。
5. 何も出ないとき(トークンが 24 文字に足りない、ポートが使用中など)でも、Claude Desktop のツールは動きます。理由は、拡張専用のログ `%LOCALAPPDATA%\Claude\Logs\mcp-server-MCP Bridge for VASSAL.log` に出ます。

**【Windows】手順 5-3. ファイアウォールを開ける**

相手の PC の IP **だけ**に、そのポートへの受信を許可します。**管理者として**開いた PowerShell(スタートメニューで PowerShell を右クリック →「管理者として実行」)で:

```powershell
New-NetFirewallRule -DisplayName "MCP Bridge for VASSAL (HTTP)" -Direction Inbound -Protocol TCP -LocalPort 8765 -RemoteAddress <相手の PC の IP> -Action Allow -Profile Private
```

- 管理者でないと失敗します。
- `-Profile Private` は、ネットワークの種類が「プライベート」のときだけ効きます。`Get-NetConnectionProfile` の `NetworkCategory` で確かめてください(「Public」なら、ルールが効きません)。
- 使い終わったら消せます: `Remove-NetFirewallRule -DisplayName "MCP Bridge for VASSAL (HTTP)"`

**【Windows】手順 5-4. 接続を確かめる(この PC からと、相手の PC から)**

JSON をファイル経由で渡します(`curl.exe` に直接渡すと `"` が落ちます)。まず**この PC の PowerShell** で、この PC の中からの確認をします。

```powershell
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}' | Set-Content -Encoding ascii init.json
curl.exe -i -H "Authorization: Bearer <トークン>" -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" --data-binary "@init.json" http://<この PC の IP>:8765/mcp
```

`HTTP/1.1 200 OK` と `serverInfo` が返れば、MCP Server は待ち受けています(401 ならトークンの違い)。確かめたあとは `init.json` を消してください。

次に**相手の PC**(Windows)から、同じものを送ります。ここでも、JSON をファイル(`call.json`)に書いて `--data-binary` で渡します。

```powershell
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}' | Set-Content -Encoding ascii call.json
curl.exe -i -H "Authorization: Bearer <トークン>" -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" --data-binary "@call.json" http://<この PC の IP>:8765/mcp
Remove-Item call.json
```

こちらも `200 OK` なら、ファイアウォールも通っています。つながらないときは、手順 5-3(相手の IP とネットワークの種類)を見直してください。

**【Windows】手順 5-5. 相手の PC のクライアントに設定する**

MCP クライアント(コーディングエージェント)に、次の 2 つを設定します。

- 接続先(Streamable HTTP): `http://<この PC の IP>:8765/mcp`
- ヘッダー: `Authorization: Bearer <トークン>`

Claude Code の場合、`claude mcp add --transport http mcp-bridge-for-vassal http://<IP>:8765/mcp --header "Authorization: Bearer <トークン>"` のような書式になりますが、**この書式は実機で確かめていません**(Claude Code の版で違うかもしれません)。クライアントの名前と版、設定した結果を、あとで教えてください。

## 6. 動作確認

どの使い方でも、最後に行います。VASSAL Player でモジュールを開いた状態で:

- **① Claude Desktop のチャットから**: Claude に話しかけます。
  - 「いま開いているモジュールの情報を教えて」
  - 「地図の一覧を見せて」
  - 「(地図の名前)の画像を撮って」
- **③ Claude Code(CLI)から**: Claude Code に「`vassal-mcp-cli ping` を実行して」、続けて「`vassal-mcp-cli maps` で地図の一覧を見せて」と頼みます。
- **② 別の PC から**: まず手順 5-4 の確認(両方の PC から `200 OK`)、次にコーディングエージェントからツールの一覧を取り、`vassal_get_module_info` を呼びます。

最初はゲームの状態を変えない読み取りだけで試してください。駒を動かす操作もできますが、ベータ版です。**大事な保存ゲームでは試さない**でください(Undo で戻せますが、念のため)。

## 困ったとき

- まず Claude に相談する: 症状(エラーの文面、`vassal-mcp-cli ping` の出力、画面のスクリーンショット)をそのまま貼って聞いてみてください。手順 4 の Skill を入れてあれば、Claude はこのツールの知識(つながらないときの確かめ方を含む)を使って答えられます。
- 疎通しない: 手順 2 の `vassal-mcp-cli ping` の出力を見てください。VASSAL を複数起動していると `ambiguous_bridge` と出ます(1 つにするか、`--pid` で指定)。
- Claude に `vassal_*` のツールが出てこない: Claude Desktop を完全に終了して起動し直したか、設定の「拡張機能」に `MCP Bridge for VASSAL` があるかを確かめてください(手動で登録した場合は、設定ファイルの JSON の書式も)。
- 一覧の結果が「一部」と表示される(`truncated` や `[一部…]`): 件数の上限で切れています。表示に続きの指定(`--offset`)が出ます。数だけ知りたいときは `--group-by` が使えます。
- ツールの結果や CLI の表示は、いまは日本語だけです(多言語対応は予定しています)。

## 連絡していただきたいこと

導入できたかどうか(できなかった場合は、どの手順で、どう表示されたか)と、次をお知らせください。連絡先: https://github.com/iriyak/mcp-bridge-for-vassal/issues

- `BUILD-INFO.txt` の内容(1 行目と commit)
- OS の版(Windows のビルド / macOS の版と、Apple Silicon か Intel か)
- `vassal-mcp-cli ping` と `vassal-mcp-cli info` の出力
- どの使い方(Claude Desktop のチャット / Claude Code の CLI / 別の PC から HTTP)で試したか
- 必要なら、VASSAL の設定フォルダの `errorLog-3.8.x`(x は使っている VASSAL の版)

ブリッジは 127.0.0.1(自分の PC の中)だけで待ち受け、起動ごとの合言葉(トークン)がないと話せません。外部へ通信する機能はありません(手順 5 のように、拡張の設定で「HTTP でも待ち受ける」をオンにしたときだけ、MCP Server が LAN からの接続を受け付けます)。

## 削除するとき

1. VASSAL の `plugins` フォルダ(**【Windows】** `%APPDATA%\VASSAL\plugins`)の `vassal-mcp-bridge.vmdx` を消す。
2. Claude Desktop の「設定」→「拡張機能」から `MCP Bridge for VASSAL` を削除する。手動で登録した場合は、`claude_desktop_config.json` の `mcp-bridge-for-vassal` の項目(Claude Code なら `claude mcp remove mcp-bridge-for-vassal`)を消し、Claude Desktop を再起動する。
3. (CLI を PATH に入れたとき)**【Windows】** `%LOCALAPPDATA%\Programs\vassal-mcp` のフォルダを消し、ユーザーの環境変数 Path から同じパスを外す。
4. (Skill を入れたとき)「プラグイン」の画面から Skill を削除する。`~/.claude/skills/` に置いたものは、そのフォルダを消す。
5. (HTTP を使ったとき)**【Windows】** ファイアウォールのルールを消す: `Remove-NetFirewallRule -DisplayName "MCP Bridge for VASSAL (HTTP)"`(管理者の PowerShell)。
6. このフォルダを消す。
7. (任意)VASSAL の設定フォルダの `mcp-bridge`、`mcp-journal`、`mcp-screenshots` を消す。

## ライセンス

MIT License です。同梱の `LICENSE` を参照してください。含まれている、またはビルドに使っている第三者のソフトウェア(VASSAL、MCP SDK、zod、Bun のランタイムなど)とそのライセンスは、同梱の `THIRD-PARTY-NOTICES.md` にまとめています。
