# 使えるアニメーション遷移の種類

## TransitionType

- `Linear`: 一定の速度で変化します。
- `EaseIn`: 最初はゆっくり始まり、終わりに向かって加速します。
- `EaseOut`: 最初は速く始まり、終わりに向かって減速します。
- `EaseInOut`: 最初はゆっくり始まり、中間で加速し、終わりに向かって減速します。

# 使える関数一覧

> [!WARNING]
> 色が関係するものは、Text、Button、Image、RawImage、TMP_Textのみ対応しています。<br>Alpha値を扱うのも含まれます。

## 表示 / 非表示

### `Show(Element)`
> Alpha値を使用して表示します。

### `Hide(Element)`
> Alpha値を使用して非表示にします。

### `Fade(Element, Duration, After, FadeType, TransitionType)`
> FadeType.Inの場合は段々と表示、FadeType.Outだと非表示になります。


## 移動

### `Move(Element, Duration, After, Pixels, MoveDirection, TransitionType)`
> 渡された`MoveDirection`と逆の方向にピクセル分ずらした状態から、元の場所まで戻ります。

### `MoveTo(Element, Duration, After, Pixels, MoveDirection, TransitionType)`
> 元の場所から渡された`MoveDirection`の方向に、渡されたピクセル分移動します。

### `MoveLocation(Element, Duration, After, AnimationDirection, TargetPosition, TransitionType)`
> `AnimationDirection.To` の場合は、元の場所から渡された場所まで移動します。<br>`AnimationDirection.From` の場合は、渡された場所から元の場所まで移動します。

### `MoveFromTo(Element, Duration, After, StartPosition, TargetPosition, TransitionType)`
> `StartPosition`から`TargetPosition`の場所まで移動します。

## 回転

### `Rotate(Element, Duration, After, AnimationDirection, TargetRotation, TransitionType)`
> `AnimationDirection.To` の場合は、元のRotationから渡されたRotationまで回転します。<br>`AnimationDirection.From` の場合は、渡されたRotationから元のRotationまで回転します。

### `RotateFromTo(Element, Duration, After, StartRotation, TargetRotation, TransitionType)`
> `StartRotation`から`TargetRotation`まで回転します。

### `Flip(Element, Duration, After, RotationAxis, TransitionType)`
> `RotationAxis`で指定された軸で180度回転します。

## スケール

### `Scale(Element, Duration, After, AnimationDirection, TargetScale, TransitionType)`
> `AnimationDirection.To` の場合は、元のスケールから渡されたスケールまで変化します。<br>`AnimationDirection.From` の場合は、渡されたスケールから元のスケールまで変化します。

### `ScaleFromTo(Element, Duration, After, StartScale, TargetScale, TransitionType)`
> `StartScale`から`TargetScale`まで変化します。

## 保存 / 定義

指定されたオブジェクトの開始位置を事前に保存、もしくは定義することが出来ます。

> [!NOTE]
> このCanvas Animation Systemは、After後のUIの位置を開始位置として計算します。<br>なので、アニメーション再生中にもう一度再生した場合、位置がおかしくなってしまうという特徴があり、これを対処するための関数の集まりです。

### `SaveTransForm(Element, TransformType[])`
> Elementの中の渡されたTransformの種類を取得 + 保存します。

### `SaveColor(Element)`
> 渡されたElementの色を取得 + 保存します。

### `DefineTransform(Element, Transform, TransformType)`
> 渡されたTransformを、ElementのTransformTypeの種類として捉え、定義します。

### `DefineColor(Element, Color)`
> 渡されたColorを、ElementのColorとして定義します。

### `RemoveDefine(Element)`
> Elementに紐づけられている定義情報を削除します。

### `ResetTransform(Element, TransformType[])`
> Elementの渡されたTransformTypeの種類を定義情報より復元します。復元するTransformの種類を決めることが出来ます。

### `ResetColor(Element)`
> Elementの色を定義情報より復元します。定義になければ無視されます。

## システム管理

### `Cancel(Element)`
> 渡されたElementに関するタスク全てをキャンセルします。

### `CancelAll()`
> 全てのタスクをキャンセルします。<br>**他のスクリプトが使っていても即座に無効化されるため、よほどのことがない限り使わないでください。**

### `Exit()`
> コンポーネントを即座に無効化します。<br>**他のスクリプトが使っていても即座に無効化されるため、よほどのことがない限り使わないでください。**