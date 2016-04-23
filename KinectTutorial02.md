関節の位置を追跡して表示するサンプルです。

### 実装手順
1. Visual Studio で新しいプロジェクトを作成します。  
[WPF アプリケーション] を選択します。

1. プロジェクトの参照に Microsoft.Kinect.dll 1.8 を追加します。

1. NuGet の [KLibrary.ComponentModel](https://www.nuget.org/packages/KLibrary.ComponentModel/) をインストールします。

1. [AppModel.cs](https://github.com/sakapon/Tutorials-2014/blob/master/KinectTutorial02/BodyTracker/AppModel.cs) を追加して実装します。  
  指先の座標を追跡します。

1. [MainWindow.xaml](https://github.com/sakapon/Tutorials-2014/blob/master/KinectTutorial02/BodyTracker/MainWindow.xaml) を実装します。  
  指先の座標を表示するには、ItemsControl コントロールを利用します。
