# 1 Azure AD とは？
　Azure Active Directoryはクラウドベースのユーザー管理サービス。AzureへはAzure ADのユーザーアカウントを使ってサインインします。
またO365や他のクラウドサービスのアクセス管理にも使われます。<br>

![image](https://user-images.githubusercontent.com/46124641/213877209-7f886c17-4be7-418a-b03a-4e53f2ff9a53.png)

<br>

# 2 Azure AD テナント
　Azure ADを使用するには、Azure ADテナント（ディレクトリ）を作成する必要があります。Azure ADテナントの作成は必須なため、初めてAzureを契約する際に自動的にAzure ADテナントが作成されます。O365などで作成したテナントを使用することもできます。<br>
　またAzureADテナントを新しく作成したユーザーは自動的にそのテナントのグローバル管理者になります。グローバル管理者はフルアクセス権を持っています。<br>

## 2-1 Azure AD テナントの作成
　「Azure Active Directory」をクリックします。<br>
![image](https://user-images.githubusercontent.com/46124641/213877562-a8cdc322-52f2-4af0-80c0-41b1c57a292f.png)

<br>

　「テナントの管理」をクリックします。<br>
![image](https://user-images.githubusercontent.com/46124641/213877665-34854f15-d94b-4600-ae24-8ca2bf08fb89.png)

<br>

　「作成」をクリックします。<br>
![image](https://user-images.githubusercontent.com/46124641/213877717-aaf0f0ed-d3c5-4f97-8775-d42800eaaa16.png)

<br>

　「Azure Active Directory」にチェックを入れ、「次：構成」をクリックします。<br>
![image](https://user-images.githubusercontent.com/46124641/213877743-7e1d8f10-c944-4cdf-955a-84bf9407f5c6.png)

<br>
　「組織名」「初期ドメイン名」、「場所」を入力し、「次：確認および作成」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/213878172-5b0d397f-ae21-47b6-b39b-6e17ff16a011.png)


<br>

　内容に問題がなかったら「作成」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/213877905-2eb20288-f654-49b4-bc67-3320dce24199.png)



## 2-2 カスタムドメイン
　Azureのユーザーは「ユーザー名＠ドメイン」となっています。以下の画面からカスタムドメインを設定することができます。カスタムドメインを設定するには、TXTまたはMXレコードを登録する必要があります。<br>
![image](https://user-images.githubusercontent.com/46124641/213921488-be3f5b9c-2bfa-4fc1-99d5-926dd242b60e.png)

<br>

## 2-3 Azure ユーザー

![image](https://user-images.githubusercontent.com/46124641/213972424-72d9e560-65d9-42e8-8f87-d817237a3917.png)


![image](https://user-images.githubusercontent.com/46124641/213972383-68f8dd0f-46e4-40e1-82db-fe00c01c3c1c.png)


## 2-4 Azure AD グループ
　Azure AD グループはセキュリティーやアクセス権をまとめて設定することができます。Azure AD グループを各ユーザーに割り当てることが管理を簡易にすることができます。<br>

### 2-4-1 Azure AD グループの作成
　「グループ」をクリックします。<br>
![image](https://user-images.githubusercontent.com/46124641/213922418-b5884d51-69e3-48dd-85ed-ba3c7a000ad4.png)

<br>
　「新しいグループ」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/213950781-b499e75b-9e7a-402b-8368-75a828857c4d.png)


<br>

　今回は以下のように入力してグループを作成してみます。<br>
![image](https://user-images.githubusercontent.com/46124641/213922620-48bd62d1-3ba3-4407-a070-3740a4fb064b.png)

<br>

## 2-5 セルフパスワードリセット

　Azure AD Premiumではユーザー自身がパスワードをリセットする「セルフパスワードリセット」が利用可能です。以下のようにグループ単位で設定することができます。<br>

![image](https://user-images.githubusercontent.com/46124641/213958608-9fbc1233-524c-4451-b183-9045e3754a05.png)


　こちらはAzure AD Premiumではないため以下のように表示されています。<br>

![image](https://user-images.githubusercontent.com/46124641/213958181-947e4702-2d63-4832-ad71-2cc6976bd6ae.png)

<br>


# 3 ロールベースアクセス制御（RBAC）
　ロールベースアクセス制御とはAzure ADにサインインしたユーザーの権限を管理します。（IAMとも呼ばれます。）

[参考URL](https://learn.microsoft.com/ja-jp/azure/role-based-access-control/overview)

## 3-1 ロールの割り当て


　今回はサブスクリプションにロールを割り当てます。<br>

1. 「アクセス制御」をクリックします。
1. 「追加」をクリックします。
1. 「ロールの割り当ての追加」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/214036525-3709ccfb-ea52-4788-a914-0d6fbbb2c8a4.png)

<br>

　閲覧者を選択し、「次へ」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/214036804-fce0ad0e-11be-48b2-b3b0-a3b72615e0ba.png)

<br>


　予め作成しておいたview_groupを選択し、「レビューと割り当て」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/214037022-bdebc9b8-7125-454b-a658-a3ed71c0ed33.png)

<br>
　
　以下のようにview_groupに所属しているユーザーはVMを作成することができません。<br>

![image](https://user-images.githubusercontent.com/46124641/214037561-952547aa-842c-4018-b4f0-10aa089b3114.png)

<br>

　ロールは上の階層から下の階層を継承することができます。以下のview_groupはサブスクリプション単位だと閲覧者ですが、リソースグループ単位だと共同作成者になります。<br>
![image](https://user-images.githubusercontent.com/46124641/214086577-85384a9a-67bc-4bbc-9e78-035b7e0534b2.png)


# 4 サブスクリプションとガバナンス
　Azure ADとサブスクリプションは以下のような関係になっています。<br>

![image](https://user-images.githubusercontent.com/46124641/214084994-3c272343-3d82-4ed5-ab55-c991fea18acd.png)


[参考URL](https://learn.microsoft.com/ja-jp/azure/cloud-adoption-framework/ready/landing-zone/design-area/azure-billing-ad-tenant)


## 4-1 タグ
　タグはリソースやリソースグループに付与できる簡単な情報です。名前と値で構成され、フィルターなどを掛けることができます。<br>

### 4-1-1 タグの作成

1. 「タグ」をクリックします。
1. 「名前」「値」を入力します。
1. 「適用」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/214096542-53de68ab-4b8e-4c6a-ac69-167c613520b0.png)

## 4-2 ロック

　リソースグループ、各リソースには誤って削除することを防ぐためロックすることができます。<br>

### 4-2-1 ロックの作成

1. 「ロック」をクリックします。
1. 「ロック名」を入力します。
1. 「読み取り専用」または「削除」を選択します。
1. 「OK」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/214101875-85f38630-acb0-41ce-9406-071265a884f8.png)

<br>

ロックされていると以下のようにリソースグループが削除できません。<br>

![image](https://user-images.githubusercontent.com/46124641/214098637-43d39d72-324f-4da2-abb6-10956ab2722e.png)

## 4-3 コストのアラート

　予め設定した予算に基づいて管理者にアラートを送信することができます。<br>


### 4-3-1 コストのアラート

![image](https://user-images.githubusercontent.com/46124641/214100941-deaba5bf-7e6c-4c1d-a532-00179989e308.png)


![image](https://user-images.githubusercontent.com/46124641/214101143-29bb1c34-c173-4738-a1f3-6e003b277f48.png)

![image](https://user-images.githubusercontent.com/46124641/214101563-9a0faaca-dd8d-4ee9-8586-004087ee1d50.png)





　

## 4-4 コストの分析
　コストの分析ではコストの分析レポートを作成することができます。またタグを使ったフィルタリングも可能です。（私の画面では新しいアカウントなのでまだ何も表示されていない）<br>

![image](https://user-images.githubusercontent.com/46124641/214105513-0f171cbc-4ffd-440c-9fb5-11778d361576.png)


## 4-5 Advisor

　Advisorは使用されていないリソースやサイズが適切でないリソースを識別してくれます。<br>

![image](https://user-images.githubusercontent.com/46124641/214105624-0d7b5e68-dced-4aee-a047-219eff9ca70d.png)

## 4-6 Azureポリシー
 3 ロールベースアクセス制御（RBAC）はAzure ADユーザーに対してリソースの作成などのアクセスを制限するものでした。Azureポリシーはリソースを作成する際のプロパティを制限するものです。例えば仮想マシンを作成する時、東日本リージョンのみに作成するよう制限することができます。ポリシー定義前に作成したリソースはポリシーの影響を受けません。<br>

### 4-6-1 ポリシーの定義

　ポリシーをクリックします。<br>
![image](https://user-images.githubusercontent.com/46124641/214111283-00b9a851-0bff-4ae1-9453-040d99949e3c.png)

<br>

　今回はリソースグループにタグが必要なポリシーを作成してみます。<br>　
![image](https://user-images.githubusercontent.com/46124641/214111410-e88b8f67-c969-4268-afb4-de8b6668b0ea.png)

<br>

　ポリシー定義後、リソースグループにタグを付けずに作成しようとしたら以下のエラーが表示されました。<br>　
![image](https://user-images.githubusercontent.com/46124641/214111854-dfa4de74-b599-4836-8777-19c0d7094a0f.png)

<br>


## 4-7 管理グループ
　管理グループはサブスクリプションをまとめるグループです。ポリシーをサブスクリプションに対して割り当てれば、そのサブスクリプション内では有効です。しかしサブスクリプションが複数ある場合、サブスクリプションごとにポリシーを割り当てる必要があります。管理グループを使用するとその管理グループ配下にポリシーが適用されます。<br>

[参考URL](https://learn.microsoft.com/ja-jp/azure/governance/management-groups/overview)

![image](https://user-images.githubusercontent.com/46124641/214113113-09b9e07e-086c-4c47-a60b-4ad27269a4d5.png)

<br>


### 4-7-1 管理グループの作成

![image](https://user-images.githubusercontent.com/46124641/214121258-d7035775-9982-40a8-8c10-03e644fc09f3.png)


![image](https://user-images.githubusercontent.com/46124641/214121475-400bdbad-7c31-4308-bb23-7d4f7952294d.png)


![image](https://user-images.githubusercontent.com/46124641/214121608-5e4b7ef6-989a-4f0d-9301-1974e3e6ac8c.png)


### 4-7-2 Tenant Root Groupへのアクセス権
　管理グループを初めて作成すると「Tenant Root Group」が自動的に作成され、その配下に全てのサブスクリプションが配置されます。「Tenant Root Group」へのアクセス権は規定では誰にも割り当てられていません。グローバル管理者だけが自分自身をルート管理グループに昇格することができます。<br>

　昇格はAzure AD内で以下の手順で行います。<br>
1. 「プロパティ」をクリックします。
1. 「はい」を選択します。
1. 「保存」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/214121941-70a148ca-b361-4b30-b252-6afbf61edbd6.png)





