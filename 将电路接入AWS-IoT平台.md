在这一节中，我们将把可以发射IR code的电路接入AWS IoT。
首先，我们要**抛弃**上一节中做好的Arduino Uno IR code发射电路。
是的，你没有看错，我们将抛弃Arduino Uno，转而用ESP12-E（NodeMCU1.0）代替Arduino Uno。
Arduino Uno自身不带WI-FI模块，因此在不加其他模块的情况下，无法连入互联网。NodeMCU是一个开源的物联网平台，你可以将它理解成Arduino Uno+WI-FI。

一、连接Arduino IDE和ESP-12E
要使用ESP12-E，首先我们需要配置Arduino IDE使ESP12-E可以与Arduino IDE进行连接
1. 进入Arduino IDE->Preference..., 将如下字符串填入**Additional Boards Manager Urls**:
http://arduino.esp8266.com/stable/package_esp8266com_index.json
2. Arduino IDE->Tools->Board->Boards Manager,在搜索框中输入：**esp8266**，选择**2.4.2** 版本进行安装（必须选择这个版本，其他版本跟后面需要安装的库有兼容性问题），如下图。
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/install_esp8266_2.4.2.jpg)
3. 安装Virtual COM Port 驱动程序， 进入这个地址（https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers），下载与你操作系统对应的驱动进行安装，安装完毕后， 重启电脑。

4. 将ESP12-E通过USB线与电脑相连，重新打开Arduino IDE，并设置Board和Port如下图所示：

![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/board_port_setting.jpg)

5. 这时你可以看一下代码是否可以被写入ESP12-E，从而检测连接是否成功。选择Arduino IDE->File->Examples->ESP8266->Blink文件，并写入ESP12-E，如果之前的配置正确，你可以看到ESP-12E上的小灯开始闪烁。

二、在AWS IoT上新建Thing
这里省略如何注册AWS账号的步骤，假设你已经有一个AWS的账号，如果还没有AWS账号，你可以根据网上的教程或者说明注册一个。
1. 使用你的AWS账号，登录AWS，进入AWS首页。在**Find Services**中输入IoT Core并选中，进入AWS IoT管理界面。
2. 在左边菜单中选择Manager->Things，在右边界面中点击Create按钮。在新打开页面中选择Create a single thing。
3. 在新打开页面中给这个Thing命个名，这里我将其命名为AirConditioner，其他输入都不填写，直接点击页面最下面的Next，进入下一页。
4. 这一页是给这个Thing创建一个证书，该证书以及这一步中生成的private key需要下载到ESP-12E中，以便ESP-12E可以通过证书与AWS IoT进行安全连接。在ESP12-E中安装证书的步骤相对复杂，所以在这个项目中，我们使用IAM（key和secret）的方式连接ESP-12E和AWS IoT。所以在这一步请选择“Create thing without certificate”。Thing就创建完成了。
5. 下面我们进入IAM（Identity and Access Management）新建一个用户。
6. 回到AWS首页，在**Find Services**中输入IAM并选中，进入Identity and Access Management管理界面。
7. 在左边菜单中选择Users，然后在右边窗口中选择Add user。
8. User name 我们输入AirConditionerUser，Access Type选择Programmatic access，点击Next按钮。
9. 选择Attach existing policies directly，然后点击Create policy按钮，在新弹出的页面中，设置如下图，Service选择IoT，Actions选择All IoT actions (iot:*)，Resources选择All Resources，然后点击Review policy，给这个policy一个名字，这里就叫AirConditionerPolicy吧。然后点击Create policy按钮
**注意：在真实项目中，这么设置policy相当凶险，拥有这个policy的用户权限极大，所以请根据你的实际情况在真实项目中设置合理的policy。**
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/aws_IAM_policy.jpg)
10. 回到刚刚添加用户的页面，刷新一下，你讲看到AirConditionerPolicy出现在下面的Policy 列表中，选择它，并点击Next按钮，在下一个页面中也直接点击Next按钮，然后再点击Create user按钮。
11. 用户创建完成，你将看到Access key ID和Secret access key两个值，请拷贝下来，你也可以下载csv文件。这两个值在ESP-12E访问AWS IoT的时候需要使用。
12. 回到IoT Core，在左边菜单中选择Manage->Things，在右边窗口中选择我们刚刚创建的Thing：AirConditioner，然后点击Interact，然后可以看到如下图所示的界面，请记录红框中的值，后面需要使用。
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/aws_iot_interact_info.jpg)

三、配置ESP-12E使用MQTT

