# ようこそ、Canvas Animation SystemのWikiへ！

これは、UnityのCanvasに簡単にアニメーションを追加することが出来るUdonSharpライブラリです。

## えっと... 何が出来るの？

これは、通常、Updateで経過時間を元に要素の位置やスケール、回転を計算 + それを反映しないといけないものを、一箇所で全てを管理 + 処理することができます。

下に、軽い例を載せてみます。

```CSharp
canvasAnimationsystem
            .Hide(rawImage) // 非表示
            .Hide(text) // 非表示
            .Fade(rawImage, 1.2f, 0f, FadeType.In, TransitionType.EaseOut) // 画像を1.2秒かけてEaseOutで表示
            .Move(rawImage, 2f, 0f, 800, MoveDirection.Right, TransitionType.EaseInOut) // 画像を2秒かけてEaseInOutで左から表示
            .Move(text, 1.5f, 2.3f, 100, MoveDirection.Right, TransitionType.EaseInOut) // テキストを2.3秒後に1.5秒かけてEaseInOutで左から表示
            .Rotate(text, 1.5f, 2.3f, AnimationDirection.To, new Vector3(360, float.PositiveInfinity, float.PositiveInfinity), TransitionType.EaseInOut) // テキストを2.3秒後に1.5秒かけてEaseInOutで左から表示
            .Fade(text, 1.2f, 2.5f, FadeType.In, TransitionType.EaseOut) // テキストを2.5秒後に1.2秒かけてEaseInOutで左から表示
            .MovePosition(text, 1.2f, 5f, AnimationDirection.To, targetTextLocation, TransitionType.EaseOut) // テキストを5秒後に1.2秒かけてEaseOutで渡された場所まで移動
            .Scale(text, 1.2f, 5f, AnimationDirection.To, new Vector3(4f, 4f, 4f), TransitionType.EaseOut) // テキストを5秒後に1.2秒かけてEaseOutで渡されたスケールに縮小
            .Fade(text2, 1f, 6.1f, FadeType.In, TransitionType.EaseOut) // 6.1秒後に1秒かけてテキスト2をEaseOutで表示
            .Fade(text, 2f, 8.5f, FadeType.Out, TransitionType.EaseOut) // 8.5秒後に2秒かけてテキストをEaseOutで非表示
            .Fade(text2, 2f, 8.5f, FadeType.Out, TransitionType.EaseOut) // 8.5秒後に2秒かけてテキスト2をEaseOutで非表示
            .Fade(rawImage, 2f, 8.5f, FadeType.Out, TransitionType.EaseOut); // 8.5秒後に2秒かけて画像をEaseOutで非表示
```

ちょっと複雑すぎたかもしれませんね...。

右の欄から様々な項目にアクセスできるため、セットアップや使い方などについて見てみてください！

きっと、このコードがどのように動いているかなどが分かると思います！

