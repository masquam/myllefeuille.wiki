myllefeuille は、wiki様のマークアップを使用する簡易ナレッジマネジメントシステムです。

ナレッジはログイン無しで公開されます。
ユーザーにはの２種類の権限があります。
* ナレッジ作成編集のみの権限
* ユーザーの作成編集も可能な管理者権限

### セットアップ方法：
1. node.js と mongodb （とgit）をインストールします。
1. 任意のディレクトリを用意し、git clone git://github.com/masquam/myllefeuille.git を実行します。
1. myllefeuille ディレクトリにて、 npm install を実行します。
1. HTTPSを使用する場合、証明書と秘密鍵を準備します。
1. config ディレクトリの config.js.sample ファイルを config.js としてコピーし、必要に応じて編集します。
1. config ディレクトリの resource-ja.js.sample ファイルをコピーして resource.js とします。
1. tools ディレクトリにて。 node ./createuser.js を実行して、新規ユーザー(testuser)を作成します。
1. myllefeuille ディレクトリにて、 npm start を実行します。


