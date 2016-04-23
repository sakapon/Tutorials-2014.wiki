深度データを利用してシルエットを表示するサンプルです。

次の 2 種類の実装があります。

* コールバック方式 ([DepthMonitor プロジェクト](https://github.com/sakapon/Tutorials-2014/tree/master/KinectTutorial01/DepthMonitor))
* ポーリング方式 ([DepthMonitor2 プロジェクト](https://github.com/sakapon/Tutorials-2014/tree/master/KinectTutorial01/DepthMonitor2))

### 実装手順
1. Visual Studio で新しいプロジェクトを作成します。  
[WPF アプリケーション] を選択します。

1. プロジェクトの参照に Microsoft.Kinect.dll 1.8 を追加します。

1. [MainWindow.xaml](https://github.com/sakapon/Tutorials-2014/blob/master/KinectTutorial01/DepthMonitor/MainWindow.xaml) を実装します。  
Image コントロールを配置するだけです。

1. [MainWindow.xaml.cs](https://github.com/sakapon/Tutorials-2014/blob/master/KinectTutorial01/DepthMonitor/MainWindow.xaml.cs) を実装します。
