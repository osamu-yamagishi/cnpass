# CNPASSクライアントAPI仕様書

## はじめに
- cnpassは、OAuth 2.0に準拠した認証システムです。クライアントサイトとcnpassが連携すると、CareNet.Com会員がCareNet.comのIDとパスワードを使ってクライアントサイトにシングルサインオン（SSO）ができます。
- cnpassは、OAuth 2.0準拠APIに加えて、ケアネット独自の拡張APIを提供しています。
- **SCOPEセット**: クライアントサイトに連携する複数の会員属性をまとめて１つのSCOPEセットとして定義できます。APIのscopeパラメータにはSCOPEセットを指定します。SCOPEセットを使うことで連携項目の追加・削除が柔軟にできます。
  


## 1. OAuth 2.0準拠API

### 1.1 概要

- **APIセット名**: OAuth 2.0準拠API  
- **概要**: OAuth2.0準拠のAPIセットです。OAuth 2.0の処理フローはRFC6749や一般資料を参考にしてください。説明は割愛します。
- **ベースURL**
  - 本番: `https://cnpass.carenet.com`
  - 開発: `https://cnpass-d.carenet.com`
---

### 1.2. 認証・認可

- **方式**: OAuth2.0準拠
- **送信方法**: HTTPプロトコル

---

### 1.3. 共通仕様

---

### 1.4. エンドポイント一覧

| No | 名称 | エンドポイント | 概要 |
|----|------|----------|------|
| 1  |認可要求 | /authorize | 認可コード取得 |
| 2  |トークン要求 | /token | アクセストークン取得 |
| 3  |ユーザ情報要求 | /userinfo | 認可トークン取得 |

---


### 1.5. エンドポイント詳細

### 1.5.1 認可要求

 **概要**:
 - クライアントサイトに設置したCNPASSログイン・リンクを経由してcnpassサイトに遷移したユーザをCareNet.comのIDとパスワードで認証する。CareNet.comクッキー認証が有効に設定されている場合、CareNet.comドメインにログイン中の会員はIDとパスワード入力が省略可能である。
 - クライアントサイトへのログインが初回の会員には、クライアントサイトへのログインに先立ち個人情報提供同意の承諾を獲得する。
 - 会員の認証が成功した場合、認可コードを発行して会員をクライアントサイトに遷移させる。

---

**リクエストパラメータ**

| パラメータ名 | 必須 | 型     | 説明 | 例 |
|--------------|------|--------|------|-----|
| response_type| Yes  | string | RFC6749準拠の認可タイプ ('code'に固定)　|
| client_id    | Yes  | string | RFC6749準拠のクライアントID |
| state        | Yes  | string | RFC6749準拠の状態 | 
| nonce        | Yes  | string | RFC6749準拠のnonce |
| redirect_uri | Yes  | string | RFC6749準拠のリダイレクトURL |
| scope        | Yes  | string | RFC6749準拠のスコープ |
| registration | No   | string | 'yes'：CareNet.com未登録ユーザの場合、SSOに先立ちCareNet.com新規登録を行う |

---

**レスポンス**


| パラメータ名 |  型     | 説明 |
|--------------|---------|------|
| code         |  string | 認可コード |  |
| state        |  string | stateエコーバック |
| nonce        | string | nonceエコーバック |

---


### 1.5.2 トークン要求（認可コード使用）

 **概要**:
 - 認可コードを使ってアクセストークンを取得する

---

**リクエストパラメータ**

| パラメータ名 | 必須 | 型     | 説明 | 例 |
|--------------|------|--------|------|-----|
| grant_type| Yes  | string | "authorization_code"に固定　|
| code    | Yes  | string | 認可コード |
| redirect_uri | Yes  | string | リダイレクトURL |

---

**レスポンス**

| パラメータ名 |  型     | 説明 |
|--------------|---------|------|
| access_token |  string(40byes) | 認可コード |  |
| token_type        |  string | "Bearer" に固定 |
| expires_in        | string | 有効期限 3600秒に固定 |
| scope        | string | 認可要求のscopeに同じ |
| refresh_token        | string | offline_accessがscopeに存在した場合<br>リフレッシュトークンを返す。<br>有効期限は発行から1209600秒（14日）固定 |
| id_token        | string | IDトークン |

---

### 1.5.3 トークン要求（リフレッシュトークン）

 **概要**:
 - リフレッシュトークンを使ってアクセストークンを取得する

---

**リクエストパラメータ**

