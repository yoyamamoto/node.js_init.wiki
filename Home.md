## Node.jsのバージョン管理Nodist
#### nodistをインストールする  
https://github.com/nullivex/nodist/releases

#### nodistがインストールされたか確認する
```
nodist -V
```

#### インストール可能なNodeのバージョンを表示する
```
nodist dist
```

#### バージョンを選択してインストール
```
nodist + 6.11.3
```

#### インストールした中から使用するバージョンを選択
```
nodist 6.11.3
```

## Node.jsのパッケージマネージャーNPM（Node.jsと同時にインストールされる）
#### NPMのバージョン確認
```
npm --version
```

#### NPMのアップデート
```
npm update -g npm
```

#### プロジェクトの初期化（カレントディレクトリで）
```
npm init
```
package.jsonが作成される。

#### プロジェクトの復元（カレントディレクトリで）
```
npm install
```
package.jsonに記載されたモジュールがすべてインストールされる

#### モジュールのローカルインストール（カレントディレクトリ）
```
npm install <モジュール名>
npm install --save jquery //package.jsonのdependenciesに依存関係
npm install --save-dev jquery //開発時、package.jsonのdevDependenciesに依存関係
npm install jquery@1.1.0 //バージョンを指定してインストール
```

#### グローバルインストール
```
npm install –g typings
```

#### パッケージのバージョン確認
```
npm info jquery versions
```

#### インストール済みのパッケージのバージョン一覧
```
npm ls
npm list --depth=0
npm list --depth=0 -g // グローバル
```

#### 未更新のパッケージの確認
```
npm outdated
```

#### package.jsonに記載されているパッケージを最新バージョンにする
```
npm install -g npm-check-updates
npm-check-updates -u
```

#### パッケージのアンインストール
```
npm uninstall jquery
npm uninstall -g jquery // グローバル
npm uninstall --save jquery // package.jsonのdependenciesから依存関係を削除する
npm uninstall --save-dev jquery // package.jsonのdevDependenciesから依存関係を削除する
```
## ローカルインストールとグローバルインストール

### ローカルインストール
開発中のアプリが依存するライブラリをインストールする場合に利用します。
インストールしたモジュールは、プロジェクト内のみで使えます。
同じマシンで開発している他のプロジェクトからは使えないので、それぞれで別のバージョンを使用したりできます。
モジュールは、/node_modules にインストールされます。

### グローバルインストール
grunt のような、マシン全体で共有できるツールやライブラリをインストールする場合はこちら。
インストールしたモジュールは、マシン全体で共有されます。
試した環境では、 --prefix=/usr/local を指定してコンパイルしているので、モジュールは/usr/local/lib/node_modules/ にインストールされました。
パーミッションに注意。EACCES エラーが起きる場合は、パーミッションか、インストール先を変更します。

### 引用元
http://unageanu.hatenablog.com/entry/20150308/1425779692


### まとめ
-g でのインストールは全部共通。そうで無い場合は、カレントディレクトリ内のみ。


## yarnの導入のしかた
```
npm install -g yarn
```


## そのほか読んどくべき
https://qiita.com/hashrock/items/15f4a4961183cfbb2658