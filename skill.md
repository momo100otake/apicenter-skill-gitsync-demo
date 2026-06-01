---
title: Code Review Skill
identification: code-review-skill
summary: プルリクエストの差分を解析し、命名・複雑度・基本的なセキュリティ観点で自動レビューコメントを返す再利用可能なエージェント能力。
lifecycleStage: production
sourceUrl: https://github.com/contoso/code-review-skill
license:
  name: MIT
  url: https://opensource.org/licenses/MIT
allowedTools:
  - Code Analysis API (read-only)
compatibility:
  - claude-code
  - github-copilot-cli
contact:
  team: API Platform Team
  email: api-platform@contoso.com
tags:
  - code-quality
  - governance
  - developer-productivity
---

# Code Review Skill

コードの差分（diff）または対象ファイルを受け取り、静的にコード品質を点検して指摘事項のリストを返す、再利用可能なエージェント能力です。外部にコードを送信せず、ローカルで完結します。

## できること

- **ハードコードされた秘密情報の検出**（APIキー・パスワード・トークン・AWSアクセスキー）
- **関数の命名規則チェック**（snake_case 推奨）
- **関数の複雑度の簡易チェック**（行数ベース）

## アクセス範囲（Allowed tools）

- Code Analysis API（read-only）のみ
- 外部へのコード送信は行いません。ローカルで完結します。

## 使い方

```bash
# ファイルを指定
python3 src/code_review.py path/to/your_code.py

# 標準入力から
cat your_code.py | python3 src/code_review.py
```

## 出力例

```
=== Code Review Skill ===
- L3: 秘密情報がハードコードされている可能性があります。
- L8: 関数名 'GetUserData' は snake_case を推奨します。
```

## 所有者 / 連絡先

- **Owner:** API Platform Team
- **Contact:** api-platform@contoso.com
- **License:** MIT
