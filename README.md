# Qiita articles

暗号系の記事を投稿

Qiitaチートシート：[LINK](https://qiita.com/Qiita/items/c686397e4a0f4f11683d)

## Qiita CLI

コンテンツをブラウザでプレビューする
```
npx qiita preview
```

新しい記事を追加する
```
npx qiita new (article_name)
```

記事を投稿，更新する
```
npx qiita publish (article_name)
```

コマンドのヘルプを確認する
```
npx qiita help
```

## 記事への画像挿入

ローカルの記事では、Qiitaにアップロードした画像のURLをMarkdownに記載します。

1. Qiitaにログインし、[設定 → ファイルのアップロード](https://qiita.com/settings/uploading_images)を開きます。Qiita Previewの「画像をアップロードする」からもアップロード画面へ移動できます。
2. 画像ファイルを選択するか、ドラッグ＆ドロップまたはペーストしてアップロードします。
3. 「画像URLをコピー」を押し、`public/`内の記事に次の形式で貼り付けます。`画像のURL`はコピーしたURLに置き換えてください。

   ```markdown
   ![画像の内容を説明する文章](画像のURL)
   ```

4. リポジトリのルートで`npx qiita preview`を実行し、対象記事で画像が表示されることを確認します。

QiitaのWebエディタで執筆する場合は、エディタ上で画像を選択するか、ドラッグ＆ドロップして挿入することもできます。

### 対応形式と容量

- 対応形式：AVIF、BMP、GIF、JPEG、PNG、TIFF、WebP。
- 容量上限：1ファイル10MB、月間合計100MB。
- 記事の横幅いっぱいに表示する目安は横幅約800pxです。

確認日：2026年11月29日。仕様の変更については[Qiita公式ヘルプ：画像のアップロード・削除方法](https://help.qiita.com/ja/articles/qiita-image-upload)を確認してください。画像の記法は[Qiita公式：Markdown記法 チートシート](https://qiita.com/Qiita/items/c686397e4a0f4f11683d)を参照してください。

## Qiita Advent Calendarへの投稿

1. Qiitaにログインしてカレンダーを開き、希望する日付の枠で参加します。参加済みなら、その枠の「編集する」を開けることを確認します。
2. 予約する場合は、記事のタグとプレビューを確認し、フロントマターを`private: true`、`ignorePublish: false`にして、リポジトリのルートで次のコマンドを実行します。`<記事ファイル名>`は`public/`内のファイル名から`.md`を除いた名前に置き換えます。記事は限定共有で投稿されます。

   ```sh
   npx qiita publish <記事ファイル名>
   ```

3. 投稿された記事のURLをコピーします。担当日の前日までにカレンダーの参加枠で「編集する」を開き、記事タイトルとURLを入力して「更新する」を押します。
4. 予約した記事は担当日の朝7時ごろに自動で全体公開されます。公開後、カレンダーの枠から記事を開けることを確認します。

担当日当日以降に登録する場合、限定共有記事は紐付けできません。記事を全体公開（Qiita CLIでは`private: false`）にしてから、同じ手順でタイトルと公開URLを登録します。

このリポジトリでは`main`または`master`へのpushでQiita投稿用のGitHub Actionsが起動します。執筆中の記事を投稿対象から外すには`ignorePublish: true`にします。予約公開後にCLIやActionsで記事を更新するときは、フロントマターの公開設定を`private: false`に合わせます。

参考：[Qiita公式ヘルプ「カレンダーに参加する」](https://help.qiita.com/ja/articles/qiita-adcal-join)・[Qiita CLI公式ドキュメント](https://github.com/increments/qiita-cli)
