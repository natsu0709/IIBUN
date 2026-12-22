# イイブン！ 賛否も二択も即席ディベート

2人のディベーターが制限時間内にチャットで言い合い、ジャッジが投票で勝敗を決めるブラウザゲーム。

## 公開のしかた

1. [Firebaseコンソール](https://console.firebase.google.com/)で新しいプロジェクトを作る
2. 「Authentication」→ ログイン方法で **匿名** を有効にする
3. 「Realtime Database」を **ロックモード** で作る
4. Realtime Database の「ルール」タブに `database.rules.json` の中身を全部貼って公開する
5. プロジェクトの設定でウェブアプリを追加し、出てきた `firebaseConfig` の値を `index.html` の `CONFIG` に入れる（`databaseURL` を忘れずに）
6. `index.html` と `icon.png` を GitHub リポジトリに置いて、GitHub Pages を有効にする

`apiKey` は公開されても問題ない値です。データはルールで守っています。

## 1台で動作確認する

公開URLの最後に `?test` を付けて、タブを3つ開く。タブごとに別の人になるので、
2つで「ディベートする」、1つで「ジャッジする」を押す。

## 調整するところ

- 賛否のお題：`index.html` の `TOPICS`（1行に1つ）
- 究極の二択：`CHOICES`（1行に `質問｜選択肢A｜選択肢B`、全部で60文字まで。区切りは全角の `｜`）
- 使えない言葉：`NG`
- 作戦タイムと投票時間：`PREP` / `VOTE`。変えるときは `database.rules.json` の `10`・`30`（作戦＋投票）も合わせる
- 通報：Realtime Database の `reports` に入る。コンソールからだけ見える
