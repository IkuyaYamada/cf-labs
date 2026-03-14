# cf-lab

Cloudflare Workers モノレポ。アプリを随時追加していく実験場。

## 構成
- `apps/` 配下に各アプリ（各自独立した Cloudflare Workers プロジェクト）
- pnpm workspaces で管理
- 各アプリは Cloudflare Vite plugin を使った React + TypeScript

## コマンド
- 新アプリ追加: `pnpm create cloudflare apps/<名前>`（React + TypeScript を選択）
- 開発: `cd apps/<名前> && pnpm dev`
- デプロイ: `cd apps/<名前> && pnpm deploy`

## 注意
- pnpm を使うこと（npm / yarn は使わない）
- 各アプリは自己完結させる（apps間の依存は作らない）
