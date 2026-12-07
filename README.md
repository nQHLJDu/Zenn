# Zenn

[Zenn](https://zenn.dev/05dfwhite) の記事を GitHub で管理するリポジトリ。
Zenn の GitHub 連携で、`main` に push すると Zenn に反映される。

## 使い方

```bash
npm install            # 初回のみ
npm run new:article    # articles/ に記事を作る（slug はランダム）
npm run preview        # http://localhost:8000 でプレビュー
```

- 記事は `articles/<slug>.md`、本は `books/<slug>/`
- 公開するときは front matter の `published: true` にして push
- 画像は `/images/` に置いて `![](/images/xxx.png)` で参照できる

詳しくは [Zenn CLI で記事・本を管理する方法](https://zenn.dev/zenn/articles/zenn-cli-guide)。
