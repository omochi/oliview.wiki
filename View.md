# Layout

レイアウト処理は自身のコンテンツと子供のレイアウトを行う。
子供のレイアウトは、set_frameで結果を出力する。

レイアウト処理のカスタマイズ方法は複数ある。
set_layout_functionが最優先。これがあると他の処理は呼ばれない。
次にLayoutController。
次にオーバーライド用のLayoutメソッド。

# Draw

Drawをオーバーライドして描画の実装をする。