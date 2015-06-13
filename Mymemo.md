My作業Memo

git上でsgml以下のファイルの違いを確認する<BR>
git diff -R REL9_4_2  -R REL9_4_3 doc/src/sgml/ | grep ^diff | awk "{ print \$NF;}" | sed s@a/doc/src/sgml/@@ 