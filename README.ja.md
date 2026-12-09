# 販売画像企画 Free

<!-- product-guide:20261209:start -->

## このワークフローを選ぶ理由

### `seller-image-brief-free`

撮影依頼をする販売者向け。画像プロンプトに加え、最大3枚の FABE カードで購入者の疑問、根拠、撮影、合格条件を結びます。

**事例の結果と制約.** テールゲートテーブルの合成ガイドと AI 案：購入者の疑問→最大3枚の撮影要件。適合・実写の証明なし。完全な事例は中国語で、英語版は未提供です。

[正式な Skill 入口](https://github.com/PDBen-Auto/seller-image-brief-free/blob/main/docs/downloads/seller-image-brief-free/SKILL.md) · [中国語の事例](https://pdben-auto.github.io/seller-image-brief-free/first-use/index.html)

<!-- product-guide:20261209:end -->


[简体中文](README.zh-CN.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Português](README.pt.md)

ユーザーが明示した言語で出力し、指定がなければ依頼文の言語に従います。コマンド、スキル ID、JSON キー、列挙値、単位、引用原文は保持します。翻訳と原文を分け、言語から国・通貨・法域を推定しません。詳細仕様の該当資料を読み、既存の検証と権限確認を適用します。

## 導入と利用

リポジトリを取得し、下記のスキルディレクトリを既存の references、scripts、assets などと一緒にホストのスキル用ディレクトリへコピーします。名前と SKILL.md は変更しません。説明言語を変えるだけなら再導入は不要です。導入用コマンドの掲載は、導入済みや有効化済みを意味しません。

```sh
git clone https://github.com/PDBen-Auto/seller-image-brief-free.git
```

## 販売画像企画 Free

`seller-image-brief-free`

提供された製品事実とレビューを FABE に基づく最大三枚の異なる画像企画に変換します。画像生成ではなく実行可能な制作指示です。

スキルディレクトリ: `skills/seller-image-brief-free`

**実装の根拠と依存関係**

テキスト/CSV/表を読む Agent とモデル、製品資料。中核工程に外部アカウント/API/通信は不要。モデル費用は環境側。公開表現には根拠と最新規則確認が必要です。

**入力**

製品/分類/版/市場は必須。任意：許可レビュー、写真/寸法/試験、言語・比率。最大三枚。ユーザー指定または利用可能な SELLER_IMAGE_NO_UPSELL=1 で案内を停止します。

**出力**

会話または Markdown：根拠範囲、購入者の質問、最大三カードの F/A/B/E、配置、撮影角度、短文、根拠状態、受入要件と未確認事項。

[実行手順 · 制約と停止条件 · 依頼例](skills/seller-image-brief-free/references/i18n/ja.md)

> 次のスキルを使用してください： `$seller-image-brief-free` — 仕切り収納箱の分別利用図は製品根拠で企画できますが、試験なしに防水と主張しません。日本語で回答し、根拠、不明点、操作権限を維持してください。

## 言語対応と検証

本書は目的、前提、入出力、手順、例、制約をまとめた日本語運用ガイドです。全参考資料の逐語訳ではありません。詳細技術資料、過去事例、スクリプトのエラー、サンプル画面、画像は原言語のままです。必要に応じて日本語で説明できます。構造・リンク・重要制約を確認していますが、各言語の母語話者による校閲は未実施です。

納品前に入力、根拠、欠損、出力ファイルと元の完了条件を照合します。未実行の工程は未検証とし、終了コードの成功を業務上の検証成功と混同しません。
