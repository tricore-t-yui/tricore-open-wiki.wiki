# プロジェクトファイル追加方法
## 注意
- ドキュメント内の説明と該当しないファイルがあった場合お手数ですが、プログラマーの方へ報告をお願いいたします。

## ファイルの場所
- 追加していただいたデータは基本的に `Asset>MyGameAssets`　の　`DesignerData`　の各フォルダに格納してください。


<img src="https://github.com/user-attachments/assets/17ad2489-47fe-4487-856f-fe53e2914dad" width="630px">

## 各フォルダの説明
![スクリーンショット 2024-12-10 102500](https://github.com/user-attachments/assets/60d5242f-2e67-452b-84d2-77fb4cf89805)

|ファイル場所|保存ファイル|
|:--:|:--:|
| ModelData | モデルに関連するデータ |
| Secen | デザイナーさんが触れるシーンデータ |
| UI |  UIに関連するデータ |

## ModelData
- モデルデータに関係するファイルを格納します

![スクリーンショット 2024-12-10 102555](https://github.com/user-attachments/assets/4439fc18-347f-4d06-93e5-4cbea7ba9d30)

|ファイル場所|保存ファイル|備考|
|:--|:--:|:--:|
| BackGround | デザイナーさん用の背景データなど | 必要に応じてフォルダーを追加して頂いて構いません|
| Disc | ディスク関連のデータ | プレハブ化、調整についてはプログラマーが行います |
| Disc > FBX | ディスクピースの`fbx`データ | - |
| Disc > Material| ディスクピースの`マテリアル`データ | - |
| Disc > Texture| ディスクピースの`Texture`データ | - |
| Player |  プレイヤー関連のデータ | プレハブ化、調整についてはプログラマーが行います |
| Player > FBX |  プレイヤーの`fbx`データ | - |
| Player > Material|  プレイヤーの`マテリアル`データ | - |
| Player > Texture| プレイヤーの`Texture`データ | - |


***

## Scene
- デザイナーさんが触れるシーンデータを格納します

![スクリーンショット 2024-12-10 102616](https://github.com/user-attachments/assets/f82d6657-ea7d-40ca-bbe1-5a58d4f8c7a8)

※ シーンのファイル名を変更した際は、

***


## UI
- UIに関連するデータを格納します
- `Texture`データなど
- [詳細シート](https://1drv.ms/x/c/2ccdfd6161717bda/EQUc6yHWzLVDiGYRbfCk3wQBEzppSh_4EB1uasDrDZ7tDw?e=hRN4DU)


# 作成データについて
## モデルデータ
- あくまでプログラマーが「この仕様だと助かる」といったものですので、実現が難しい、コストがかかる等ありましたらご相談いただけたらと思います。

|名称|概要|
|:--:|:--:|
|部屋|部屋の床(ベッド、椅子等が接触している面)がUnity上での座標(0,0,0)|
|||
|||

## テクスチャデータ