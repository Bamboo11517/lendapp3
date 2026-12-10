# 備品貸出管理アプリ（lendapp3）

Python / Django / PostgreSQL で構築された、備品の登録・貸出・返却・履歴管理を行う Web アプリケーションです。

## 主な機能

### 1. 備品管理（CRUD）
- 備品一覧の閲覧（ログイン不要）
- 備品の新規登録・編集・削除（ログイン必須）

### 2. カテゴリ管理と絞り込み
- カテゴリ一覧の表示（ログイン不要）
- カテゴリの登録・編集・削除（ログイン必須）
- 備品一覧画面でのカテゴリ別フィルタリング（`/?category=<id>`）

### 3. 貸出・返却機能
- 貸出期間を選択して貸出（3日・7日・14日／デフォルト7日）
- 備品一覧画面および「自分の貸出」画面からの返却処理（ログイン必須）
- 返却時は履歴を削除せず、`returned_at` に返却日時を記録

### 4. 期限切れアラート
- 未返却かつ返却予定日を過ぎている場合、返却予定日を赤字・太字で強調表示
- 対象画面：備品一覧・貸出履歴・自分の貸出

### 5. 貸出履歴・マイページ
- 備品ごとの過去の貸出履歴一覧（`/<pk>/history/`）
- ログインユーザー自身の貸出状況確認および返却（`/my/`）

### 6. 認証・管理機能
- Django 標準認証によるログイン／ログアウト
- Django Admin（`/admin/`）によるデータ管理

---

## 技術スタック

| 項目 | 技術・バージョン |
| :--- | :--- |
| 言語 | Python 3.14（`python:3.14-slim`） |
| フレームワーク | Django 6.1.3 |
| データベース | PostgreSQL 18（`postgres:18`） |
| 主なパッケージ | `psycopg[binary]`, `django-environ` |
| 開発環境 | Docker / Docker Compose / VS Code Dev Containers |
| 言語・タイムゾーン | 日本語（`ja`） / `Asia/Tokyo` |

---

## データモデル

### Category（カテゴリ）

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `name` | `CharField(50)` | カテゴリ名 |

### Equipment（備品）

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `name` | `CharField(100)` | 備品名（一覧では名前順で表示） |
| `location` | `CharField(100)` | 保管場所 |
| `category` | `ForeignKey(Category)` | 所属カテゴリ（削除時 `SET_NULL`、未設定可） |
| `status` | `CharField(10)` | 状態（`available`: 在庫あり / `lent`: 貸出中） |

### Loan（貸出履歴）

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `equipment` | `ForeignKey(Equipment)` | 対象備品（削除時 `CASCADE`） |
| `borrower` | `ForeignKey(User)` | 借りたユーザー（削除時 `PROTECT`） |
| `borrowed_at` | `DateTimeField` | 貸出日時（自動設定、新しい順で表示） |
| `due_date` | `DateField` | 返却予定日 |
| `returned_at` | `DateTimeField` | 返却日時（未返却の場合は `NULL`） |

---

## URL設計

| URL | 機能 | 認証 |
| :--- | :--- | :---: |
| `/` | 備品一覧（`?category=<id>` で絞り込み可） | 不要 |
| `/new/` | 備品の新規登録 | 必須 |
| `/<pk>/edit/` | 備品の編集 | 必須 |
| `/<pk>/delete/` | 備品の削除確認・削除実行 | 必須 |
| `/<pk>/lend/` | 備品の貸出処理（POST: `days` = `3` / `7` / `14`） | 必須 |
| `/<pk>/return/` | 備品の返却処理（POST） | 必須 |
| `/<pk>/history/` | 備品ごとの貸出履歴一覧 | 不要 |
| `/my/` | ログインユーザーの貸出一覧 | 必須 |
| `/my/<pk>/return/` | 自分の貸出からの返却処理（POST） | 必須 |
| `/categories/` | カテゴリ一覧 | 不要 |
| `/categories/new/` | カテゴリの新規登録 | 必須 |
| `/categories/<pk>/edit/` | カテゴリの編集 | 必須 |
| `/categories/<pk>/delete/` | カテゴリの削除確認・削除実行 | 必須 |
| `/accounts/login/` | ログイン・ログアウト（Django標準認証） | 不要 |
| `/admin/` | Django 管理画面 | 管理者 |

---

## ディレクトリ構成

```text
.
├── .devcontainer/
│   └── devcontainer.json      # VS Code Dev Container 設定
├── config/
│   ├── settings.py            # Django 全体設定（環境変数・DB・日本語設定等）
│   ├── urls.py                # ルート URL 設定
│   ├── asgi.py
│   └── wsgi.py
├── equipment/
│   ├── models.py              # Category / Equipment / Loan モデル
│   ├── views.py               # 各種ビュー処理
│   ├── forms.py               # EquipmentForm / CategoryForm
│   ├── urls.py                # アプリ内ルーティング
│   ├── admin.py               # 管理画面登録設定
│   ├── migrations/            # マイグレーションファイル
│   └── templates/
│       └── equipment/         # 備品・カテゴリ・履歴・自分の貸出テンプレート
├── templates/
│   ├── base.html              # 共通レイアウト・ナビゲーションバー
│   └── registration/
│       └── login.html         # ログイン画面
├── Dockerfile
├── compose.yaml               # web / db（PostgreSQL 18）構成
├── requirements.txt
├── .env.example               # 環境変数テンプレート
└── manage.py
```

