# Parent Ride Connect

学校保護者向け送迎マッチングプラットフォーム

## 🎯 プロジェクト概要

保護者同士が安全に送迎を共有できるプラットフォームです。掲示板機能から始まり、段階的に送迎マッチング機能まで拡張予定です。

## 🚀 技術スタック

- **Frontend**: Next.js 14, React, TypeScript
- **Styling**: Tailwind CSS
- **Backend**: Supabase (PostgreSQL, Auth, Realtime)
- **Deployment**: Vercel（予定）

## 🏗️ 開発フェーズ

### Phase 1: 基本掲示板機能
- [x] プロジェクトセットアップ
- [ ] ユーザー認証
- [ ] 基本投稿機能
- [ ] リアルタイム更新

### Phase 2: 送迎マッチング機能
- [ ] イベント管理
- [ ] 送迎オファー・リクエスト
- [ ] マッチングシステム
- [ ] 地図統合

## 🛠️ セットアップ

### 前提条件
- Node.js 18+
- Docker (Supabase CLI用)

### インストール

```bash
# リポジトリクローン
git clone https://github.com/project-j-k/parent-ride-connect.git
cd parent-ride-connect

# 依存関係インストール
npm install

# 環境変数設定
cp .env.example .env.local
# .env.localに必要な値を設定

# 開発サーバー起動
npm run dev
```

## 🗄️ データベース

### ローカル開発

```bash
# Supabase CLI インストール
npm install -g supabase

# ローカル環境起動
supabase start

# マイグレーション実行
supabase db reset
```

## 🧪 テスト

```bash
# テスト実行（今後追加予定）
npm run test

# 型チェック
npm run type-check

# リント
npm run lint
```

## 📁 プロジェクト構造

```
parent-ride-connect/
├── app/                    # Next.js App Router
├── components/             # Reactコンポーネント
├── lib/                    # ユーティリティ・設定
├── hooks/                  # カスタムフック
├── contexts/               # Reactコンテキスト
├── supabase/              # データベーススキーマ・マイグレーション
└── docs/                   # ドキュメント
```

## 🤝 コントリビューション

1. Feature ブランチを作成
2. 変更を実装
3. テストを追加
4. プルリクエストを作成

## 📄 ライセンス

MIT License

## 🎯 開発ステータス

現在Phase 1を開発中です。基本的な掲示板機能でSupabaseの実用性を評価しています。