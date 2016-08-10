My作業Memo

#リモートの別リポジトリのブランチを持ってくる。pgsqlのリモートブランチを持ってきたい場合。

git remote add pgsql https://github.com/postgres/postgres.git
git fetch pgsql -a

#git上でsgml以下のファイルの違いを確認する
git diff -R REL9_4_2  -R REL9_4_3 doc/src/sgml/ | grep ^diff | awk "{ print \$NF;}" | sed s@a/doc/src/sgml/@@ 

#翻訳開始時に行う作業
9_4_4の場合

前提：過去に以下が実行されていること<BR>
git remote add pgsql https://github.com/postgres/postgres.git <BR>
git remote -vで登録状況は確認できます。<BR>

##本家のgithubから差分のソースを持ってくる
git checkout master<BR>
git pull pgsql master<BR>
<BR>
##タグを取得して反映する。これはjpug-docのリポジトリを直接操作する

git pull pgsql --tags<BR>
git push origin REL9_4_4<BR>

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

#ファイル変更量の確認

git diff --stat REL9_4_0 REL_9_4_1 doc/src/sgml