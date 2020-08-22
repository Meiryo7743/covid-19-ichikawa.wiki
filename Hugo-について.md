当サイトは Hugo で作られています。

## インストール

### Hugo

[公式ドキュメント「Install Hugo」](https://gohugo.io/getting-started/installing/)の指示に従い，**Extended バージョン**をインストールしてください。

### エディタの拡張機能

- Atom
- Emacs
- Sublime Text
- Vim
- Visual Studio Code

上記のエディタには Hugo の拡張機能が存在します。併せてインストールすると便利かもしれません。詳しくは，[公式ドキュメント「Editor Plug-ins for Hugo」](https://gohugo.io/tools/editors/)をご参照ください。

## 実行

コマンドの実行は，Working Copy のルートディレクトリで行います。

### ローカルサーバ

以下のコマンドを実行し，表示された URL（http://localhost:1313 など）にアクセスすると，開発中のプログラムを確認できます。

#### 通常

```
hugo server
```

#### 本番環境

```
hugo server -e production
```
