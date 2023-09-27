# 命名規則
- 基本的にはUpperCamelCase(=PascalCase), camelCaseを使用する  
※DEFINE_MACROのみUPPER_SNAKE_CASEを使用する
- snake_caseや m_ 、 m 、 _ のようなプリフィックスは使わない
- 定義のないものに関しては.NETの[命名ガイドライン](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines)を基準とする

### UpperCamelCaseに該当するもの
- ファイル
- 名前空間(namespace)
- クラス
- enum
- 定数
- public メンバ変数
- プロパティ
- 関数(メソッド)
- region
- 構造体
- タプルの返り値の名称

### lowerCamelCaseに該当するもの
- ローカル変数
- シリアライズフィールド
- 引数
- プライベートメンバ変数

### UPPER_SNAKE_CASEに該当するもの
- DEFINE_MACRO

### 定数
- UpperCamelCase
- 基本的にはstatic readonlyで定義する
- constを使用すべき場面は定数の値が将来的に変わる可能性が限りなく0に近い場合(例:Pi = 3.14)  
外部のDLLから参照されることがなく、パフォーマンスのチューニングが必要な場合

### 省略表記に関いて
- 省略表記は基本使用しない
  ※例外としてスコープが数行で用途が明確な変数の場合のみ省略可能(例: t = transform)
- 広く使われている省略は使用可能(例: id = identifier, i = iterator)

***

# コーディングスタイル
### インデント
- タブの使用は禁止。タブの代わりに半角4文字分のスペースを使用する

### 改行
- { は改行してインデントを落とす  
※} まで1行で記述できる場合は例外

### プロパティ
- Getterのみの場合は=>演算子を使う
- 処理が1行(1カンマ)なら1行にまとめても良い
- 処理が2行以上の場合はブロックをインデントで揃える


### UnityEngine.Objectの扱い
- UnityEngine.Objectをそのまま条件式に入れるのは禁止
```
// NG
if (UnityEngine.Object) { }

// OK
if (UnityEngine.Object != null) { }
```
- また、UnityEngine.Objectの参照にnull条件演算子(?.)、NULL合体演算子(??)の使用も原則禁止
- 詳しくは参考リンクを参照[参考1](https://forum.unity.com/threads/deprecation-of-operator-overload-and-fake-null-for-unityengine-object.1107368/)[参考2](https://blog.unity.com/technology/custom-operator-should-we-keep-it) [公式の動画](https://www.youtube.com/watch?v=UIwQmpQTtA4)

### GameObject を Instantiate したときは必ず親を指定する
```
// NG
Instantiate(prefab);

// OK
Instantiate(prefab, parentTransform);

// OK
var go = Instantiate(prefab);
go.transform.SetParent(parentTransform);
```

### コメント
- 必要に応じてクラスおよび関数に summary コメントを記述

### コメントトークン
- トークンの意味を統一することで、保守性向上に役立てます  
(一般的に TODO コメント、タスクコメント、アノテーションコメントなどと呼ばれたりもします)
#### トークン種別
|種別|概要|詳細|
|:--:|:--:|:--:|
|TODO|未実装|要件を満たすために追加実装が必須な状態。<br>コミット・PR・タスク等の区切りなどで利用。<br>※いつ修正予定なのかを必ず記述すること|
|FIXME|動きはするが仕様通りではない|要件を満たすために修正が必須な状態。<br>モック実装等、暫定的に動作させるケースなどで利用。<br>※いつ修正予定なのかを必ず記述すること|
|OPTIMIZE|性能改善を推奨|要件は満たしているが、性能が不安視される状態。<br>後から性能の計測や改善したいケースなどで利用。|
|HACK|設計や記述の改善を推奨|要件は満たしているが、保守性や可読性に乏しい状態。<br>後から整理したいケースなどで利用。|
|NOTE|コメント確認を推奨|通常コメントより目立たせることが主目的であり、使途は自由。<br>不可解な実装の経緯や背景などで利用。|

#### 記述例
- Type: Author 内容
```
// FIXME: t.yui 動作確認するための暫定実装。ベータ版以降に修正予定
```
- ドキュメント内に記載する場合はドキュメントの最後の行に記載する
```
/// <summary>
/// 名前を取得  
/// </summary>  
/// <param name="id">対象ID</param>
/// <returns>名前</returns>
/// FIXME: t.yui 修正が必要
string GetName(int id)
{
    return "Name" + id.ToString();
}
```
















