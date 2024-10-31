# DFA-2000 Application User Manual

# テレメトリードライバーのインストール
# (Installing the telemetry driver)
ノートパソコンあるいは、デスクトップパソコンでテレメトリーを利用するためには、次のドライバーをインストールする。

(To use Telemetry on a Windows PC, please install the following driver.)

[CDM212364_Setup.zip](https://github.com/user-attachments/files/17029803/CDM212364_Setup.zip)

上記のリンクをクリックし、ファイルをダウンロードし、解凍する。

(Click the link above to download, unzip it.)

その後、次のファイルでドライバーをインストールする。

(And run the following file and proceed with the installation process.)

![image](https://github.com/user-attachments/assets/b314ea7f-fb4d-42b5-8d4f-20d8b8f9f9d7)

インストールが完了してから、

(Once the installation is complete,)

テレメトリーをノートパソコンやデスクトップに繋げると、DFA-2000が認識できる。

(DFA-2000 will recognize it when you plug Telemetry into your Windows PC.)

次のイメージでCOMの数が0よりは多いことが確認できる。（普通は「1」と表示される）

(The COM count value in the following figure will be greater than 0. It will be normally 1.)

![image](https://github.com/user-attachments/assets/602d4d97-56ae-48ee-85cf-4a9857f9d854)

# 1. COM検索, RTK Device選択
## 1.1 COM検索
新規タブレットに初めてDFA-2000 S/Wを設置する場合など、COMが未設定の場合、行う。
### 1.1.1 RTK端末の電源On(ドローンから電源が入ったら、ドローンの電源をOnにする)
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/497ba2fb-24e5-490a-8a13-04357af6e2b2)
### 1.1.2 検索開始
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/4d009507-3ef6-40b5-8d65-dd27c1c8a2b1)

## 1.2 RTK Device, Single/Dual選択
### 1.2.1 設定クリック
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/9bfa7342-424a-4d6d-9735-5b5d15bfd851)
### 1.2.2 RTK Device, Single/Dual選択
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/74b78cb7-e58b-4e75-9c37-4bd1e63d1b2a)

|![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/789a6d5b-1d7d-4fe5-8aea-08f99ea2c7c2)|![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/ebfeaeab-f058-4863-9474-aa08e4048b5e)|
|:---:|:---:|
|SMC-2000|SynRTK|

# 2 NTRIP設定およびRTK Fixed確認
NTRIPサーバーに接続し、RTK Fixed状態になることを確認する。 
但し、NTRIP設定は一度行えば、COM接続時、以前の接続情報に自動接続する。
## 2.1 COM接続
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/d9531696-082a-438d-8768-dc4f34cfeb5b)

## 2.2 NTRIP設定表示
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/0d620e85-6e14-4d54-822b-238ac48fc205)

## 2.3 NTRIPアカウントを入力し、Mount Point Listを表示
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/f6fe603e-979a-460e-b0d7-dc3ce400c416)

## 2.4 Mount Pointに接続
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/c3026c02-bacf-4e7e-8ff7-7ecc3ca1f55d)

## 2.5 FIX Mode値がRTK Fixedになるまで待機
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/12d2775a-d2fa-4f5e-8a89-23136105e50b)

# 3 飛行試験場の設定
## 3.1 COM接続し、RTK Fixed状態になることを確認
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/e2e6d815-26f0-4959-89ee-566ca6f02f24)

## 3.2 GPSアンテナの設定（Dual Mode)
SMC+搭載のデュアルモードの場合、ドローンのアンテナ位置を設定すれば、設定値を利用しドローン 
の中心位置を計算する。

## 3.3 設定画面で「位置設定を開始」ボタンをクリック
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/fc2cbd11-9415-4cd5-b939-e08ba127dc6f)

## 3.4 H地点設定
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/d7ffa90f-a66b-401a-a1e3-fb8d94af7465)

## 3.5 A地点設定
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/45e4c597-8125-4f6a-995e-2cd4a8599d9e)

## 3.6 残りの地点は自動設定
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/48d9ca94-19c6-4c23-b572-6040a3f85ff0)

## 3.7 完了
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/9827de5a-8cc8-4d7c-ad47-05422c18d47b)

# 4 ドローンコース飛行
## 4.1 COM接続し、RTK Fixed状態になることを確認
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/f77d08b8-871e-415e-8a33-d4846d6f1a0c)

## 4.2 コース選択およびトラッキング開始
### 4.2.1 コースリスト表示
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/aad134c4-df76-4fa3-9962-1ed754958e44)
### 4.2.2 コース選択
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/31b84956-d749-47dd-b139-60e1e3df130c)
### 4.2.3 ドローントラッキング開始
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/2628e5b3-472a-45eb-8596-ded724d2349f)

## 4.3 ドローン飛行
### 4.3.1 高度Reset
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/a591c991-9f83-40e8-b9d9-d5ad3a4b63a2)

### 4.3.2 ドローン位置および高度・経路を確認
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/c5e4e1d5-292b-44fb-a0d1-3a7cf01a39bb)

### 4.3.3 縦断面でドローンの高度・経路を確認
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/bf6a865a-0203-4015-b24a-40a272ac2be1)


# 5 飛行試験場のプリセット
## 5.1 飛行試験場の変更/削除/新規作成/書き出し(Export)/読み込み(Import)
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/28d895a1-7715-4a22-aa72-6fb532b4c3de)

# 6 インストールファイルのダウンロード
![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/ff1a6226-ebda-48e2-9c90-c5086719449b)
|![image](https://github.com/synrtk/DFA-2000-Japan/assets/149472847/cc348b6c-462b-4b34-a16d-65df46786ba7)|
|:---:|
|インストールファイル|

![image](https://github.com/user-attachments/assets/d013717a-1e55-4864-97b1-36a422aabf4b)

![image](https://github.com/user-attachments/assets/ca2608f5-2115-48b5-9f97-a05aabcff911)

![image](https://github.com/user-attachments/assets/e9e65615-e3dc-4b15-b104-ece2b442d836)

![image](https://github.com/user-attachments/assets/a3651d7d-b5e8-458a-9439-15d7797795b6)


