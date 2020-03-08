# ajiwai-engine
## ディレクトリ構成

```
ajiwai-engine
├── Pipfile
├── Pipfile.lock
├── README.md
├── application
│   └── controllers --- コントローラー 
│       └── brand_controller.py
├── config.py --- 設定フォルダ(firebaseへのコネクションなど)
├── domain
│   └── models --- ドメインオブジェクト(現状DAOであるため、分ていない)
│       ├── brand.py
│       └── review.py
├── infrastructure
│   └── repositories --- リポジトリ
│       ├── brand_repository.py
│       └── review_repository.py
├── initialize.py --- firebaseにsaketimeのデータを挿入するためのスクリプト
├── main.py --- 実行用スクリプト
├── scraping --- saketimeからのスクレイピング
│   └── brands_scr.py
└── serviceAccount.json
```



### メモ
* 
* 現状DAOとDemainObjectが一緒なのでDAOを切っていない

