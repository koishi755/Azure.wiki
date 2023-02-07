# 5-1 Azure Virtual Networkとは？
　Azure Virtual NetworkはAzure上で構築する仮想ネットワークです。仮想ネットワークにVMやDatabaseなどを接続することでお互いにアクセスすることができます。<br>
　仮想ネットワーク内には以下のようにサブネットを作成します。サブネットのネットワークアドレスは仮想ネットワークのネットワークアドレス内から切り出す必要があります。VMのIPアドレスはサブネットのネットワークアドレスの範囲から割りてられます。<br>

![image](https://user-images.githubusercontent.com/46124641/216850067-592b2214-4fe6-47d7-905d-9567fe19ae5d.png)

# 5-2 仮想ネットワークの作成
## 5-2-1 仮想ネットワークの作成

　「仮想ネットワーク」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/216979438-3940bfd1-89b1-4edb-ba5c-375d22a3888d.png)

<br>

　「作成」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/216980139-203d8e9a-03a4-4c3d-b5ef-72e01795868c.png)


<br>

　「基本」タブでは仮想ネットワークの名前やリージョンなどを設定します。<br>

![image](https://user-images.githubusercontent.com/46124641/216979074-934dba2c-a89f-4cab-b06e-7e8807a14c20.png)


　「IPアドレス」タブ<br>

1. IPV4のアドレス空間を設定できます。
1. 「サブネットの追加」をクリックするとサブネットの追加画面が開きます。<br>

![image](https://user-images.githubusercontent.com/46124641/216982347-f6cc9700-3496-49ed-895d-8a96b5962d7e.png)

<br>

1. 「サブネット名」を入力します。
1. CIDR形式でサブネットのアドレス範囲を設定できます。
1. NATゲートウェイをアタッチするか指定できます。
1. サービスでは各サービスにエンドポイントを設定することができます。（COSMOSDBなど）<br>


![image](https://user-images.githubusercontent.com/46124641/216983876-702c7845-a4af-4379-b7ce-abf3bd5bfc29.png)

<br>

## 5-2-2 パブリックIPアドレスの作成

　パブリックIPアドレスはインターネットから接続するためのIPアドレスです。作成するには「パブリックIPアドレス」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/216986960-acb48dc6-fd56-4992-b225-e93a9fc8fcf4.png)

<br>

　「作成」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/216987755-84886563-68ae-415e-8b66-411bdb711fdf.png)

<br>


![image](https://user-images.githubusercontent.com/46124641/216988454-24ae3f14-8798-4e2a-8b63-c6f9c9bc7071.png)


![image](https://user-images.githubusercontent.com/46124641/216989018-44ddd5a6-1631-4ef1-b624-4375afb7f703.png)

<br>

## 5-2-3 ネットワークセキュリティーグループの作成

　「ネットワークセキュリティーグループ」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217018434-6aed281c-884f-408c-bb48-082fbe5374ec.png)

<br>

　「作成」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217019029-54e772d5-9ecf-431c-a561-94b4a17d1897.png)

<br>

　「基本」タブではネットワークセキュリティーグループの名前やリソースグループを設定します。<br>

![image](https://user-images.githubusercontent.com/46124641/217019382-b14c3d14-8baa-4553-ae26-e172adbe8f93.png)

<br>
　作成したNSGから「受信セキュリティ規則」をクリックすると以下のように許可するポートやソースIPアドレスを設定することができます。<br>

![image](https://user-images.githubusercontent.com/46124641/217024589-10d91139-2bf0-42ce-8fcf-cd93bd6cda9a.png)

<br>


## 5-2-4 ネットワークインターフェースの作成

　「ネットワークインターフェース」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217010580-9218d8ab-26a4-4ea5-8f5e-00ddbc3bd3f3.png)

<br>

　「作成」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217011077-57f9d22f-bfe3-46cc-8315-cc82152ca605.png)

<br>

　「基本」タブではNICが所属する仮想ネットワーク、サブネット、プライベートIPアドレスなどを設定します。<br>

![image](https://user-images.githubusercontent.com/46124641/217012501-b84a82e3-bf37-40c9-8858-ec7e4c525f82.png)

<br>

### 5-2-4-1 パブリックIPアドレスの関連付け

　作成したNICの「IP構成」→「追加」からパブリックIPアドレスを追加します。<br>

![image](https://user-images.githubusercontent.com/46124641/217020431-b373e4d8-5867-4a45-b57b-fca0081ce2e1.png)

<br>
　
　今回は 5-2-2 パブリックIPアドレスの作成 で作成した test-nic-01-pub-ip01 を関連付けます<br>

![image](https://user-images.githubusercontent.com/46124641/217021350-844ebe7f-e3c8-4b54-8af5-06b3f088b928.png)

<br>

　今回はパブリックIPアドレスと関連付けした、 test-nic-01-pub-ip01 をプライマリに変更してます。<br>

![image](https://user-images.githubusercontent.com/46124641/217026903-ce27456a-4c81-4774-9d0c-ebe67d42da10.png)

<br>

### 5-2-4-2 ネットワークセキュリティーグループの紐づけ

1. 「ネットワークセキュリティーグループ」をクリックします。
1. 先程作成した test-nsg1 を選択します。
1. 「保存」をクリックします。<br>


![image](https://user-images.githubusercontent.com/46124641/217023156-aaee63a9-9fde-4eba-9731-aae98f755b25.png)

<br>

## 5-2-5 仮想ネットワークへの接続

　仮想マシン作成時、「ネットワーク」タブから先程作成した仮想ネットワークを選択します。<br>

![image](https://user-images.githubusercontent.com/46124641/217001842-3ed917e9-af2d-4434-a756-50e76b4a756f.png)

<br>

### 5-2-5-1 NICの接続

　仮想マシンが停止している状態で以下の作業を行います。<br>

1. 「ネットワーク」をクリックします。
1. 「ネットワークインターフェースの接続」をクリックします。
1. 5-2-4 ネットワークインターフェースの作成 で作成した  test-nic-01 を選択します。
1. 「OK」をクリックします。<br>


![image](https://user-images.githubusercontent.com/46124641/217030532-57e51ccf-42f3-44d9-acae-9fd14c32722a.png)



# 5-3 仮想ネットワーク同士の接続

　VNETとVNETは通常通信することができません。VNETとVNETを通信させるにはピアリングを追加する必要があります。今回は以下のように２つのVNETに所属する仮想マシン同士で接続できるようにしていきます。<br>

![image](https://user-images.githubusercontent.com/46124641/217043569-2546ccad-c7dc-4f82-9ffe-590310eb43bb.png)

<br>


## 5-3-1 ピアリングサービスの作成

　今回はtest-vnet1からtest-vnet2へのピアリングを作成します。「ピアリング」→「追加」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217045890-8b793bd4-2b08-4dca-85f8-9e92ea486426.png)


<br>

　ピアリング作成において重要な項目のみ説明します。<br>

1. この仮想マシンネットワーク：ここではtest-vnet1を指します。ピアリングリンク名にtest-vnet1上で作成するピアリング名を入力します。
1. リモート仮想ネットワーク：test-vnet2を指します。ピアリングリンク名にtest-vnet2上で作成するピアリング名を入力します。
1. 仮想ネットワーク：接続先の仮想ネットワークを入力します。
1. 「追加」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217049316-c5c5953c-b9b5-4b38-aaee-91d7cacc98e4.png)

![image](https://user-images.githubusercontent.com/46124641/217049466-c71b9bf1-58d2-468f-bf0b-673358fdefb6.png)

<br>


　test-vnet1に先程作成したピアリングが表示されます。<br>


![image](https://user-images.githubusercontent.com/46124641/217050422-524242a7-e6fb-46e5-967e-5485f73ec669.png)

<br>

　test-vnet2でも作成したピアリングが表示されていればOKです。<br>

![image](https://user-images.githubusercontent.com/46124641/217050616-e8ba9cce-27a8-41e6-bdbd-efbcceb3721f.png)

<br>


　test-vm01からtest-vm02へpingが通りました。（事前にICMPは許可しています。）<br>

![image](https://user-images.githubusercontent.com/46124641/217050959-a88adb5a-8da1-4f0e-a655-fbd5909676ab.png)


# 5-4 ルートテーブル

　「ルートテーブル」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217052469-8b93acc4-cbc5-44b5-99af-4e6b4b07b0a7.png)

<br>

　「作成」をクリックします。<br>

![image](https://user-images.githubusercontent.com/46124641/217052596-761b3a60-cbba-434b-b4fc-207961e19794.png)

<br>

　「基本」タブでは名前やリージョンなどを入力します。<br>
　
![image](https://user-images.githubusercontent.com/46124641/217051680-b3c23113-6fbc-4999-b4a4-0cc8609e541b.png)


　最終的なルートテーブルを確認するにはNICの「有効なルート」確認することができます。<br>

![image](https://user-images.githubusercontent.com/46124641/217335744-4c47ab3c-4407-44c6-9396-fca675d595a0.png)


