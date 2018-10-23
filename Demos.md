# [Demos](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Demos)  

# [Working Demos](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Demos#working-demos)  
まず、Formula1Epochをホームディレクトリにクローンして、正しく動作するようにします。

1. [SteerNet Demo](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Demos#steernet-demo)  
1. [PeopleNet Demo (+ Realtime)](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Demos#peoplenet-demo--realtime)  
   1. [Compilation of PeopleNet](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Demos#compilation-of-peoplenet)  
   1. [PeopleNet C++ File Contents](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Demos#peoplenet-c-file-contents)  
   1. [Python PeopleNet Helper Files](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Demos#peoplenet-c-file-contents)  
   1. [Handling of File Exchange](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Demos#handling-of-file-exchange)  

## [SteerNet Demo](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Demos#steernet-demo)  

SteerNetは、画像データを評価するためのものとLIDARデータを評価するものの2つのサブネットワークを実行し、その結果を組み合わせてジョイスティックの値を出力して車を操縦する。

デモには、次の構造のデータセットが含まれています。

* Data/  
  * Images/  
    * 0.png  
    * 1.png  
...  
  * LidarData.txt  
  * timestamps.txt    

各画像には対応するジョイスティック値とLIDARがあります。

メモこのプロジェクトを実行する前に、システム要件の依存関係を参照してください。 注意

## [PeopleNet Demo (+ Realtime)](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Demos#peoplenet-demo--realtime)  

PeopleNetはJetsonInferenceのDetectNetスクリプトを使用しており、PeopleNetはGoogleNetの上で人と人の両方のセグメントを検出し、それらの周りにバウンディングボックスを作成しています。 Formula1Epoch /jetson-inference/build/aarch64/bin内で`./detectnet-camera`を使用してカメラをリアルタイムでテストするか、`./detectnet-console`を使用してdemo.jpgの場所にある単一の画像に対して簡単にテストできます。

### 　[Compilation of PeopleNet](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Demos#compilation-of-peoplenet)  

Formula1Epoch / jetson-inference内で、detectnet-cameraおよび-consoleディレクトリ内のc ++ファイルを編集できます。 これらのファイルを作成するには、Formula1Epoch / jetson-inference / buildを開いてcmake ../を実行し、makeを実行して編集内容をコンパイルします。 次に、detectnet-consoleを正しく実行するには、Formula1Epoch / jetson-inference / build / aarch64 / binからコンパイルされたdetectnet-consoleスクリプトを取り出し、Formula1Epoch / jetson-inference / detectnet-consoleに移動して、現在のファイルを置き換えます。 次に、detectNetRun.pyを使用してこのディレクトリから実行できます。

### 　[PeopleNet C++ File Contents](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Demos#peoplenet-c-file-contents)  

detectnet-console.cppファイル内には、CUDAとのインターフェイスと、detectnet.hというヘッダーファイルとのインターフェイスが多数あります。 このファイルは、detectnet.cppというDetectNetカフェモデルの読み込み済みの定義とインターフェースできるので、本当に重要です。 このファイルにはcaffemodelとprototxtへのパスがあり、訓練したものを使ってイメージを推測することができます。

### 　[Python PeopleNet Helper Files](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Demos#python-peoplenet-helper-files)  

./detectnet-consoleを実行し、現在のカメラを使用したい場合（画像を上下逆に表示するバグがあるので、./detectnet-cameraを実行しないでください）、カメラと同じディレクトリにcamera.pyを実行します。 それらをバッファに保存します。 注：これはデモの一部ではなく、リアルタイム検出を確認するためのオプションです。 デモのPeopleNetの一部を実行するには、showvid.pyを実行してデモフレームを表示し、次にdetectNetRun.pyを表示し、最後にshowPeep.pyを実行して検出された人物の画像を表示します。

### 　[Handling of File Exchange](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Demos#handling-of-file-exchange)  

異なるファイルはすべて異なる言語にまたがっており、同時に別々のプロセスとして実行されます。 したがって、端末で各ファイルを順番に実行し終わると、接尾辞 "＆"を追加することをお勧めします。 システムに余裕がある場合は、各ファイルを別々の端末で実行して、簡単に監視できるようにすることをお勧めします。 各ファイルは、同じメモリバッファからの画像を保存/ロードして、ROSまたはprotobufによる画像の交換の必要性を回避する効率的なシステムを作成します。


