## 機能一覧

ファイルをクローンして作業して下さい！
Tutorial Starter Files:<br>

```
1:Header
2:Main
3:Card section
4:news Section
5:price Section
6:access Section
7:contact Section
8:Footer

```
## Gitでの作業<br>
例えばタスク１のnavigation barを作成する際のGitフローは以下の様に行なってみて下さい。
初めにdevelopブランチを作成します。
```
$ git checkout -b develop
```
そこからタスク１のブランチを作成してください
```
＄ git checkout -b task/1
```
タスク１の作業はtask/1ブランチで行ってください。
機能開発完了あとは以下のコマンドを行って下さい
まずはgit push
```
$ git add .
$ git commit -m "refs task #1 create navigation bar"
//最初は以下のコマンドじゃないとpushできないと思います
$ git push --set-upstream origin task/１
//一度、pushしたらあとは以下のコマンド
$ git push origin task/1
```

Pull　Request作成

この記事の参考にしてみて下さい＊作業は自分のリポジトリで！
task/1をdevelopブランチにプルリクエストを作成して下さい。<br>
https://qiita.com/aipacommander/items/d61d21988a36a4d0e58b

レビューしてもらい問題なければdevelopブランチにマージして、git pullしてリーモートブランチに内容をローカルに反映して下さい。
```
$ git checkout develop
$ git pull
```

この手順を繰り返してみて下さい！

