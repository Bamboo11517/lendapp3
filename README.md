# 第3回の開始地点（第2回までの完成版）

第2回の備品貸出管理アプリが、そのまま動く状態です。第3回の STEP 0 で、これを使います。
第2回が終わっていない人、環境が壊れた人は、このフォルダから始めてください。

## 使い方

1. このフォルダを OneDrive の外に置き、VS Code で開く（フォルダ名は lendapp など）
2. すでに同じ名前のコンテナがないか.devcontainerの設定ファイルとDocker Desktopのコンテナを確認してある場合は違う名前に変更する。
3. Docker Desktop を起動し、F1 → **Reopen in Container**
4. コンテナ内のターミナル（/app）で実行する

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 0.0.0.0:8000
```

4. http://127.0.0.1:8000/ で一覧、/admin/ で管理画面を開く

## 入っているもの

| 場所 | 内容 |
| :--- | :--- |
| compose.yaml / Dockerfile / requirements.txt / .env / .devcontainer/ | 後期第1回と同じ環境（Python 3.14・Django 6.1.3・PostgreSQL 18） |
| config/ | settings.py（env 読み込み・DIRS・日本語・ログイン後の移動先を設定済み）、urls.py |
| templates/ | base.html、registration/login.html |
| equipment/ | models.py（Equipment）、admin.py、forms.py、views.py、urls.py、migrations/0001_initial.py、templates/equipment/ |

## 注意

- `.env` の SECRET_KEY は授業用の仮の値です。公開するアプリでは、必ず自分で作り直してください
- `.env` は Git に上げません（.gitignore に入れてあります）。共有するときは `.env.example` を使います
- 備品の登録は、管理画面か `/new/` から行います。貸出・返却はログインしてから押せます



# 備品貸出管理アプリ

Python 3.14・Django 6.1.3・PostgreSQL 18 で作成した備品貸出管理アプリです。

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