| パラメータ名 | 必須 | 型     | 説明 | 例 |
|--------------|------|--------|------|-----|
| grant_type| Yes  | string | "refresh_token"に固定　|
| refresh_token    | Yes  | string | リフレッシュトークン |

---

**レスポンス**


| パラメータ名 |  型     | 説明 |
|--------------|---------|------|
| access_token |  string(40byes) | 認可コード |  |
| token_type        |  string | "Bearer" に固定 |
| expires_in        | string | 有効期限 3600秒に固定 |
| scope        | string | 認可要求のscopeに同じ |
| refresh_token        | string | scopeにoffline_accessが含まれていた場合に<br>リフレッシュトークン。<br>有効期限は発行から1209600秒（14日）固定 |
| id_token        | string | IDトークン |

---




### 1.5.4 ユーザ情報要求

 **概要**:
 - トークンを使ってユーザ情報を取得する。

---

**リクエストパラメータ**


| パラメータ名 | 必須 | 型     | 説明 | 例 |
|--------------|------|--------|------|-----|
| token_type| Yes  | string | "Bearer"に固定　|
| access_token    | Yes  | string | トークン |

---

**レスポンス**

| パラメータ名 |  型     | 説明 |
|--------------|---------|------|
| sub |  string(64byes) | ユーザ識別子 |  
| scope定義のユーザ属性群        |  key : value | 可変 |

---




## 2. CNPASS拡張API

- **APIセット名**: CNPASS拡張API  
- **概要**: ケアネット独自に拡張したクライアント向けAPIです。
- **ベースURL**
  - 本番: `https://cnpass.carenet.com/call`
  - 開発: `https://cnpass-d.carenet.com/call`
---

## 2.1 認証・認可

- **方式**: APIキー認証
- **送信方法**: パラメータ `access_key` に秘密鍵を指定します。

---

## 2.2 共通仕様

### 2.3 リクエスト仕様

- **HTTPメソッド**: `POST|GET`
- **Content-Type**: `application/x-www-form-urlencoded`
- **パラメータ**: 
  - access_key : クライアント秘密鍵
  - cmd : APIを介して処理するコマンド
  - その他 : コマンドに固有のパラメータ

### 2.4 レスポンス仕様

- **形式**: JSON (`application/json`)
- **文字コード**: UTF-8
- **データ構造**: 
---
 成功レスポンス(header.statusがsuccess)
  ```json
  {
    "header":
    {
      "status":"success",
      "level":"info",
      "event":"S_OPERATION"
    },
    "response":
      結果セット（コマンド固有）,
    "request":
      {
        呼び出しパラメータのエコーバック（連想配列）
      }
  }
  ```
  ---
 失敗レスポンス(header.statusがfailure)
  ```json
  {
    "header":
    {
      "status":"failure",
      "level":"エラーレベル(critical|fatal|error)",
      "event":"エラーイベント名"
    },
    "response":
      :{"message":"エラーメッセージ"},
    "request":
      {
        呼び出しパラメータのエコーバック（連想配列）
      }
  }
  ```


---

## 2.5 コマンド一覧

| No | 名称 | コマンド(cmd) | 概要 |
|----|------|----------|------|
| 1  |連携解除者一覧 | `getCancelledMembers` | 連携解除者一覧の取得 |
| 2  |情報更新者一覧 | `getUpdatedMembers` | 情報更新者一覧の取得 |

---

## 2.6 コマンド詳細

## 2.6.1 連携解除者一覧

- **概要**: パラメータで指定した期間内に連携解除した会員情報を配列で取得する。期間内に連携参加と連携解除を繰り替えした会員は、結果の配列に複数回出現する。

---

**リクエストパラメータ**

| パラメータ名 | 必須 | 型     | 説明 | 例 |
|--------------|------|--------|------|-----|
| cmd          | Yes  | string | getCancelledMembers(固定値) |  |
| access_key   | Yes  | string | 認証用秘密鍵 | ABCD1234XXXX |
| start_date   | Yes   | string | 開始日(YYYYMMDD) | 20250101 |
| end_date     | Yes   | string | 終了日(YYYYMMDD) | 20250131 |

---

**結果セット**

次のオブジェクトを要素とする配列。


| パラメータ名 |  型     | 説明 | 例 |
|--------------|---------|------|-----|
| sub          |  string (64byes) | 連携解除者ID |  |
| client_id   |  string | 連携先ID | companyXXXX |
| cancelled_at    | string | 日(YYYY-MM-DD) | 2025-04-01 |

