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

