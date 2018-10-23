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
### 　[PeopleNet C++ File Contents](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Demos#peoplenet-c-file-contents)  
### 　[Python PeopleNet Helper Files](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Demos#python-peoplenet-helper-files)  
### 　[Handling of File Exchange](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Demos#handling-of-file-exchange)  

