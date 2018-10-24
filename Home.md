[Welcome to the Formula1Epoch wiki](https://github.com/NVIDIA-Jetson/Formula1Epoch)

![](https://camo.githubusercontent.com/6ebe7ff1705d94d146142f2c4c6af4d0bb170014/68747470733a2f2f617567757374743139382e6769746875622e696f2f627773692d7265706f72742f6173736574732f696d672f726163656361725f68617264776172652e706e67)

# [HOME](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki)
* [HOME](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki)  
 　[Introduction]()  
 　[Project Summary]()  
 　[Table of Contents]()  
* [Quickstart]()  
　　[Start auto mode]()  
* [Data]()  
　　[Data Collection]()  
　　[Our Data]()  
* [Helpful Tools and Tips]()  
　　[Problems we faced]()  
　　[Common problems & fixes]()  
　　[Code snippets]()  
* [Networks & Systems]()  
　　[PeopleNet]()  
　　[SteerNet]()  
　　[Navigation]()  

## ソフトウェア要件

両方の車のために、私たちはジェットソンをジェットパックで爆発させた。これは、プロジェクトに必要なC ++依存性のほとんどまたはすべてをインストールするはずです（注：フラッシュするには外部のUbuntuホストマシンが必要です）。 https://github.com/dusty-nv/jetson-inferenceに従って、CUDA、適切なGPUドライバのインストールなどがあることを確認してください。

多くのPythonの依存関係や、ロボットのさまざまな部分のドライバについては、JetsonHacks.comで簡単なスクリプトとチュートリアルをチェックしてインストールすることを強くお勧めします。 ROS、またはRobot Operating Systemは、車を制御するための素晴らしいツールだが、最初は非常に扱いにくいものである--JetsonHacksにもそのスクリプトがある！

PeopleNetの人々を検出するコードの多くについては、Dustin Franklinが作成したディレクトリであるjetson-inferenceからの助けを求めました。これはhttps://github.com/dusty-nv/jetson-inferenceで確認できます。 PeopleNetのニーズに合わせてコードを修正して修正しました。

## ソフトウェアプロセス

Pythonで作成したカスタムの再帰的なバックトラックを使ってマップを生成するナビゲーションネットワークがあります。

当社のPeopleNetは、Caffe + DIGITSニューラルネットワークライブラリを使用して外部GPUサーバー上でネットワークをトレーニングし、その後、https://github.com/dusty-nv/jetson-inference "jetson-inference"の助けを借りてC ++で構築されました。 Jetsonsに展開してください。 Googleでは、GoogLeNetの重み付きDetectNetフレームワークを使用し、自らラベル付けした人物画像を使用して訓練しました。

私たちのSteerNetは、適切な時にロボットを回転させます.Tensorflowバックエンドの上に構築されたユーザーフレンドリーなニューラルネットワークトレーニングライブラリであるKerasを使用して、Pythonで別のプロセスを実行します。 画像とLiDAR入力とステアリングを制御するためのジョイスティック出力からなるトレーニングデータを使用してGPUサーバ上でトレーニングを行います。 我々はトレーニングのために約4万のトレーニングサンプルを取得しようとしています。

## 開始する

* Dusty-NV、jetson-inference、2日間のデモ、作成する可能性のあるモデルの展開をご覧ください。  
[kaiyuryozin/jetson-inference](https://github.com/kaiyuryozin/jetson-inference/wiki)　　[https://github.com/dusty-nv/jetson-inference](https://github.com/dusty-nv/jetson-inference)  

* DonkeyCarのKerasとSteerNetの使い方をチェックしてください。  
[https://github.com/fchollet/keras](https://github.com/fchollet/keras)   
[https://wroscoe.github.io/keras-lane-following-autopilot.html](https://wroscoe.github.io/keras-lane-following-autopilot.html)  

* インストールと設定に関するすべてのことについてJetsonHacksをチェックしてください。  
[http://www.jetsonhacks.com/](http://www.jetsonhacks.com/)  
[http://www.github.com/jetsonhacks](http://www.github.com/jetsonhacks)  

* 最後に、あなたが必要とする基本的なガイダンスや欠落していることがあれば、問題を投稿してください！
