# [Neural Net Frameworks: Keras and Tensorflow](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow)  

[Keras](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Neural-Net-Frameworks%3A-Keras-and-Tensorflow/#keras)  
　[Changing Keras Backend]()  
[Installation + Dependencies]()  
　[Issues with Keras]()  
　[Installation of Tensorflow]()  
[Our Network in Keras]()  
[SteerNet]()  
　[The Image Subnetwork]()  
　[The LiDAR Subnetwork]()  
　[Concatenation]()  
　[Getting Data]()  
　[Issues]()  

## [Keras](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#keras)  

Kerasは、ユーザーフレンドリーなAPIとフレームワークであり、GoogleのTensorflow、あるいはTheanoライブラリの上に構築されています。 私たちは、ネットワークを作り、デバッグし、それらを非常に高いレベルで展開するのは本当に簡単だと分かりました。 トランスファーラーニングは、事前にトレーニングされた「h5」モデルを保存して読み込む機能によっても簡単に行えます。 しかし、低レベルで、特に上級プログラマにとって、Tensorflowは微調整の方が良いかもしれません。

　[Changing Keras Backend](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#changing-keras-backend)  

Kerasバックエンドの変更  

Keras設定ファイルは、$ HOME / .keras / keras.jsonにあります。 注：このファイルが存在しない場合は作成できます。 デフォルト設定ファイルは以下のようになります：
```
{
    "image_data_format": "channels_last",
    "epsilon": 1e-07,
    "floatx": "float32",
    "backend": "tensorflow"
}
```
バックエンドを変更することで、TensorflowとTheanoを切り替えることができます。

[Installation + Dependencies](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#installation--dependencies)  
　[Issues with Keras](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#issues-with-keras)  
　[Installation of Tensorflow](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#installation-of-tensorflow)  
[Our Network in Keras](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#our-network-in-keras)  
[SteerNet](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#steernet)  
　[The Image Subnetwork](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#the-image-subnetwork)  
　[The LiDAR Subnetwork](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#the-lidar-subnetwork)  
　[Concatenation](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#concatenation)  
　[Getting Data](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#getting-data)  
   [Issues](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#issues)  