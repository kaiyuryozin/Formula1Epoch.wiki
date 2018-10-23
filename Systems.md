# [Systems](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Systems)  

1. [PeopleNet](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Systems#peoplenet)  
1. [SteerNet](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Systems#steernet)  
1. [Navigation and the Hamilton Problem](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Systems#navigation-and-the-hamilton-problem)  

## [PeopleNet](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Systems#peoplenet)  
 
私たちは標準のUbuntuホスト上のNuidia Tesla P40とQuadro GPUでCaffeとDIGITSを使ってニューラルネットワークを作りました。 プラットフォームを使い始めるには、以下のリンクに示すように、2日間のデモまたは2D2ADを使用することを強くお勧めします。 ネットワークは、レッグ/パーソナルデータを使用してDIGITSプラットフォーム上のDetectNetとGoogLeNetベース上に構築され、jetson-inferenceリポジトリのdetectnet-cameraスクリプトを通じてデプロイできます。 [https://github.com/dusty-nv/jetson-inference]https://github.com/dusty-nv/jetson-inference()

## [SteerNet](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Systems#steernet)  

私たちはRCカーロボットを訓練するための視覚的認識のみに基づいてロボットを操縦するためのコードを作成しました。 これは、このリンクのDIY Donkey Carステアリングコードに基づいています：[https://wroscoe.github.io/keras-lane-following-autopilot.html](https://wroscoe.github.io/keras-lane-following-autopilot.html)。我々は、3つの畳み込み層と1つの完全連結層からなる基本的なニューラルネットワークを使用します 操舵に相関する単一の線形出力を有する。 イメージは入力です。 ここのモデルは、Tensorflowバックエンド上に構築されたプラットフォームであるKerasに組み込まれています。

## [Navigation and the Hamilton Problem](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Systems#navigation-and-the-hamilton-problem) 

正しい順序で正しいSteerNet方向を実行するには、人を探す前に計画を立てる必要があります。残念ながら、すべてのノード（ここではピクセル）を個別にチェックすることなくパスを見つけるアルゴリズムを作ることは不可能であることが証明されています。これは効率を問題にするので、すべてのノードを一度だけチェックするために総当たりの解を使用するアルゴリズムを選択する必要がありました。私たちがやって来た解決策は、再帰的なバックトラッキングと呼ばれるアルゴリズムです。再帰的なバックトラックは単純です。あなたが行き止まりに達するまで動き続けます。一度やり直すと、すでに終了していないノードから出て別の方向に移動するまで、すでにチェックしたノードを逆方向に移動し、行き止まりに達するまでその新しい方向に移動します。このプロセスを繰り返すと、ノードを2度読み取らずにマップ内のすべてのノードに到達します。これは、大規模な地図上のパスを10分以内に見つけるのに十分効率的になります。オペレータが既に事前設定された経路を持っているビルディングでレースカーを使用する場合は、ブルートフォースパスを使用する必要はありません（たとえば、あるビル/ビルに固有のロボットは、効率的な経路を人間が選択することができる）。
