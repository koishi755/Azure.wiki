# 5-1 Azure Virtual Networkとは？
　Azure Virtual NetworkはAzure上で構築する仮想ネットワークです。仮想ネットワークにVMやDatabaseなどを接続することでお互いにアクセスすることができます。<br>
　仮想ネットワーク内には以下のようにサブネットを作成します。サブネットのネットワークアドレスは仮想ネットワークのネットワークアドレス内から切り出す必要があります。VMのIPアドレスはサブネットのネットワークアドレスの範囲から割りてられます。<br>

![image](https://user-images.githubusercontent.com/46124641/216850067-592b2214-4fe6-47d7-905d-9567fe19ae5d.png)
