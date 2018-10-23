# [Neural Net Frameworks: Caffe DIGITS](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Caffe---DIGITS)

[Caffe](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Caffe---DIGITS#caffe)   
* [The Framework Itself](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Neural-Net-Frameworks:-Caffe-DIGITS#the-framework-itself)  
* [DIGITS](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Neural-Net-Frameworks:-Caffe-DIGITS#digits)  
* [Jetson-Inference and Deployment on the Edge](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Neural-Net-Frameworks:-Caffe-DIGITS#jetson-inference-and-deployment-on-the-edge)  
  * [Some Issues](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Neural-Net-Frameworks:-Caffe-DIGITS#some-issues)  


## [The Framework Itself](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Caffe---DIGITS#the-framework-itself)  

CaffeはUC Berkeleyの学生と教授によって、特に画像認識で強力な深い学習のために作られました。 C ++で書かれたPeopleNetのために使っています。 Caffeの多くはテキスト形式のネットワークを「prototxt」というファイルに作成し、訓練できる「カフェモデル」と呼ばれる訓練されたウェイトに重点を置いています。 したがって、転送学習は、明示的な「プルーニング」やネットワークの圧縮を必要とすることなく、非常に簡単になります。

## [DIGITS](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Caffe---DIGITS#jetson-inference-and-deployment-on-the-edge)  

DIGITSはNVIDIAが提供するトレーニング用プラットフォームで、外部GPUサーバーまたはGPUホストマシン上のCaffeとTorchの両方のモデルを効率的にトレーニングすることができます。 これにより、GUI上での簡単なトレーニングが可能になります。これは、まだ開発中のGPUユニバースでは実現しにくいものです。 お使いのマシンでDIGITSプラットフォームを使用する方法の詳細については、https://github.com/dusty-nv/jetson-inferenceをご覧ください。 デプロイ可能なモデルを構築するプロセスについて私たちが指導してくれたことは、すばらしいガイドラインです。

## [Jetson-Inference and Deployment on the Edge]()  

Jetson TXプラットフォーム上にカフェモデルを展開するために以前に作成された方法であるjetson-inferenceを使用しました。 私たちは、私たちが必要とするカフェモデルを常に使用し、継続的に保存した画像ファイルを「バッファ」として使用できるように、私たちのニーズに合わせてこれを修正しました。 Jetson上でのDIGITSの使用からインストールまでのすべてを網羅していますので、特に「2 Days to Demo」の部分をご覧ください。

### [Some Issues](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Caffe---DIGITS#some-issues)  

私たちのプロジェクトでは、このプロセスを他のプロセスと同時に実行することに問題がありました。 デモで使用したdetectnet-consoleファイルを実行すると、あまりにも多く実行するとシステムがクラッシュすることがあります。 カフェモデルを配備するのはあなたのマシンにとっては少しコストがかかるので注意が必要です。

起動とシャットダウンには多くの時間がかかります（最大1秒間）ので、特に時間がかかっている場合は注意が必要です。 時間もかなり矛盾しています。

PyCaffeは、特にJetsonを使用している場合は、非常に推奨されません。 Caffe C ++ライブラリとは対照的に、依存関係をインストールするのは苦痛です。 それに加えて、私たちの経験から言えば、言語はかなりバグがあり、適切な文書は少し難しいです。 PyCaffeのサポートが増えるまで、CaffeをC ++で使用すること、あるいは別の言語に切り替えることを強く推奨します。
