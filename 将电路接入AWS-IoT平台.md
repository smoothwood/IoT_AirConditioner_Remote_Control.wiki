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

5.这时你可以看一下代码是否可以被写入ESP12-E，从而检测连接是否成功。选择Arduino IDE->File->Examples->ESP8266->Blink文件，并写入ESP12-E，如果之前的配置正确，你可以看到ESP-12E上的小灯开始闪烁。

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
9. 选择Attach existing policies directly，然后点击Create policy按钮，在新弹出的页面中，设置如下图，Service选择IoT，Actions选择All IoT actions (iot:*)，Resources选择All Resources，然后点击Review policy，给这个policy一个名字，这里就叫AirConditionerPolicy吧。然后点击Create policy按钮**注意：在真实项目中，这么设置policy相当凶险，拥有这个policy的用户权限极大，所以请根据你的实际情况在真实项目中设置合理的policy。**
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/aws_IAM_policy.jpg)
10. 回到刚刚添加用户的页面，刷新一下，你讲看到AirConditionerPolicy出现在下面的Policy 列表中，选择它，并点击Next按钮，在下一个页面中也直接点击Next按钮，然后再点击Create user按钮。
11. 用户创建完成，你将看到Access key ID和Secret access key两个值，请拷贝下来，你也可以下载csv文件。这两个值在ESP-12E访问AWS IoT的时候需要使用。
12. 回到AWS IoT，在左边菜单中选择Manage->Things，在右边窗口中选择我们刚刚创建的Thing：AirConditioner，然后点击Interact，然后可以看到如下图所示的界面，请记录红框中的值，后面需要使用。
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/aws_iot_interact_info.jpg)
13. 




