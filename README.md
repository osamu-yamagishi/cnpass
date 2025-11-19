# REST API 仕様書

## 1. API概要

- **API名**: CNPass コールAPI  
- **概要**: call コマンドを用いて、指定期間内のデータ取得や処理を行うAPIです。
- **ベースURL**
  - 本番: `https://cnpass.carenet.com/call`

---

## 2. 認証・認可

- **方式**: APIキー認証
- **送信方法**: パラメータ `access_key` に秘密鍵を指定します。

---

## 3. 共通仕様

### 3.1 リクエスト仕様

- **HTTPメソッド**: `POST`
- **Content-Type**: `application/x-www-form-urlencoded` または `application/json`

### 3.2 レスポンス仕様

- **形式**: JSON
- **文字コード**: UTF-8

---

## 4. エンドポイント一覧

| No | エンドポイント | メソッド | 概要 |
|----|----------------|----------|------|
| 1  | `/call`        | POST     | 指定コマンドを実行 |

---

## 5. エンドポイント詳細

## 5.1 コマンド実行 API

- **HTTPメソッド**: `POST`
- **URL**: `https://cnpass.carenet.com/call`
- **概要**: 各種コマンド（cmd）を指定し、必要に応じて期間を指定してデータ取得を行う。

---

### 5.1.1 リクエストパラメータ

| パラメータ名 | 必須 | 型     | 説明 | 例 |
|--------------|------|--------|------|-----|
| cmd          | Yes  | string | 実行するコマンド名 | get_history |
| access_key   | Yes  | string | 認証用秘密鍵 | ABCD1234XXXX |
| start_date   | No   | string | 開始日(YYYY-MM-DD) | 2025-01-01 |
| end_date     | No   | string | 終了日(YYYY-MM-DD) | 2025-01-31 |

---

### 5.1.2 リクエスト例

```
POST /call
cmd=get_history&access_key=ABCD1234XXXX&start_date=2025-01-01&end_date=2025-01-31
```

---

### 5.1.3 レスポンス例（成功）

```json
{
  "success": true,
  "command": "get_history",
  "data": [],
  "count": 0
}
```

---

### 5.1.4 エラーレスポンス例

```json
{
  "success": false,
  "error": {
    "code": "INVALID_KEY",
    "message": "access_key が不正です。"
  }
}
```