---

## 環境構築・起動手順

### 1. 環境変数ファイルの作成

`.env.example` をコピーして `.env` を作成します。

```bash
cp .env.example .env
```

`.env` の設定項目は以下のとおりです。

| 変数名 | 例 | 説明 |
| :--- | :--- | :--- |
| `SECRET_KEY` | `change-me` | Django シークレットキー（公開環境では安全なランダム値に変更） |
| `DEBUG` | `True` | デバッグモード |
| `ALLOWED_HOSTS` | `localhost,127.0.0.1` | 許可するホスト（カンマ区切り） |
| `POSTGRES_DB` | `app` | PostgreSQL データベース名 |
| `POSTGRES_USER` | `app` | PostgreSQL ユーザー名 |
| `POSTGRES_PASSWORD` | `pass` | PostgreSQL パスワード |
| `DATABASE_URL` | `postgres://app:pass@db:5432/app` | Django 接続用 DB URL |

※ `.env` は `.gitignore` に含まれており、Git にはコミットされません。

### 2. コンテナの起動（VS Code Dev Containers）

1. Docker Desktop を起動します。
2. プロジェクトフォルダを VS Code で開きます。
3. コマンドパレット（F1）を開きます。
4. `Dev Containers: Reopen in Container` を実行します。

### 3. マイグレーション・初期ユーザー作成・サーバー起動

コンテナ内のターミナル（`/app`）で以下のコマンドを実行します。

```bash
# データベースのマイグレーション
python manage.py migrate

# 管理者ユーザーの作成
python manage.py createsuperuser

# 開発サーバーの起動
python manage.py runserver 0.0.0.0:8000
```

### 4. アクセス先

| ページ | URL |
| :--- | :--- |
| 備品一覧 | http://127.0.0.1:8000/ |
| カテゴリ一覧 | http://127.0.0.1:8000/categories/ |
| 自分の貸出 | http://127.0.0.1:8000/my/ |
| ログイン | http://127.0.0.1:8000/accounts/login/ |
| 管理画面 | http://127.0.0.1:8000/admin/ |

---

## 補足事項

- 備品一覧・カテゴリ一覧・貸出履歴はログインせずに閲覧できます。
- 備品やカテゴリの登録・編集・削除、貸出・返却にはログインが必要です。
- 貸出履歴は返却後も保持され、返却日時によって貸出状況を管理します。
- 返却予定日を過ぎても未返却の場合は、期限切れとして画面上で強調表示されます。
- 本アプリケーションは Docker / Docker Compose を利用した開発環境での動作を想定しています。

## 実装した課題

### 難易度1
- **カテゴリで絞り込む（`/?category=<id>`）**
  - 一覧画面にカテゴリ別の絞り込みリンクを追加し、`request.GET.get("category")` と `filter(category_id=...)` で絞り込めるようにしました。
- **期限切れを赤・太字で強調する**
  - ビューから今日の日付（`timezone.localdate()`）を渡し、未返却かつ返却予定日を過ぎている場合に赤・太字で強調表示するようにしました。

### 難易度2
- **「自分の貸出」から返却できるようにする**
  - `/my/` 画面の未返却の貸出に返却ボタン（POST）を追加し、ログイン中のユーザー自身の `Loan` であることを確認したうえで返却処理を行うようにしました。
- **備品ごとの貸出履歴ページ（`/<pk>/history/`）**
  - 新しいURLとテンプレートを追加し、`item.loans.all()` でその備品の過去の貸出履歴一覧を表示できるようにしました。

### 難易度3
- **カテゴリの登録・編集・削除画面**
  - `CategoryForm` を作成し、備品のCRUDと同様にカテゴリの一覧・登録・編集・削除画面（`/categories/` など）を実装しました。
- **貸出期間を選べる（3日・7日・14日）**
  - 貸出フォームに `<select name="days">` を追加し、`request.POST.get("days")` で受け取った日数をもとに返却予定日を設定できるようにしました。

## 使い方

1. このフォルダを OneDrive の外に置き、VS Code で開く（フォルダ名は lendapp など）
2. すでに同じ名前のコンテナがないか `.devcontainer` の設定ファイルと Docker Desktop のコンテナを確認し、ある場合は違う名前に変更する
3. Docker Desktop を起動し、F1 → **Reopen in Container**
4. コンテナ内のターミナル（`/app`）で実行する

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 0.0.0.0:8000
