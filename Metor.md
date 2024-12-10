# プロジェクトファイル追加方法
# 注意
- ドキュメント内の説明と該当しないファイルがあった場合お手数ですが、プログラマーの方へ報告をお願いいたします。

## ファイルの場所
- 追加していただいたデータは基本的に `Asset>MyGameAssets`　の　`DesignerData`　の各フォルダに格納してください。


<img src="https://github.com/user-attachments/assets/17ad2489-47fe-4487-856f-fe53e2914dad" width="630px">

## 各フォルダの説明
![スクリーンショット 2024-12-10 102500](https://github.com/user-attachments/assets/60d5242f-2e67-452b-84d2-77fb4cf89805)

|ファイル場所|概要|
|:--:|:--:|
| ModelData | モデルに関連するデータを格納します |
| Secen | デザイナーさんが触れるシーンデータを格納します |
| UI |  UIに関連するデータを格納します |

## ModelData
- モデルデータに関係するファイルを格納します

![スクリーンショット 2024-12-10 102555](https://github.com/user-attachments/assets/4439fc18-347f-4d06-93e5-4cbea7ba9d30)

|--------ファイル場所--------|-概要-|-備考-|
|:--|:--:|:--:|
| BackGround | デザイナーさんが作成される背景データなどを格納します | 必要に応じてフォルダーを追加して頂いて構いません|
| Disc | ディスク関連のデータを格納します | - |
| Disc > FBX | ディスクピースの`fbx`データを格納します | - |
| Disc > Material| ディスクピースの`マテリアル`データを格納します | - |
| Disc > Texture| ディスクピースの`Texture`データを格納します | - |
| Player |  プレイヤー関連のデータを格納します | - |





### ModelData > BackGround
- デザイナーさんが作成される背景データなどを格納します
- 必要に応じてフォルダーを追加して頂いて構いません
    * 部屋`fbx`データ等

### ModelData > Disc
- ディスク関連のデータを格納します

### ModelData > Player
- プレイヤー関連のデータを格納します

### ModelData > Disc,Player 共通

![スクリーンショット 2024-12-10 102601](https://github.com/user-attachments/assets/399bd07e-696e-48af-a1df-38a0c2aeb5bb)

### ModelData > Disc,Player > FBX
- `fbx`ファイルを格納します

### ModelData > Disc,Player > Material
- `マテリアル`データを格納します

### ModelData > Disc,Player > Texture
- `Texture`情報を格納します



***

## Scene
- デザイナーさんが触れるシーンデータを格納します
    * 各部屋のモデルを動作させるためのシーンデータ

※ シーンのファイル名を変更した際は、



***


## UI
- UIに関連するデータを格納します
    * UIのテクスチャデータ




