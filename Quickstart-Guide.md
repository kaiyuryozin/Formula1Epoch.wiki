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
  ## [Step Three: Restart your Jetson](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#step-three-restart-your-jetson)  
  ## [Step Four: Connect on your controller](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#step-four-connect-on-your-controller)  
# [Autonomous mode](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#data-collection-mode)  
# [Data collection mode](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#data-collection-mode)  
# [Troubleshooting](https://github.com/NVIDIA-Jetson/Formula1Epoch/wiki/Quickstart#troubleshooting)  