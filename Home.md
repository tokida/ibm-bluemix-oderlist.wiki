# ツールの目的

* 利用しているサービスが一元的にわかりづらい
* Bluemix REST API の利用サンプル

# 構成

* BluemixではACLの権限も有り、サービスのリスト・アプリケーションのリストは自分の管理しているものだけが表示される
* 認証情報を保管せずに（保管していないということはソースコード上で証明するしか無いが）認証を行い、APIを利用して取得する

* https://apidocs.cloudfoundry.org/268/

1. ユーザ／パスワードでトーキンキーを取得（トークンキーをcookieに入れる→期限切れの場合再認証）
2. organizationの情報を取得（ID,name)
3. 全てのserviceを取得
4. テーブル形式で描画（後はクライアント側でJqueryとか）

--
servivesから上に上がりづらいので組織から取得する

* List all Organizations
* List all Services for the Organization
* List all Service Instances
* List all spaces