MQTT被广泛使用在物联网通信中，我们这个项目就是使用MQTT让ESP12-E和AWS IoT进行通讯。MQTT协议的具体内容请在网上查找，基本上MQTT是使用订阅/发布的方式进行信息传输。一个叫Broker的东西会来管理订阅和发布。订阅和发布时基于Topic的，你可以定义Topic（一个或多个都可以），但凡订阅了这个Topic的客户端，当有新消息发布到这个Topic的时候，Broker就会向所有订阅了这个Topic的客户端进行广播。在咱们这个项目中，AWS IoT扮演Broker的角色，用来控制空调的手机是消息的发布者，而ESP12-E则是消息的订阅者。
要使ESP-12E可以与AWS IoT进行通信，我们首先需要安装几个额外的库。
1. 请访问这个页面https://github.com/odelot/aws-mqtt-websockets
根据说明，依次在Arduino IDE中安装如下几个库：
* aws-sdk-arduino：https://github.com/odelot/aws-sdk-arduino
* arduinoWebSockets：https://github.com/Links2004/arduinoWebSockets
* PubSubClient ：https://github.com/knolleary/pubsubclient
* aws-mqtt-websockets：https://github.com/odelot/aws-mqtt-websockets
安装方式为在git hub中下载这几个库的zip包，如下图：
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/download_library.jpg)
然后回到Arduino IDE->Sketch->Include Library->Add ZIP Library... 选择你刚刚下载的zip文件，库就安装好了。请依照这个步骤，安装上面的4个库。
2. 在Arduino IDE 中新建一个文件esp12e-aws-iot.uno，然后将Arduino IDE->File->Examples->aws-mqtt-websockets-master->aws-mqtt-websockets-example-pubsubclient中的代码拷贝到这个文件，然后用上面11， 12步中记录的值替换以下代码中的值：


`char aws_endpoint[]    = "your-endpoint.iot.eu-west-1.amazonaws.com";`

`char aws_key[]         = "your-iam-key";`

`char aws_secret[]      = "your-iam-secret-key";`

`char aws_region[]      = "eu-west-1";`

`const char* aws_topic  = "$aws/things/your-device/shadow/update";`


用你正在使用的WI-FI连接信息，替换以下两行代码中的值：

`char wifi_ssid[]       = "your-ssid";`

`char wifi_password[]   = "your-password";`

3. 一切就绪，下面可以将你的代码上传到ESP12-E了，上传完毕之后，在Arduino IDE中打开Serial Monitor， Tools->Serial Monitor （波特率选择115200）。
4. 回到IoT Core，在左边菜单中选择Test，在右边界面中选择Publish to a topic，然后将上面第12步中的：$aws/things/AirConditioner/shadow/update 值填入，如下图：
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/aws_iot_publish_topic.jpg)
然后点击Publish to topic 按钮，这时，在Arduino IDE 的Serial Monitor窗口中，可以看到AWS IoT发送过来的消息，如下图：
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/message_from_aws_iot.jpg)

至此，ESP12-E与AWS IoT的通信完成了，下面我们将在ESP12-E上实现发射IR code的功能。

四、 ESP12-E发射IR code
所需硬件：
* ESP-12E（NodeMCU 1.0）
* 红外线发射二极管
* 90欧电阻一个（或相近阻值电阻）
* 跳线
* 面包板

电路图如下：

![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/IR_code_sender-esp12-e_circuit.png)

实物连接图如下：

![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/IR_code_sender-esp12-e_circuit.JPG)

要使ESP12-E发射IR code，我们还需要安装一个库
1. 打开Arduino IDE->Tools->Manage Libraries...查找IRremoteESP8266并安装，如下图：
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/IRremoteESP8266_library.jpg)

2. 新建一个Arduino文件：IRSender_ac_esp12-E.uno，将这个链接中的代码拷贝进去
https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/code/IRSender_ac_esp12-E/IRSender_ac_esp12-E.ino

注意，请将42行中的数组，替换成你需要发送到你家空调的IR信号数组。

调试成功后，这一节的最后一步是将与AWS IoT交互的代码与ESP12-E发射IRCode的代码进行合并，最终合并后的代码可在这里找到:
https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/code/esp12e-aws-iot/esp12e-aws-iot.ino

请注意修改以下代码行的值，注意，这里的topic我使用的是airconditionertopic，请在AWS IoT 中publish 消息的时候相应的修改topic

`char wifi_ssid[]       = "your ssid";`

`char wifi_password[]   = "you wifi password";`

`char aws_endpoint[]    = "xxxxxx.iot.ap-northeast-1.amazonaws.com";`

`char aws_key[]         = "aws IAM access key";`

`char aws_secret[]      = "aws IAM secret access key";`

`char aws_region[]      = "ap-northeast-1";`

`const char* aws_topic  = "airconditionertopic"; // set topic, publish message to this topic`



在下一节中，我们将使用Flutter创建一个手机App，用于和AWS IoT交互，从而控制ESP12-E，最终实现远程控制家中的空调
有问题请发送邮件至 ycm@outlook.com