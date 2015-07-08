My作業Memo

#git上でsgml以下のファイルの違いを確認する
git diff -R REL9_4_2  -R REL9_4_3 doc/src/sgml/ | grep ^diff | awk "{ print \$NF;}" | sed s@a/doc/src/sgml/@@ 

#翻訳開始時に行う作業
9_4_4の場合
## REL9_4_4 を反映
$ git fetch pgsql REL9_4_4<BR>
$ git merge --no-ff --no-commit FETCH_HEAD<BR>
<BR>
## doc/ がCONFLICTするので解消
### 9.4.4 はこれからなので --theirsを使用　ここは状況次第で--owersとするかを判断する。翻訳開始時ならおおよそ--theirs
$ git checkout --theirs doc<BR>
<BR>
### 反映確認
$ git diff --stat doc_ja_9_4 doc/src/sgml<BR>
<BR>