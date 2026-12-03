# Zenn 記事管理リポジトリ

## このリポジトリについて
- Zenn や Qiita へ投稿予定の技術記事の原稿と関連画像を管理するためのリポジトリです。
- 各記事ファイルは Front Matter（タイトル・emoji・topics など）を含む Markdown 形式で管理しています。
- `published: false` の記事は公開前のドラフトとして扱います。
- Zenn に公開している記事は `published: true` にします。`false` のまま変更を push すると、Zenn 側で下書きに戻ります。
- 題は 70 文字まで。超えると Zenn へのデプロイが止まり、ほかの記事の変更も反映されません。

## ディレクトリ構成
```text
.
└── articles
    ├── img/                       # 記事内で利用する画像
    ├── qiita-20220406-4ca51b8f9a2e814ed0a1.md
    ├── qiita-20241218-240ccc7c0e5f01106d74.md
    ├── qiita-20250812-d42c71c8997a1dc07d12.md
    ├── qiita-20250817-e05dab689a718b6f91cf.md
    ├── qiita-20250818-c48da157ee8f56898cba.md
    ├── qiita-20250824-4a6a9df723fefad6c0bc.md
    ├── qiita-20250824-c51875f636e074358d1e.md
    └── qiita-20250915-7ff73572ccc3c78d311d.md
```

## 記事サマリー
| ファイル | 記事タイトル | 主なトピック | 公開設定 |
| --- | --- | --- | --- |
| `articles/qiita-20220406-4ca51b8f9a2e814ed0a1.md` | 作字クリエイターの方を支援するSNSを作ってみたい【個人開発/RoR/Docker/AWS/DaisyUI】 | Rails, AWS, Docker, ポートフォリオ, tailwindcss | 公開 |
| `articles/qiita-20241218-240ccc7c0e5f01106d74.md` | 退屈なことどころか全部Replit Agentにやらせよう | 個人開発, 生成AI, ChatGPT, GalileoAI, ReplitAgent | 公開 |
| `articles/qiita-20250812-d42c71c8997a1dc07d12.md` | SIer社員が1年弱で取った資格が業務にどれくらい”活きたか” | Java, AWS, SQL, 資格, IPA試験対策 | 公開 |
| `articles/qiita-20250817-e05dab689a718b6f91cf.md` | 初めてのOSSコミットをFirst Contributionsでしてみた | GitHub, OSS | 公開 |
| `articles/qiita-20250818-c48da157ee8f56898cba.md` | OSSのためにプログラマーでない人ができること | コミュニティ, 技術メモ, OSS, オープンソース, プログラミング初心者 | 公開 |
| `articles/qiita-20250824-4a6a9df723fefad6c0bc.md` | 『初めてのGo言語 第2版』読書＆学習ログ（第1〜2章） | Go, 読書, 技術書, 初学者向け, 学習記録 | 公開 |
| `articles/qiita-20250824-c51875f636e074358d1e.md` | 『初めてのGo言語 第2版』読書＆学習ログ（第3章） | Go, 技術書, OREILLY, 初学者向け, 学習記録 | 公開 |
| `articles/qiita-20250915-7ff73572ccc3c78d311d.md` | Go言語で気づいたシンプル設計の真髄 ─ Rails・Java経験者がハマったポイントまとめ | Go, 入門, Docker | 公開 |

## 参考リンク
- [Zenn CLI ドキュメント](https://zenn.dev/zenn/articles/zenn-cli-guide)
- [Qiita 記事執筆ガイド](https://help.qiita.com/ja/articles/qiita-posting-guide)
