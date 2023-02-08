# 6-1 Azure DNS

　Azure DNS は、DNS ドメインのホスティング サービスであり、Microsoft Azure インフラストラクチャを使用した名前解決を提供します。


## 6-1-1 外部向けDNSゾーンの作成

　「DNS」ゾーンをクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217301051-4bbb3cc7-832d-4729-9348-5483987351a7.png)

<br>

　「作成」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217302190-d2292c60-2e29-4d72-925c-e5b687a6976a.png)

<br>

　「基本」タブではリソースグループやDNSゾーン名を入力します。<br>

![image](https://user-images.githubusercontent.com/46124641/217302680-7a151d77-9029-4180-903d-5627c312aae6.png)

<br>

## 6-1-2 ドメインの委任

1. 作成したドメイン名
1. このドメインのレコードを持つ、DNSサーバー。<br>

![image](https://user-images.githubusercontent.com/46124641/217310082-ef75d4f7-2cfb-496c-be6d-80e5fd982d11.png)

<br>


　以下はお名前ドットコムの例。上記DNSサーバーを登録し、ドメインを委任します。
![image](https://user-images.githubusercontent.com/46124641/217326971-9a65521a-cb81-4b15-83eb-af3481ae186b.png)

<br>

　以下のコマンドを実行し、委任が完了したか確認します。<br>

```
nslookup -type=SOA koishicloud.com
```

<br>

　以下のように表示されれば委任完了です。<br>

![image](https://user-images.githubusercontent.com/46124641/217331255-d6bdf605-c874-4cc5-8b38-7fd5be99d29e.png)

<br>



## 6-1-3 レコードの追加

1. 「レコードセット」をクリックします。
1. レコードの名前を入力します。
1. レコードの種類を選択します。今回はＡレコードです。
1. TTLを設定します。今回は１という数値に対して５で選択する単位でTTLを設定しています。
1. TTLの時間の単位を選択します。
1. AレコードのIPアドレスを入力します。
1. 「OK」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217330156-b29056ec-1bc5-4765-a1c0-25dc74d02462.png)

<br>

　登録したAコードのIPアドレスが表示されれば問題ありません。<br>

![image](https://user-images.githubusercontent.com/46124641/217331791-eb69397e-96d0-4fc0-ba51-608f863eb4d4.png)

<br>

# 6-2 プライベートDNSゾーン
　プライベートDNSゾーンはAzure内での名前解決を行います。<br>

## 6-2-1 内部向けDNSゾーンの作成

![image](https://user-images.githubusercontent.com/46124641/217334358-5b9e7a83-5489-4d35-b45a-bcfa458e29ef.png)

<br>

　「基本」タブでは設定する項目はDNSゾーンと変わりません。

![image](https://user-images.githubusercontent.com/46124641/217336543-6d381240-9188-4478-adb3-1c64a50b495f.png)

<br>

　DNSゾーンと同じようにレコードを登録していきます。<br>

![image](https://user-images.githubusercontent.com/46124641/217401029-fc84c6b8-8594-4662-bd35-099d10a78d4c.png)

<br>

　この時点ではdigを実行しても登録したIPアドレスが表示されません。<br>

![image](https://user-images.githubusercontent.com/46124641/217401883-57802b92-6324-4693-a4db-9d21bb40eee2.png)

<br>

　「仮想ネットワークリンク」→「追加」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217404346-ca519aa3-6d33-4fd0-9a7f-eb18b4b8aa60.png)

<br>

　接続する仮想ネットワークなどを選択します。<br>

![image](https://user-images.githubusercontent.com/46124641/217404456-86980d94-d7d2-4fc8-9f6e-96233428b483.png)

<br>


　リンク作成後、名前解決できることが確認できました。<br>

![image](https://user-images.githubusercontent.com/46124641/217404674-6bba4191-e08e-4462-b956-15d1c2ed0782.png)

<br>

　作成したリンクは自動登録が有効になっています。自動登録が有効になっている場合、仮想ネットワーク内の全ての仮想マシンのプライベートIPアドレスがAレコードに登録されます。<br>

![image](https://user-images.githubusercontent.com/46124641/217406824-6849273e-460e-4b59-bade-bae5c2d4241c.png)

<br>

　vm02作成後、vm02のプライベートIPアドレスがAレコードに自動的に登録されました。<br>


![image](https://user-images.githubusercontent.com/46124641/217407712-0e48aac8-79c1-47ac-8b6e-4a8fdb585c12.png)


<br>



