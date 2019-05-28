## Node.jsのバージョン管理Nodist
### nodistをインストールする  
https://github.com/nullivex/nodist/releases

### nodistがインストールされたか確認する
```nodist -V ```

### インストール可能なNodeのバージョンを表示する
```nodist dist```

### バージョンを選択してインストール
```nodist + 6.11.3```

### インストールした中から使用するバージョンを選択
```nodist 6.11.3```

## Node.jsのパッケージマネージャーNPM（Node.jsと同時にインストールされる）
### NPMのバージョン確認
```npm --version```

### NPMのアップデート
```npm update -g npm```

### プロジェクトの初期化（カレントディレクトリで）
```npm init```  
package.jsonが作成される。

### プロジェクトの復元（カレントディレクトリで）
```npm install```
package.jsonに記載されたモジュールがすべてインストールされる

#### モジュールのローカルインストール（カレントディレクトリ）
```npm install <モジュール名>```

#### グローバルインストール
```npm install –g typings```

#### 
