2 種類の実装があります。

* [コールバック方式](LeapTutorial01-Callback)  
  実装は [AirCanvas](https://github.com/sakapon/Tutorials-2014/tree/master/LeapTutorial01/AirCanvas)。
* [ポーリング方式](LeapTutorial01-Polling)  
  実装は [AirCanvas2](https://github.com/sakapon/Tutorials-2014/tree/master/LeapTutorial01/AirCanvas2)。

ポーリング方式では秒間 60 個程度のストロークしか描画されませんが、コールバック方式では秒間 100 個以上のストロークが描画され、滑らかに見えます。
