> [!NOTE]
> 2025/02/03追記
> プログラマーは今後作業を行わないため、モデルの差し替え作業はデザイナーさん側でよろしくお願いいたします。

# はじめに
### この記事はProject_Metorのデザイナーさん用の作業内容を記載したものです



***


# プロジェクトファイル追加方法
## 注意
> [!CAUTION]
> ドキュメント内の説明と該当しないファイルがある場合お手数ですが、プログラマーの方へ報告をお願いいたします。
> また、不明点がある場合はプログラマーにご相談ください。



## 事前説明
[Unity上の画面の名称](https://nekopro99.com/unity-editor-view-layout/)　こちらのサイトに名称の説明があるのでご確認ください。

### Unityの用語
|画像プレビュー|名称|役割|
|:--:|:--:|:--:|
|<img src="https://github.com/user-attachments/assets/c59801c4-3c3a-4be4-ac7b-a65b33724b11" width="100px">|プレハブ|ゲームに配置する”もの”の設計図です|
|<img src="https://github.com/user-attachments/assets/82b5910e-df56-4cad-822e-4a0fe387f362" width="100px">|シーン|ゲームのものを配置する"場所"です|




## ファイルの場所
- 追加していただいたデータは基本的に `Asset>MyGameAssets`　の　`DesignerData`　の各フォルダに格納してください。


<img src="https://github.com/user-attachments/assets/17ad2489-47fe-4487-856f-fe53e2914dad" width="630px">

## 各フォルダの説明
![スクリーンショット 2024-12-10 102500](https://github.com/user-attachments/assets/60d5242f-2e67-452b-84d2-77fb4cf89805)

|ファイル場所|保存ファイル|
|:--:|:--:|
| ModelData | モデルに関連するデータ |
| Scene | デザイナーさんが触れるシーンデータ |
| UI |  UIに関連するデータ |

## ModelData
- モデルデータに関係するファイルを格納します

![スクリーンショット 2024-12-10 102555](https://github.com/user-attachments/assets/4439fc18-347f-4d06-93e5-4cbea7ba9d30)

|ファイル場所|保存ファイル|備考|
|:--|:--:|:--:|
| Background | デザイナーさん用の背景データなど | 必要に応じてフォルダーを追加して頂いて構いません|
| Disc | ディスク関連のデータ | メッシュ、マテリアル関連は変更お願いします |
| Disc > FBX | ディスクピースの`fbx`データ | - |
| Disc > Material| ディスクピースの`マテリアル`データ | - |
| Disc > Texture| ディスクピースの`Texture`データ | - |
| Player |  プレイヤー関連のデータ | メッシュ、マテリアル関連は変更お願いします |
| Player > FBX |  プレイヤーの`fbx`データ | - |
| Player > Material|  プレイヤーの`マテリアル`データ | - |
| Player > Texture| プレイヤーの`Texture`データ | - |


## Scene
- デザイナーさんが触れるシーンデータを格納します

> [!TIP]
> シーンデータの名前や数を変更したい場合は、プログラマーにご連絡ください。

![スクリーンショット 2024-12-10 102616](https://github.com/user-attachments/assets/f82d6657-ea7d-40ca-bbe1-5a58d4f8c7a8)　



## UI

- UIに関連するデータを格納します（`Texture`データなど）
- フォルダ内はフォルダを追加する等自由にして頂いて構いません
- [詳細シート](https://1drv.ms/x/c/2ccdfd6161717bda/EQUc6yHWzLVDiGYRbfCk3wQBEzppSh_4EB1uasDrDZ7tDw?e=hRN4DU)　



***


# 作業内容について
## モデルデータ
- プレイヤーモデルは雰囲気の共有や、アニメーションデータなどが含まれている場合は共有お願いいたします
- ~~基本は指定フォルダーにデータを入れていただくだけで構いません~~
- ↑プレイヤー、ディスクのモデル差し替え作業をお願いいたします
- ※ 部屋モデルに関してはプログラマーはほぼ関与しません


## テクスチャデータ
- UIの差し替え作業を行っていただきたいです
- [UI素材の差し替え作業について](#UI素材の差し替え作業について)の項目で詳しく説明行います

***

# プレイヤー、ディスクモデルの差し替え作業について
・すべて差し替え可能です

<details open>
<summary>プレイヤー作業手順（クリックで折りたたみ可能）</summary>

## プレイヤーモデル変更作業手順
### 1. 変更したいモデルのフォルダ場所へ移動
|名称|フォルダ場所|
|:--:|:--:|
|プレイヤー|Assets > MyGameAssets > SystemPrefab > Player > Player > PlayerVariant|
|ディスク|Assets > MyGameAssets > SystemPrefab > DiscPiece|

<img src="https://github.com/user-attachments/assets/fa43c2a4-d364-4982-85df-d338b78cb8e3" width="630px">

### 2. 変更したいプレハブ(青い四角のアイコン)を選択
画像では初期設定のSphereを選択

<img src="https://github.com/user-attachments/assets/a871f4d1-7927-4f80-9b85-77603f26578f" width="630px">

### 3. プレハブのHierarchy(ヒエラルキー)の`Mesh`を選択

<img src="https://github.com/user-attachments/assets/e26b0ab4-6fc4-46e0-b1fc-e46841bfb876" width="630px">

### 4. `Mesh Filter`の◎マークを選択

<img src="https://github.com/user-attachments/assets/efa0625f-5141-4824-a232-1cfa117ff810" width="630px">

### 5. 適用したモデルを選択

<img src="https://github.com/user-attachments/assets/af46e30f-378f-4c2e-828b-e6acb94e5394" width="630px">

以上の手順でモデルが変更されます。
</details>

<details open>
<summary>ディスク作業手順（クリックで折りたたみ可能）</summary>

## ディスクモデル変更作業手順
### 1. `Assets > MyGameAssets > SystemPrefab > DiscPiece`　へ移動

<img src="https://github.com/user-attachments/assets/87e8ce54-1cac-41f6-bf95-a2814c5f711d" width="630px">
![スクリーンショット 2025-02-03 153041](https://github.com/user-attachments/assets/87e8ce54-1cac-41f6-bf95-a2814c5f711d)


</details>

***

# UI素材の差し替え作業について
- 2024/12/10　現在、UI画像だけで33種類あります
- すべて差し替え可能です


## 作業手順　(各UIの作業手順は[下に](#各UIの差し替え作業)あります)
### 1. **画像**を `Asset > MyGameAssets > DesignerData > UI`に追加

![スクリーンショット 2024-12-11 115007](https://github.com/user-attachments/assets/e7f5e0b0-4034-4a43-a172-fc8874059493)

### 2. **追加した画像**をクリック後、画面右側の`Inspector`内の`Texture Type`を`Sprite (2D and UI)`に変更

<img src="https://github.com/user-attachments/assets/0788e424-e3ea-4b4f-9ff9-e074044814e5" width="500px">

![テクスチャタイプ変更
![スクリーンショット 2024-12-12 100814](https://github.com/user-attachments/assets/839c28d0-122d-4082-bb9f-da652e7e849c)
切り取り](https://github.com/user-attachments/assets/31c4b81d-8aba-41a2-9d5d-6450e329614b)

> [!TIP]
> ポップアップが出た場合は`Save`を選択

![プレハブ変更保存](https://github.com/user-attachments/assets/1223cd44-d133-4a20-b853-3fab8070bf58)

### 3. `Asset > MyGameAssets > SystemPrefab > UI` から変更したいプレハブを選択
- 例として`ScoreUIDrawer`を選択

![スクリーンショット 2024-12-12 094222](https://github.com/user-attachments/assets/a6ac5dc8-7252-4dec-bfc2-b74ffec34464)

### 4. 画面左側の`Hierarchy(ヒエラルキー)`のテクスチャが適用されているオブジェクトを選択
> [!TIP]
> ダブルクリックで対象にカメラが合います

<img src="https://github.com/user-attachments/assets/ed2b3deb-a1e1-4368-a115-85c968c19922" width="1000px">

### 5. 画面右側の`Inspector(インスペクター)`の`Image`横の「▶」マークをクリック

![スクリーンショット 2024-12-12 095231](https://github.com/user-attachments/assets/2b28c85d-6d4a-46f6-88be-b4cd9ce455a2)

### 6. `Image`内の`Source Image`の「◎」マークをクリック

![スクリーンショット 2024-12-12 095457](https://github.com/user-attachments/assets/f2eebc16-8a6e-460d-9383-4872bf53fb68)

### 7. 画像選択画面がポップするので、変更したい画像を選択し**完了**

<img src="https://github.com/user-attachments/assets/33ebbf7b-2498-480b-a0df-07303b2ac714" width="500px">


***


# 各UIの差し替え作業
## 画像説明についての補足
- あくまで説明しやすいように調整した画像のため、実際の作業中の画面と異なる場合があります

<img src="https://github.com/user-attachments/assets/8f9ef20e-094a-4e8c-861e-6182f65d416e" width="800px">

### 

> [!CAUTION]
> `SafeAreaController`が説明画像内に無い場合があります。
> その場合は`SafeAreaController`「▶」マークをクリックし、該当箇所を展開してください

> <img src="https://github.com/user-attachments/assets/bedabd2d-049a-4bb8-84b8-7bdb19a08fe5" width="800px">


***

### スコアゲージUI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![スコアゲージ](https://github.com/user-attachments/assets/1146c9e0-2fd4-4e51-95a6-6f66e9ea20db)

***


### タイトルボタンの説明UI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![タイトルボタンの説明](https://github.com/user-attachments/assets/475e6516-bb01-41c7-bff6-8e6dd3967a59)


***

### サイドメニューUI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![サイドメニューの各ボタンの説明](https://github.com/user-attachments/assets/628cc96a-5788-48fb-82af-eefe56a936da)


***

### インフォメーションUI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![インフォメーションUIの説明](https://github.com/user-attachments/assets/d1ac1c63-9705-4c74-97d2-7800fb05ac59)


***

### 購入情報の復元UI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![購入情報の復元UI](https://github.com/user-attachments/assets/321f75b0-864e-4c0c-a624-726edbc7f43b)


***

### 設定UI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![設定UI](https://github.com/user-attachments/assets/3e205396-9160-4ed5-ae65-ced8c4de1b24)


***

### 無敵ゲージUI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![無敵ゲージ](https://github.com/user-attachments/assets/6a2a85fb-5e4c-4f43-baa5-807b6b0e8058)


***

### ゲームオーバーUI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![ゲームオーバーUI](https://github.com/user-attachments/assets/d4074719-fc00-41c7-ab8b-22c57811283b)


***

### ゲームクリアUI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![ゲームクリアUI](https://github.com/user-attachments/assets/1d554b44-01c4-430a-a7ca-9d14321e53fe)


***

### 報酬コンプリート時のUI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![報酬コンプリートUI](https://github.com/user-attachments/assets/f058d360-7ca7-4d2a-a88b-fb21d0ec9363)


***

### 報酬Get時のUI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![リワード画面](https://github.com/user-attachments/assets/cbd43a1d-2651-4bd8-b85d-dce1eb09c464)


***

### フェード時のUI
[作業手順](#3-asset--mygameassets--systemprefab--ui-から変更したいプレハブを選択)

![フェードアウト時のUI](https://github.com/user-attachments/assets/1cf2649e-ec45-4ab5-8418-4257f194207d)













