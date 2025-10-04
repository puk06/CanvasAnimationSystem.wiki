# ダウンロードとインストール

このシステムは **GitHub** および **VPM（VRChat Package Manager）** を通して配布されています。  
最新バージョンは以下から入手できます。

- **[GitHub リリースページ](https://github.com/puk06/CanvasAnimationSystem/releases)**
- **[VPM パッケージレジストリ](https://vpm.pukosrv.net/addRepo)**

---

# セットアップ

1. **Unity** 上で空の **GameObject** を作成します。  
2. そのオブジェクトに **CanvasAnimationSystem** コンポーネントを追加します。  
3. 作成したオブジェクトを、各 **UdonSharp プロジェクト**で使用してください。

これだけで基本的なセットアップは完了です。

---

# 注意事項

- **Start() 内でアニメーションを再生しないでください。**  
  コンポーネントは Start 実行時に初期化処理を行うため、  
  同時にアニメーションを呼び出すとエラーが発生します。

---

# 推奨タイミング

アニメーションの再生は、  
`Start()` よりも後のイベント（例：`OnEnable()`、ボタン操作、トリガーイベントなど）で行うことを推奨します。
