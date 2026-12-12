[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextFlow

[ワークフローと受入確認（英語）](docs/WORKFLOW.md)

> この公開ドキュメントリポジトリは Framework 仕様に基づいています。実装、リリース、運用準備は個別に審査が必要です。Framework の元資料と履歴は保持されています。
>
> [原仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextFlow/README.md) · [計画と分析](https://github.com/human-centered-computing/nextroadmap/tree/main/NextFlow)

> **ローカライズ標準:** 英語が正本・既定・フォールバックです。言語選択から 8 種類の文書を開けます。 [HCC ポリシー](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## リポジトリとモジュールの依存関係

- **独立した製品リポジトリ:** [NextFlow](https://github.com/human-centered-computing/nextflow)
- [Framework リポジトリ一覧](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**関連するモジュールとリポジトリ（設計上の参照で、実行時の統合を示すものではありません）：**

- [NextApproval](https://github.com/human-centered-computing/nextapproval) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextApproval/README.md)
- [NextTask](https://github.com/human-centered-computing/nexttask) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextTask/README.md)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextIntegration/README.md)

## 目的

設定可能な業務プロセス、オーケストレーション、ワークフロー実行を扱う NextLife のアプリ作業領域です。

## 設計と受け入れ基準（案）

トリガー、状態遷移、障害回復、人間の判断点、監査イベントを定めます。フローの定義と、タスクや承認の権限を分離します。

## アーキテクチャ

アプリケーション固有の設定、インターフェース、連携はここで管理します。共有のオープンソース Core コンポーネントは独立してバージョン管理し、このモジュールに複製せず [中央 Core カタログ](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md)から参照します。

## 既存の作業

個人の NextLife リポジトリには [既存のアプリ作業領域 NextFlow](https://github.com/muratdelen/NextLife/tree/main/apps/NextFlow)があります。将来の評価と移行の参考資料であり、**ソースコードや構成はここにコピーされていません**。移行前に依存関係、ライセンス、プライバシー、秘密情報を確認してください。

**状態:** ドキュメントの土台のみです。移行されたアプリケーションの実装はこのリポジトリにはまだありません。
