# 企業管理サービス (Django)

企業情報の管理を行うマイクロサービス

## セットアップ

### 1. 仮想環境の作成とアクティベート

```powershell
# 仮想環境作成
python -m venv venv

# 仮想環境有効化 (Windows)
venv\Scripts\activate
```

### 2. 依存関係のインストール

```powershell
pip install -r requirements.txt
```

### 3. Djangoプロジェクトの作成

```powershell
# プロジェクトを作成
django-admin startproject company_service .

# アプリを作成
python manage.py startapp companies
```

### 4. settings.py の設定

`jobmatch_company_service/settings.py` を編集：

```python
INSTALLED_APPS = [
    # ...既存のアプリ
    'rest_framework',
    'corsheaders',
    'companies',
]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',  # 追加
    # ...既存のミドルウェア
]

# CORS設定
CORS_ALLOW_ALL_ORIGINS = True  # 開発環境のみ

# データベース設定
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'company_db',
        'USER': 'user',
        'PASSWORD': 'password',
        'HOST': 'postgres',
        'PORT': '5432',
    }
}
```

### 5. マイグレーション

```powershell
python manage.py makemigrations
python manage.py migrate
```

### 6. サーバー起動

```powershell
python manage.py runserver 8000
```

## Dockerで実行

```powershell
# イメージをビルド
docker build -t company-service .

# コンテナを起動
docker run -p 8000:8000 company-service
```

## API エンドポイント（予定）

- `GET /api/companies/` - 企業一覧
- `POST /api/companies/` - 企業作成
- `GET /api/companies/{id}/` - 企業詳細
- `PUT /api/companies/{id}/` - 企業更新
- `DELETE /api/companies/{id}/` - 企業削除

## ディレクトリ構成

```
company-service/
├── company_service/     # Djangoプロジェクト設定
├── companies/           # 企業管理アプリ
├── manage.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
└── README.md
```
