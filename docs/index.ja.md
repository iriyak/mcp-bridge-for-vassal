> この Markdown 版は https://iriyak.github.io/mcp-bridge-for-vassal/index.html から作っています。見出しの {#id} は、その節の URL(https://iriyak.github.io/mcp-bridge-for-vassal/index.html?lang=ja#id)に使えます。
> English: https://iriyak.github.io/mcp-bridge-for-vassal/index.md

(Windows x64) (非公式)

# MCP Bridge for VASSAL (Beta)

Claude を VASSAL につなぐと、遊びの相棒になります。盤上のことを調べて答えてもらい、頼めば代わりに操作してもらえます。コンピュータ対戦相手でも、エミュレーターでも、VASSAL の代わりでもありません。

[リリースをダウンロード](https://github.com/iriyak/mcp-bridge-for-vassal/releases)

## これは何をするものですか {#what}

MCP Bridge for VASSAL は、あなたが選んだ AI アシスタント(Claude)が、動いている VASSAL のゲームを見られるようにし、頼まれれば、手でできることを代わりにしてくれる、非公式のプラグインです。マップと駒の一覧、スクリーンショット、ゲームのジャーナルの読み取り、駒の移動、ツールバーのボタン、Text Label の変更ができます。向かいに座る相手ではなく、肩越しにのぞいてくれる、物知りな助手だと考えてください。

## どんなものとは違うのですか {#whatnot}

- コンピュータ対戦相手ではありません。どちらの側も指さず、自分で手を選ぶこともしません。プレイヤーはあなたのままです。
- エミュレーターでも、VASSAL の代わりでもありません。いつも使っている VASSAL Player の中で、あなたのモジュールとセーブデータのまま動きます。
- 対戦相手の伏せた駒やカードは見えません。自分のプレイヤーから隠れている駒は hidden と返り、操作もしません。デッキの中身は並べず、枚数だけです。
- 設計上、モジュールのファイルやセーブデータは書き換えません。動いているセッションの中で、プレイヤーのように操作します。VASSAL の設定フォルダに、撮ったスクリーンショットとゲームのジャーナルが少し残ります。

安全性、データの行き先、隠れた情報、確認したこと・していないことは、[FAQ](https://iriyak.github.io/mcp-bridge-for-vassal/faq.ja.md) を参照してください。

## どうして作ろうと思ったのですか {#why}

私が欲しかったのは、VASSAL をよく知っている自分専用のアシスタントを、Claude に務めてもらうことです(その知識は、パッケージに同梱の Skill が担います)。コンピュータ対戦相手を作っているのではありません。作っているのは、実行中の VASSAL の中にある生きたオブジェクトのインスペクター(操作もできます)で、その窓口として MCP ツールと CLI の 2 つを切り出しました。対話できるライブのインスペクターのように、Claude を通じて VASSAL のほうから自分に近づいてきてくれます。きっかけは、Apple の Knowledge Navigator のビデオと、[Blender MCP](https://github.com/ahujasid/mcp-for-blender) です。同じものが VASSAL にも欲しいと思いました。

Claude と一緒に作りました。何を作るかは私が決め、実際のゲームで手で試しました。信用してほしいと頼むより、何を確かめ、何を確かめていないか([FAQ](https://iriyak.github.io/mcp-bridge-for-vassal/faq.ja.md) を参照)をお見せしたいと思っています。

## 内部の仕組みはどうなっているのですか {#how}

Bridge(VASSAL のプラグイン、`.vmdx`)が、VASSAL Player の中で `127.0.0.1` にトークン付きのポートを開きます。MCP サーバー(Claude Desktop の拡張として配布)と CLI(コマンドラインツール)がそこに話しかけ、Claude は 24 個の MCP ツールでゲームを扱えます。操作は人が使うのと同じコードを通るので、オンライン対戦では他のプレイヤーにも、ふつうの移動と同じように見えます。対戦相手からは、自分の手と区別できません。誰かと対戦するときに使うなら、相手に伝えておくことを勧めます。

AI は、途中で切れた一覧を全体だと思い込み、見えていない駒がないものとして振る舞ってしまうことがあります。それを防ぐため、ブリッジが返す一覧には、すべてが入っているかどうかと、切れている場合は全部で何件あるかを必ずつけています。Claude は「これで全部」と「まだ見ていない分がある」を区別でき、残りを取りに行けます。

![構成図: 入口は 3 つ。① Claude Desktop から MCP over stdio、② 別の PC の MCP ホストから Streamable HTTP、③ コマンドラインツールから直接。いずれも 127.0.0.1 の TCP で、独自の JSON-RPC 風プロトコルにより VASSAL Player の中のブリッジに届く。](https://iriyak.github.io/mcp-bridge-for-vassal/architecture-ja.png)

入口は 3 つ: ① MCP over stdio、② 別の PC から MCP over Streamable HTTP、③ MCP サーバーを通らないコマンドラインツール。どれも同じブリッジに届きます。

## 環境要件 {#need}

- VASSAL 3.8.x(3.8.2 で 0.5.0-beta3 まで確認、0.5.0-beta4 は 3.8.4 で確認)と、ゲームのモジュール。
- Windows x64(Windows 11 で確認)。macOS 版はまだ公開していません。
- `.mcpb` 拡張を入れるための Claude Desktop。Claude Code なら、代わりにコマンドラインツールを使えます。

## インストール概要 {#install}

1. [リリースのページ](https://github.com/iriyak/mcp-bridge-for-vassal/releases)から zip をダウンロードし、SHA-256 を確かめます。
   ```
   Get-FileHash .\vassal-mcp-plugin-<version>-win-x64.zip -Algorithm SHA256
   ```
   結果を、リリースのページの `SHA256SUMS` と比べます。
2. zip を展開します。`plugin/vassal-mcp-bridge.vmdx` を `%APPDATA%\VASSAL\plugins` に置き、VASSAL Player を再起動します。
3. Claude Desktop で `.mcpb` ファイルを入れます(設定の「拡張機能」)。手で登録してもかまいません。そのあと Claude Desktop を完全に終了して、起動し直します。
4. `skills/` の 2 つの skill を Claude に取り込みます。この手順は省かないでください。Claude にツールの使い方を教えるものです。
5. VASSAL Player でゲームを開き、Claude に「マップに何がある?」と聞いてみます。

手順の全文は、zip に英語版(`INSTALL.en.md`)と日本語版(`INSTALL.md`)の両方が入っています。どちらもオンラインでも読めます: [INSTALL.en.md](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/INSTALL.en.md)(英語)、[INSTALL.md](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/INSTALL.md)(日本語)。

## 試される前にご一読ください {#read}

- **ベータ版です。** まだサポートしていない機能があります。今後のバージョンで、互換性を保たない変更(ツール名、引数、出力の形式、設定の変更など)を行うことがあります。
- **実行ファイルに署名はありません。** Windows の SmartScreen が「発行元不明」と出すことがあります。SHA-256 を確かめたうえで、ご自身で判断してください。
- **ウイルス対策の確認。** 2026-12-21 に、2 つの実行ファイルを VirusTotal にアップロードしました。どちらも 67 エンジン中 1 つ(Gridinsoft (no cloud)、汎用のヒューリスティックの名前 `Trojan.Heur!.02A54023`)が検出し、残りの 66 は何も報告しませんでした。これは、どちらの証拠にもなりません。SHA-256 を照合して、報告をご自身で読んでください: [server](https://www.virustotal.com/gui/file/fce121699273c74bd360e666d386afd770a3267b79e50fe5df052cddf888029e)、[CLI](https://www.virustotal.com/gui/file/48dc0901db1c5472c3e5c282cd1ab47391ccae9306cde37c8ea2ab846c5e8691)。
- **任意の HTTP 入口** (LAN 内の別の PC から使うため)は、Bearer トークンつきの平文の HTTP です。トークンを持つ人は駒を動かせます。信頼できる LAN だけで使ってください。既定ではオフです。
- **ゲームのデータの行き先。** アシスタントが読んだ内容(駒の一覧、スクリーンショット、ゲームのログ)は、つないだ AI サービス(ここでは Claude)に、そのサービスの規約のもとで渡ります。チャットに貼ったのと同じ扱いです。ブリッジ自身は、どこにも送りません。詳しくは [FAQ](https://iriyak.github.io/mcp-bridge-for-vassal/faq.ja.md#safety) を参照してください。
- **出力の言語。** ツールの結果と CLI の出力は、今のところ日本語です。

## コメントの送付先 {#feedback}

[Issue](https://github.com/iriyak/mcp-bridge-for-vassal/issues) を立ててください。あると助かる情報: `BUILD-INFO.txt` の最初の数行、Windows のビルド、`vassal-mcp-cli ping` と `vassal-mcp-cli info` の出力、使い方(Claude Desktop、Claude Code、HTTP)。HTTP のトークンは貼らないでください。日本語でも英語でもかまいません。

GitHub リポジトリ(リリース、Issue、導入手順): [iriyak/mcp-bridge-for-vassal](https://github.com/iriyak/mcp-bridge-for-vassal)。ソースコードは置いていません。コンセプトをまだ実験中なので、現時点では公開していません。今後公開する予定です。

非公式です。このプロジェクトは VASSAL プロジェクトの一部ではなく、VASSAL プロジェクトが作ったものでも、承認したものでもありません。「VASSAL」はそのプロジェクトの名前です。ゲームのモジュールとその図版は、それぞれの出版社のものです。同梱していません。MIT License([LICENSE](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/LICENSE))。[third-party notices](https://github.com/iriyak/mcp-bridge-for-vassal/blob/main/THIRD-PARTY-NOTICES.md) も参照してください。
