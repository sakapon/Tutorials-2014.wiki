深度データを利用してシルエットを表示するサンプルです。

### 実装手順
1. Visual Studio で新しいプロジェクトを作成します。  
  [WPF アプリケーション] を選択します。

1. [Leap Motion のセットアップ](http://sakapon.wordpress.com/2014/09/30/leapmotion-setup/)を参考に、3 つの DLL への参照を追加します。

1. [FrameListener.cs](https://github.com/sakapon/Tutorials-2014/blob/master/LeapTutorial01/AirCanvas/FrameListener.cs) を追加して実装します。  
  FrameListener クラスは、コールバック方式を実現するための Listener の実装です。

1. [MainWindow.xaml](https://github.com/sakapon/Tutorials-2014/blob/master/LeapTutorial01/AirCanvas/MainWindow.xaml) を実装します。  
  InkCanvas コントロールを配置するだけです。

1. [MainWindow.xaml.cs](https://github.com/sakapon/Tutorials-2014/blob/master/LeapTutorial01/AirCanvas/MainWindow.xaml.cs) を実装します。  
  Leap Motion 上の座標をスクリーン上の座標に変換して、InkCanvas コントロールに線を描画します。
