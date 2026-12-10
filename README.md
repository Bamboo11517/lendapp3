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
