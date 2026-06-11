# Hidetoshi Saito

日本語で学べるインタラクティブ TypeScript 学習アプリ **[ts-tonari](https://ts-tonari.app)** を個人開発・運用しています。

Building **[ts-tonari](https://ts-tonari.app)** — an interactive TypeScript learning web app for Japanese speakers, with in-browser type checking and automated grading. Designed, built, and operated solo from curriculum to production.

## 🚀 ts-tonari — 日本語で学ぶ TypeScript

[![Live Demo](https://img.shields.io/badge/demo-ts--tonari.app-2563eb)](https://ts-tonari.app)
[![Repo](https://img.shields.io/badge/GitHub-typescript--learning--app-181717?logo=github)](https://github.com/hidetoshi-saito-dev/typescript-learning-app)

ブラウザ上で TypeScript を書き、**その場で型チェックと自動採点**を受けながら学べる学習 Web アプリ。「日本語 × インタラクティブ × 無料」で、初級〜中級の **31 レッスン**を公開・運用中です。

![ts-tonari の操作デモ](https://raw.githubusercontent.com/hidetoshi-saito-dev/typescript-learning-app/master/docs/images/demo.gif)

**設計上の見どころ**

- **100% クライアントサイド実行**：ユーザーコードは Web Worker 内で隔離実行（タイムアウト付き・サーバでは実行しない設計）
- **採点エンジンの堅牢化**：字句スキャナでコメント・文字列を除去し、「コメントにキーワードを書くだけのチート合格」を封鎖
- **セキュリティ設計**：CSP 強制適用 / Supabase RLS / オープンリダイレクト対策 / Monaco セルフホスト
- **検証文化**：レッスン判定のヘッドレス回帰テスト＋実機検証（「テストが緑＝健全とは限らない」前提の設計）

→ 詳細は [リポジトリの README](https://github.com/hidetoshi-saito-dev/typescript-learning-app) と [設計ドキュメント](https://github.com/hidetoshi-saito-dev/typescript-learning-app/tree/master/.company/engineering/docs) へ

## 🛠 Tech Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232a?logo=react&logoColor=61dafb)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06b6d4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3fcf8e?logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

## 🧭 開発スタイル

- **AI 駆動開発**（Claude Code）を「分ける・残す・防ぐ」のセキュリティ原則とセットで実践
- 設計判断・意思決定をドキュメントとして残す（[engineering docs](https://github.com/hidetoshi-saito-dev/typescript-learning-app/tree/master/.company/engineering/docs)）
- 脆弱性は「なぜ危険か＋修正後コード」をセットで記録し、回帰テストで再発を防止
