領域 z < 0 で指先を動かすと、その軌跡が描画されるサンプルです。

次の 2 種類の実装があります。

* [コールバック方式](LeapTutorial01-Callback) ([AirCanvas プロジェクト](https://github.com/sakapon/Tutorials-2014/tree/master/LeapTutorial01/AirCanvas))
* [ポーリング方式](LeapTutorial01-Polling) ([AirCanvas2 プロジェクト](https://github.com/sakapon/Tutorials-2014/tree/master/LeapTutorial01/AirCanvas2))

ポーリング方式では秒間 60 個程度の点しかプロットされませんが、コールバック方式では秒間 100 個以上の点がプロットされ、より滑らかに見えます。
