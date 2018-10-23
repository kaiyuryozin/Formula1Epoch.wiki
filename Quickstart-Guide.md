# [Quickstart Guide](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart)

* [Configuration]()  
  * [Step One: Configure ROS to your IP](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Quickstart-Guide/_edit#configuration)  
  * [Step Two: Change the driving mode](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Quickstart-Guide#step-one-configure-ros-to-your-ip)  
  * [Step Three: Restart your Jetson](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Quickstart-Guide#step-three-restart-your-jetson)  
  * [Step Four: Connect on your controller](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Quickstart-Guide#step-four-connect-on-your-controller)  
* [Autonomous mode](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Quickstart-Guide#autonomous-mode)  
* [Data collection mode](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Quickstart-Guide#data-collection-mode)  
* [Troubleshooting](https://github.com/kaiyuryozin/Formula1Epoch/wiki/Quickstart-Guide#troubleshooting)  

# [Configuration](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#configuration)  

車を運転するには、いくつかの設定を行う必要があります。

  ## [Step One: Configure ROS to your IP](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#step-one-configure-ros-to-your-ip)  

* ワイヤレスネットワークに接続します（イーサネットに接続している間はどこにも行けません）。
* コンソールを開き、`ifconfig`と入力します。
* あなたのIPを探してください。 その間に数ピリオド（たとえば、216.3.128.12）を持つ大きな数字です。 あなたがIP 127.0.0.1を見つけたら、それは正しいものではないので、見てください。 IPを取得したら、それを書き留めておいてください。新しい端末を開いて次のステップに進んでください。
* タイプ `gedit ~/.bashrc`
* 一番下までスクロールして、行を探します。`ROS_IP =`
* 以前に保存したIPと等号の後にIPを置き換えます。

  ## [Step Two: Change the driving mode](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#step-two-change-the-driving-mode) 

* コンソールで`gedit ~/racecar-ws/src/racecar/racecar/scripts/joy_teleop.pyと入力します。

* 行222にスクロールします。行には、「drivemode:ドライブモード」という変数が定義されています。 ドライブするモードに応じて、定義されている番号を変更します。

`drivemode = 0`は自律モードにします。
`drivemode = 1`はteleopモードになります。 このモードは、データを収集したり、楽しんだりするために必要なものです。

  ## [Step Three: Restart your Jetson](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#step-three-restart-your-jetson)  

Jetsonを再起動します。
sashing .bashrcが機能しないので、再起動するまで変更内容が反映されません。

  ## [Step Four: Connect on your controller](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#step-four-connect-on-your-controller)  

コントローラを接続するには、最上部のLogitechボタンを押します。 あなたの車を始めるたびにこれを行う


# [Autonomous mode](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#data-collection-mode)  

車の設定（「設定」を参照）

CDをFormula1EpochのFormula1Epochディレクトリにコピーします。

コマンド./runautoを実行します。 移動を開始するまでに最大2分かかることがあります。 エラー** **が表示され、それらは問題ありません。 数分間何も起こらない場合は、「トラブルシューティング」を参照してください。

車の動きが始まると、すべての電線を外して地面に置き、自律走行するのを見てください。 デフォルトのパスは "left left right right"などですが、drive.pyを編集することによって変更することができます。 drive.pyの編集の詳細については、「ナビゲーション」ページを参照してください。

# [Data collection mode](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#data-collection-mode)  

車の設定（「Configuration:設定」を参照）

`cd Formula1Epoch/datacollectionCD`を`Formula1Epoch/datacollection`ディレクトリに移動します。Formula1Epoch/datacollection

`./collectdata`コマンドを実行します。 移動を開始するまでに最大2分かかることがあります。 エラー** **が表示され、それらは問題ありません。 数分間何も起こらない場合は、「Troubleshooting:トラブルシューティング」を参照してください。

車の動きが始まると、すべての電線を外し、地上に置き、動かします。 キャプチャデータボタンへのデフォルトのバインディングは、パッド上のdボタンです。

収集が完了したら、収集したデータは`~/Formula1Epoch/datacollection`にあります：

ジョイデータは "joydata.txt"にあります

カメラデータはフォルダ「camera」にあります：
`timestamp.txt`にはイメージのタイムスタンプが含まれています
"images"フォルダには、すべてのキャプチャされた画像が含まれています

Lidarのデータは "lidar.txt"のフォルダ "lidar"にあります。

# [Troubleshooting](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#troubleshooting)  

あなたの車が走らない場合、それを修正しようとすることができるいくつかのことがあります：

VESCを充電する。 VESCの充電量が一定の電圧を下回ると、車は走行しません。

racecarターミナルのエラーを確認してください。 「/dev/input/js0を開けませんでした」というエラーが最初の白いテキストと混じって表示される場合は、コントローラを接続していません。 「configuration:構成」のステップ4を参照してください。

再設定してください。 「configuration:構成」を参照してください。