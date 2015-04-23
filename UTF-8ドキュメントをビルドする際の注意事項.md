## UTF-8 ドキュメントのビルドエラー

make html で以下のエラーが出る場合があります。

```
openjade:postgres.sgml:18:28:E: 非SGML数字 25991
openjade:postgres.sgml:18:29:E: 非SGML数字 26360
openjade:postgres.sgml:24:24:E: 非SGML数字 12464
openjade:postgres.sgml:24:25:E: 非SGML数字 12525
openjade:postgres.sgml:24:26:E: 非SGML数字 12540
openjade:postgres.sgml:24:27:E: 非SGML数字 12496
openjade:postgres.sgml:24:28:E: 非SGML数字 12523
openjade:postgres.sgml:24:29:E: 非SGML数字 38283
openjade:postgres.sgml:24:30:E: 非SGML数字 30330
openjade:postgres.sgml:24:31:E: 非SGML数字 12464
openjade:postgres.sgml:24:32:E: 非SGML数字 12523
openjade:postgres.sgml:24:33:E: 非SGML数字 12540
openjade:postgres.sgml:24:34:E: 非SGML数字 12503
(以下延々とエラーが続く)
```

これはシステムの openjade が参照する docbook.dcl が悪さをするためです。

Debian/Ubuntu 系は何もしなくても大丈夫。RedHat 系は問題が出ることが多い。

## 無効化スクリプト

@noborus さんが作られた以下の sed スクリプトを実行すると、システムの docbook catalog から docbook.dcl を読み込んでいる箇所をコメントアウトします。

```
sed -i -e 's/^SGMLDECL "docbook.dcl"/ -- SGMLDECL "docbook.dcl" --/' /usr/share/sgml/docbook/sgml-dtd-*/catalog
```

参考
https://github.com/pgsql-jp/jpug-doc/issues/95

# 以下の内容は古いのでしばらくしたら削除予定

## cset-utf8.desc

文字集合定義ファイル cset-utf8.desc を以下から取得する。
https://gist.github.com/koyhoge/eb5e01fdcac612887c31

## 環境変数を設定
```
export SP_ENCODING=utf-8
```

## 文字集合定義をpostgres.sgmlの先頭に追加
```
$ cd doc/src/sgml
$ cp postgres.sgml postgres-back.sgml
$ cat cset-utf8.desc postgres.sgml > postgres.sgml
```

## ビルド
* 死ぬほど時間がかかるw
```
$ make xslthtml
```

