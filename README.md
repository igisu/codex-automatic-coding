# Codex で進める AI 駆動開発

業務上の正解を人間が決め、Codex が仕様を探して実装し、自分で動作を確かめられるようにするための日本語の文書集です。OpenAI の Harness Engineering の公開事例を参考に、受託開発で使えるひな形を作成しました。

**初めて読む方は [配送先300件の例](examples/delivery.md) から始めてください。** 300件は計算し、301件は計算を呼び出さない例で、仕様の決め方から別のエージェントによるレビューまでを追えます。架空の演習です。

## 新しい案件で使う

1. [AGENTS.md](AGENTS.md) の参照先と停止条件を導入先の既存指示に統合します。既存システムでは [初期調査のプロンプト](docs/prompt.md) を使い、[システム構成](ARCHITECTURE.md) と [テスト標準](docs/testing.md) に実在するパス、起動方法、検証コマンドを記入します。
2. [仕様ひな形](templates/spec.md) を `docs/product-specs/機能名.md` に複製します。利用者の要望を機能に分け、受入条件と対象外を人と Codex で決め、[仕様一覧](docs/product-specs/index.md) に登録します。
3. [依頼文集](docs/prompts.md) の調査用プロンプトを使い、実コードにある業務判断と影響先を調べます。判断が必要な箇所と、自律的に進められる範囲を決めます。
4. 複雑な変更は [実行計画ひな形](templates/exec-plan.md) を `docs/exec-plans/active/機能名.md` に複製します。作業の進捗、判断履歴、残った課題もこの計画に書きます。
5. 自動テスト、自己レビュー、[独立レビュー](REVIEW.md) を行い、[PR ひな形](.github/PULL_REQUEST_TEMPLATE.md) に検証結果をまとめます。担当者が承認した変更を取り込み、完了した計画を [completed/](docs/exec-plans/completed/README.md) に移します。

〈 〉は記入欄です。配送例を取り込まない場合は `examples/delivery.md` と各 `route-limit.md` を除外し、例へのリンクも整理してください。実行環境、CI、権限設定は導入先で整備します。このリポジトリで配布するのは文書です。

## どこで人間が判断するか

```mermaid
flowchart TD
 A[人と Codex で受入条件を整理] --> B[実コードから業務判断と影響先を調査]
 B --> C{担当者の判断が必要か}
 C -->|必要| D[変更前に停止し選択肢と影響を報告]
 D -->|業務条件を確定| A
 D -->|設計と再開範囲を確定| E[合意した範囲で実装と検証]
 C -->|不要| E
 E -->|想定外の影響を発見| D
 E -->|検証完了| F[自己レビューと PR 作成]
 F --> G[別のエージェントによるレビューと CI]
 G -->|要修正| E
 G -->|指摘を解消| H{担当者が受入判定}
 H -->|仕様の再検討| A
 H -->|承認| I[マージし検証方法を更新]
```

## 文書の使い分け

| 知りたいこと | 参照先 | 更新の単位 |
|---|---|---|
| 要望、機能、受入条件の対応 | [仕様一覧](docs/product-specs/index.md) | 要望・機能 |
| どこに処理があり、何に依存するか | [システム構成](ARCHITECTURE.md) | 案件 |
| なぜこの設計を採ったか | [設計一覧](docs/design-docs/index.md)・[共通原則](docs/design-docs/core-beliefs.md) | 長く残す判断 |
| 計画をいつ、どう書くか | [PLANS.md](docs/PLANS.md) | 共通ルール |
| 今回の変更手順、進捗、途中判断 | [実行計画の例](docs/exec-plans/active/route-limit.md) | 複雑な変更 |
| テストの方法と結果 | [テスト標準](docs/testing.md)・[PR](.github/PULL_REQUEST_TEMPLATE.md) | 共通手順と変更ごとの実測 |
| 画面、障害時の挙動、権限 | [画面](docs/FRONTEND.md)・[信頼性](docs/RELIABILITY.md)・[セキュリティ](docs/SECURITY.md) | 案件 |
| データ構造、依存先の仕様 | [DB 定義](docs/generated/db-schema.md)・[参照資料](docs/references/README.md) | スキーマ・利用版の変更時 |
| 品質の不足と次の改善 | [品質記録](docs/QUALITY_SCORE.md)・[技術的負債](docs/exec-plans/tech-debt-tracker.md) | 不足の発見時と解消時 |

従来の `intent.md` と `spec.md` は要望・機能・受入条件を一緒に追える仕様書にまとめました。`plan.md`、`progress.md`、`checkpoint.md` の内容は個別の実行計画に集約します。既に文書がある場合はリンクで参照し、同じ要件を二重に管理しません。

## 公開事例とこの運用の違い

OpenAI の公開事例では、人間の PR レビューは任意で、Codex 自身がマージすることもありました。このひな形では、担当者による最終承認を残します。Markdown の記載だけで処理の停止やマージ制限を強制することはできません。[導入時の設定](docs/setup.md) と [出典と適用範囲](docs/sources.md) を参照してください。
