# Daily news shortlist for n8n · ニュースの重複を省く

[Download workflow JSON](https://raw.githubusercontent.com/ProgLover15/lifehack-navi/abb8a16481c5d3babbefa5a6e8c251ebdecfb224/docs/news-shortlist/News-Shortlist-n8n.json) · [View source](./News-Shortlist-n8n.json)

Three headlines arrive. Two point to the same article. Keep the first occurrence and send only new links to your next step.

### Try it offline

1. Save the JSON. In your own n8n instance, create a blank workflow and import the file.
2. Run **Test without an account**. Inspect **Keep unseen links**. You should see *Solar permit update* and *Grid upgrade approved*.
3. The sample uses fictional records. It makes no HTTP calls and sends no messages. The live request is disconnected from the trigger.

### Bring your own feed

Keep the **Keep unseen links** Code node. Connect your own trigger and data source. Each input item needs a title and an HTTP(S) URL. For RSS items, map `link` to `url` in Edit Fields. Optional fields are `source`, `query`, `publishedAt` and `googleNewsUrl`. Check the output before attaching a destination. Treat incoming text as untrusted and disable mentions in any downstream chat integration.

Published trigger executions save up to 500 distinct link keys after success. Avoid concurrent runs. Manual tests do not establish persistent history. URL fragments are ignored, query strings are kept, and a publisher URL plus its Google News URL can occupy two keys. Changed links and evicted entries may appear again. This does not compare article meaning.

### Optional Google News search

We maintain the [paid Apify Actor used by the optional request](https://apify.com/novel_virginiacreeper/google-news-search-scraper). You can use the deduplication step without it. Check current rates before connecting. Repeated results can incur usage even when filtered downstream.

Remove the two sample nodes. Set up an n8n Header Auth credential with header name **Authorization** and value **Bearer** followed by a space and your own Apify token. Select that credential on Live search. Never put the token in the URL or exported file. Connect a daily Schedule Trigger to Live search. The preset requests up to five items per query for two searches over one day. A result can link to Google News instead of the publisher. No scheduler or notification destination is active in the download.

### Test record · 2027-01-01

Linux, n8n 2.50.24. Imported and ran the manual sample (3 → 2). In a local webhook test using the same Code node, three successive batches returned 2, 0 and 1 items. A mock endpoint verified the POST body and dummy authorization header. A separate n8n GET retrieved the public Actor metadata. The paid search POST and delivery to a chat service were not tested. [n8n history limitations](https://docs.n8n.io/code/cookbook/builtin/get-workflow-static-data/)

### 日本語での使い方

JSONを保存し、n8nの空のワークフローに読み込んで手動実行すると、架空の見出し3件から重複を除いた2件が残ります。外部送信はありません。手持ちのRSSを使う場合は記事のリンクを `url` に、見出しを `title` にして重複除去ノードへ渡します。履歴の保存には公開済みのトリガー実行が必要です。任意のGoogle News検索は当方の従量課金サービスを利用します。接続前に料金を確認してください。実際の有料検索は未検証です。

You may use, modify and share this workflow JSON for personal and commercial projects. Third-party services have their own terms.
