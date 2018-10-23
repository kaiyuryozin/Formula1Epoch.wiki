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

最後に、Jetsonに簡単にインストールできるライブラリ！ いいえ、真剣に、シンプルな「pip install keras」がトリックです！ Kerasは、Scanoと一緒にTheanoライブラリをネイティブにインストールします。これにより、すぐにKerasでコーディングすることが容易になります。 TensorflowでJetson GPUを実行するには、コードを実行するだけで簡単です！ しかし、Theanoでは、GPUを正しく動作させるために単純なフラグを渡す必要があります。

　[Issues with Keras](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#issues-with-keras)  

場合によっては、Scipyがバージョン0.19.0のコンパイルエラーを表示することがあります。 その場合は、Scipyのインストールキャッシュを削除し、Scipyの古いバージョンをあらかじめ0.17.0または0.14.0のようにインストールしてください。

フラグを間違って呼び出さない限り、Theanoはエラーを起こすべきではありません。 「このバージョンのcudaは非難されていますが、それに注意を払わない」という警告が表示されます。

　[Installation of Tensorflow](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#installation-of-tensorflow)  

このチュートリアルに従うことをお勧めします：[https://syed-ahmed.gitbooks.io/nvidia-jetson-tx2-recipes/content/first-question.html](https://syed-ahmed.gitbooks.io/nvidia-jetson-tx2-recipes/content/first-question.html)、TX1については：[https://github.com/jetsonhacks/installTensorFlowTX1installTensorFlowTX1](https://github.com/jetsonhacks/installTensorFlowTX1installTensorFlowTX1)。 あらかじめJetsonをどのように設定したかによっては時々起こるランダムなバグがたくさんあります。 通常、これらはシンボリックリンクの欠落や、Jetson内の適切なルートディレクトリからのファイルの欠落に関連しています。 これがうまくいかなければ、Theanoは常に素晴らしい選択肢です！ 実際、EpochはTensorflowインストール内のバグのためにTheanoバックエンドを使用しています。

[Our Network in Keras](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#our-network-in-keras)  

私たちのネットワークは、DonkeyCar DIY racecarモデルのステアリングオートパイロットチュートリアルからインスピレーションを受けています。 彼らは単純な畳み込みニューラルネットワークを構築し、私たちは自分たちの仕事のためにインスピレーションを得ました。 私たちは、私たち自身の仕事のためにそれの背後にあるコンセプトを大きく変え、最終的なネットワークを作り出すために異なる出力を持つ異なるレイヤーを追加しました。 trainNewブランチでは、私たちが作成しテストしたすべてのネットワークを見つけることができます。

[SteerNet](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#steernet)  

SteerNetは、単純な畳み込みニューラルネットワーク、つまり画像データを取り込むCNNと、LiDARデータを取り込む簡単で完全に接続されたネットワークのコンパイルです。 サブネットワークは、サブネットワークの出力で構成される一種の「コンパイルネットワーク」を使用して連結されています。 この連結の出力は、-1から1のジョイスティックターン値です。

　[The Image Subnetwork](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#the-image-subnetwork)  
　[The LiDAR Subnetwork](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#the-lidar-subnetwork)  
　[Concatenation](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#concatenation)  
　[Getting Data](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#getting-data)  
   [Issues](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Neural-Net-Frameworks:-Keras-and-Tensorflow#issues)  