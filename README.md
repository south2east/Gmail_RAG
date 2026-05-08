# Gmail_RAG
A web app that extracts recent emails from Gmail and incorporates RAG using that data as external knowledge
Gmail_RAG/
├── data/               # 抽出したメールのキャッシュなど
├── src/
│   ├── gmail_loader.py # Gmail API連携ロジック
│   ├── vector_store.py # ベクトルDBへの登録・検索
│   └── app.py          # Webアプリ本体 (Streamlit等)
├── credentials.json    # Google APIの認証情報 (Git管理外にすること！)
├── requirements.txt    # 依存ライブラリ
└── .gitignore          # credentials.json や venv を除外
