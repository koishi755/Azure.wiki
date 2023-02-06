# 5-1 Azure Virtual Networkとは？
　Azure Virtual NetworkはAzure上で構築する仮想ネットワークです。仮想ネットワークにVMやDatabaseなどを接続することでお互いにアクセスすることができます。<br>
　仮想ネットワーク内には以下のようにサブネットを作成します。サブネットのネットワークアドレスは仮想ネットワークのネットワークアドレス内から切り出す必要があります。VMのIPアドレスはサブネットのネットワークアドレスの範囲から割りてられます。<br>

![image](https://user-images.githubusercontent.com/46124641/216850067-592b2214-4fe6-47d7-905d-9567fe19ae5d.png)

## 5-2 仮想ネットワークの作成

　「仮想ネットワーク」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/216979438-3940bfd1-89b1-4edb-ba5c-375d22a3888d.png)

<br>

　「作成」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/216980139-203d8e9a-03a4-4c3d-b5ef-72e01795868c.png)


<br>

　「基本」タブでは仮想ネットワークの名前やリージョンなどを設定します。<br>

![image](https://user-images.githubusercontent.com/46124641/216979074-934dba2c-a89f-4cab-b06e-7e8807a14c20.png)
