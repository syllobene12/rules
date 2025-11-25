# コーディング規約（要約版）

このリポジトリでは、社内向け小〜中規模システム開発のための  
**HTML / CSS / JavaScript / PHP / MySQL** に適用するコーディング規約を定義しています。

3名程度の小規模チームで開発・運用する前提で、  
**保守性・可読性・レビュー効率の最大化** を目的としたルールを採用しています。

詳細は GitHub Wiki を参照してください。  
➡️ **[[GitHub Wiki を開く]](./wiki)**

---

## 🔧 主要ルール（要約）

### 🧩 全言語共通
- インデント：**スペース2**
- UTF-8（BOMなし）
- 変数名・関数名は英語。略語はチームで統一
- ファイル末尾に改行必須
- 意図が分かるコメントを書く（“なぜこの処理か”）
- PR は **2 名以上の承認でマージ**

---

### 🎨 HTML / CSS（PRECSS 採用）
- セマンティック HTML を使用
- id セレクタ禁止、クラスで制御
- **PRECSS の命名規則**  
  - `ly_`（Layout）、`bl_`（Block）、`el_`（Element）  
  - 状態は `is_`、JS制御は `js_`
- モディファイア：`__`（例：`bl_card__large`）
- モバイルファーストで CSS 設計

---

### 🟦 JavaScript
- インデント：スペース2、**セミコロン必須**
- `var` 禁止。`const` 優先、必要なら `let`
- ES Modules（import/export）推奨
- JSDoc コメント推奨
- ESLint（eslint:recommended）＋ Prettier 利用

---

### 🟧 PHP
- PSR-12 を基準（ただしインデントは 2 スペースに統一）
- `<?php` タグのみ使用（短縮タグ禁止）
- クラス名 UpperCamelCase
- メソッド・変数は lowerCamelCase
- すべてのメソッドに PHPDoc を記述
- SQL は必ず Prepared Statement を使用

---

### 🟨 MySQL / SQL
- テーブル・カラム名：snake_case
- PK: `id`、FK：`xxx_id`
- キーワード大文字、テーブル・カラムは小文字
- インデント：スペース2
- トランザクション必須の処理は明示的に BEGIN / COMMIT
- 複雑な JOIN にはコメントを付ける

---

## 🛠 ツール / Lint
- JavaScript: ESLint + Prettier
- PHP: PHP-CS-Fixer（PSR-12準拠＋インデント2）
- CSS: Stylelint（任意）
- SQL: 手動レビュー

---

## 📄 細部は Wiki へ
より詳細な規約、PRECSS の命名例、フォーマット例、レビュー基準などは  
GitHub Wiki に章ごとに整理しています。

➡️ **[[GitHub Wiki を開く]](./wiki)**