---

**リクエスト例**

```
GET call?cmd=getCancelledMembers&access_key=ABCD1234XXXX&start_date=20250101&end_date=20250131
```

---

**結果セット例（成功）**

```json
[
  {
    "sub":"d486ae6f7c8f72b504922d6f5ae7fe64c3ca9adeededa3ee103e463d54be85a5",
    "client_id":"carenet_gimmy",
    "cancelled_at":"2025-01-11"
  },
	{
    "sub":"b834e36471d0ebfb31c38eddcfacbd4fed9df80e24133994020018a3ec0445d8",
    "client_id":"carenet_gimmy",
    "cancelled_at":"2025-02-22"
  }
]
```

## 2.6.2 情報更新者一覧

- **概要**: パラメータで指定した期間内に情報更新が発生した連携中の会員情報を配列で取得する。

---

**リクエストパラメータ**

| パラメータ名 | 必須 | 型     | 説明 | 例 |
|--------------|------|--------|------|-----|
| cmd          | Yes  | string | getUpdatedMembers(固定値) |  |
| access_key   | Yes  | string | 認証用秘密鍵 | ABCD1234XXXX |
| start_date   | Yes   | string | 開始日(YYYYMMDD) | 20250101 |
| end_date     | Yes   | string | 終了日(YYYYMMDD) | 20250131 |

---

**結果セット**

次のオブジェクトを要素とする配列。


| パラメータ名 |  型     | 説明 | 例 |
|--------------|---------|------|-----|
| sub          |  string (64byes) | 連携解除者ID |  |
| SCOPEセット   |  string\|int\|null | 連携会員情報 | name_kanji: "けあねっと　太郎" |
| updated_at    | string | 日(YYYY-MM-DD) | 2025-04-01 |

---

- SCOPEセット：クライアントサイト毎にSCOPEセットとして定義した複数の会員属性)

---

**リクエスト例**

```
GET call?cmd=getUpdatedMembers&access_key=ABCD1234XXXX&start_date=20250101&end_date=20250131
```

---

**結果セット例（成功）**

```json
[
  {"sub":"c43848f46b8bd0d0ac6bc0da7a67bc409ddb9bb7a99154f2eff8c01ab70aa1ab","name_kanji":"\u5c71\u5cb8\u3000\u4fee","name_kana":"\u30e4\u30de\u30ae\u30b7\u3000\u30aa\u30b5\u30e0","birth_ymd":"19010101","sex_cd":"1","shokushu_cd":"01","kinmu_name":"\u30b1\u30a2\u30cd\u30c3\u30c8\u75c5\u9662","kinmu_zip":"1020074","kinmu_ken_cd":"13","kinmu_shi":"\u5343\u4ee3\u7530\u533a","kinmu_bld":"\u4e5d\u6bb5\u30d3\u30eb","tel":"2023050101","primary_sinryoka_cd":"S01","dcf_kojin":"666666","dcf_kinmu":"7777777","dcf_kinmu_ext":"007777777","dcf_kojin_ext":"01666666","confirmed":1,"updated_at":"2025-01-02"
  },
  {
    "sub":"b834e36471d0ebfb31c38eddcfacbd4fed9df80e24133994020018a3ec0445d8",
     ... snipped ...
    "updated_at":"2025-02-22"
  }
  ],

```


### 3　コード表

### 3.1 ユーザ属性一覧(SCOPEセット)
次の会員属性をSCOPEセットに含めることができる。

| パラメータ名 |  型     | 説明 |
|--------------|---------|------|
| sub |  string | ユーザ識別子(64byes) |  
| name_kanji |  string | 漢字名。最長34文字。全角空白区切り |  
| name_kana |  string | カタカナ名。。最長50文字。全角空白区切り |  
| birth_ymd |  string | 生年月日(YYYYMMDD形式) |  
| sex_cd |  string | 性別コード |  
| shokushu_cd |  string | 職種コード |  
| kinmu_name |  string | 勤務先名 |  
| kinmu_zip |  string | 勤務先郵便番号(999-9999形式) |  
| kinmu_ken_cd |  string | 勤務先都道府県コード |  
| kinmu_shi |  string | 勤務先住所 |  
| kinmu_bld |  string | 勤務先ビル |  
| tel |  string | 登録電話番号(-なし) |  
| primary_sinryoka_cd |  string | 診療科コード |  
| confirmed |  string | CN医師確認済みフラグ。0:未確認、1:確認済み |  

---
