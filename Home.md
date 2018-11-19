### Welcome to the roboclaw_ros-1 wiki!
# roboclaw_ros


これは、[Ion Motion Control](http://www.ionmc.com/)製のRoboclawモーターコントローラのROSドライバです。

> HELP：私はロボの爪を使用していない別のプロジェクトで忙しかったです。 
>あなたが貢献者になり、このことを生かし続けるのに役立つなら、私にメッセージしてください！


## 始める前に
このパッケージを使用する前に、Roboclawの速度PIDを較正する必要があります。これにより、フリーソフトウェアIonMotionのインストールが再開されます（Windowsのみ）。ちょうど速度の位置を調整する必要はありません。

[ユーザーマニュアル](http://downloads.ionmc.com/docs/roboclaw_user_manual.pdf)から：

IonMotionには、速度と位置の値をオートチューニングするオプションがあります。  
これらのオプションを使用するには、エンコーダーとモーターが正しい方向に動いていることと、モーターの基本的なPWM制御が期待通りに機能することを確認する必要があります。  
これを行うには、[IonMotion](http://downloads.ionmc.com/software/IonMotion/ionmotion.htm)のPWM設定画面に行きます。  
モータースライダーを上にスライドさせてモーターを前方に動かします。  
エンコーダの値が増加していることを確認してください。
モータの配線またはエンコーダの配線を逆にしないでください。

位置制御に自動チューニングを使用する場合は、最初にモーターのQPPS値を設定する必要があります。  
Velocityオートチューンとは異なり、QPPS値は自動的に測定されません。  
これは、ほとんどの位置制御システムの移動範囲が限られているためです。  
モーターのQPPS値を手動で設定したら（たとえば、モーターが実行できる最高速度）、位置自動チューニングを続けることができます。

次に、チューニングするモーターのオートチューンボタンをクリックします。  
オートチューン機能は、モーターの最適な設定を決定しようとします。  
ベロシティ設定ウィンドウでは、ベロシティをオートチューニングします。  
位置設定ウィンドウには、単純なPD位置コントローラ、PID位置コントローラ、またはカスケード位置/速度コントローラ（PIV）を調整するオプションがあります。  
カスケード調整はモータの速度と位置の両方の値を決定しますが、始動前にQPPSを手動でモータに設定する必要があります。  
オートチューン機能は、通常は妥当な値を返しますが、ほとんどの場合、最適なパフォーマンスを得るために手動で調整する必要があります。

## 使用法
```
あなたのcatkinワークスペースにレポをクローンするだけです。  
これには、ROSパッケージとモータコントローラドライバが含まれています。  
devポートを使用するためのパーミッションを持っていることを確認してください。
```
## パラメーター
起動ファイルは、コマンドラインで引数を指定して設定することも、起動ファイルやrosparamサーバの値を変更することもできます。

| Parameter       | Default       | Definition                                        |
|:----------------|:--------------|:--------------------------------------------------|
| dev             | /dev/ttyACM0  | Dev that is the Roboclaw                          |
| baud   	  |  115200       | Baud rate the Roboclaw is configured for          |
| address         |  128          | The address the Roboclaw is set to, 128 is 0x80   |
| max_speed       |    2.0        | Max speed allowed for motors in meters per second |
| ticks_per_meter | 4342.2        | The number of encoder ticks per meter of movement |
| base_width      |    0.315      | Width from one wheel edge to another in meters    |

## トピック
Subscribed/cmd_vel（[geometry_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)）  
Velocity commands for the mobile base. Published/odom（[nav_msgs/Odometry](http://docs.ros.org/api/nav_msgs/html/msg/Odometry.html)）
Odometry output from the mobile base.

IF SOMETHING IS BROEKN: 問題を提出してください。  
修正が必要なものを追跡するのがずっと簡単です。  
また、問題を解決した他の人たちが貢献できるようにします。   
あなたが混乱していると私に電子メールを送ってもらえたら、私はreadmeの中で何か見落としているかもしれません。