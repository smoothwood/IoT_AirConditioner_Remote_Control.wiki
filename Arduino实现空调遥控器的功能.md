注：这一节使用Arduino Uno讲述收发IR code的原理，如果对这部分知识已经熟悉，可直接进入下一节的学习[将电路接入AWS-IoT平台](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/wiki/%E5%B0%86%E7%94%B5%E8%B7%AF%E6%8E%A5%E5%85%A5AWS-IoT%E5%B9%B3%E5%8F%B0)
Arduino实现空调遥控器的功能包含两个步骤：
1. 首先需要获取空调遥控器发出的信号，比如开机、关机、设置温度等
2. 然后控制Arduino，使Arduino发出相同的信号操控空调

一、获取遥控器信号

所需硬件：
* Arduino UNO
* CHQ1838D 红外接收头
* 跳线
* 面包板

空调（以及电视等家电）的遥控器发出的是红外线信号（infrared，简称IR）。每一个状态对应一个信号编码，如：23度、制冷、强风这3个维度的组合对应一个信号编码；23度、制冷、弱风这3个维度的组合则对应另外一个编码。我们使用**CHQ1838D 红外接收头**，接收空调遥控器的信号。CHQ1838D引脚示意图如下:

![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/CHQ1838D.jpg?raw=true)


电路连接图如下：

![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/IR_code_clone_circuit.jpg)

代码部分：

解析红外接收头收到的数据需要用到IRremote库。首先打开Arduino开发环境，如果还未安装开发环境，可以去Arduino官网进行下载。有Mac OS，Windows和Linux不同版本的选择，根据需要下载相应的安装包进行安装（下载地址：https://www.arduino.cc/en/Main/Software）

打开Arduino开发环境后选择Tools->Manage Libraries... 搜索“IRremote”， 选择“IRremote by shirriff” 进行安装。
现在请用数据线将Arduino与电脑相连，然后在Arduino开发环境中选择File->Examples->IRremote->IRrecvDumpV2 文件，点击Upload按钮将打开的文件写入Arduino板子（你也可以新建一个Arduino文件，比如[IRReader_ac](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/tree/master/code/IRReader_ac)，将IRrecvDumpV2中代码原样拷贝过去）。
写入代码完毕后，在Arduino开发环境中，打开串口监控：Tools->Serial Monitor（波特率选择9600），此时你可以拿着你的空调遥控器（我使用的是海尔的空调遥控器），对着红外接收头按一下开机按钮，你在监控界面里应该可以看到如下图所示的结果：
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/IR_code_incorrect.jpg)
请注意截图中红框内所显示的消息，这条消息告诉我们，IR code太长，需要增加IRremoteInt.h文件中RAWBUF变量的值。这个文件在刚刚所安装的IRremote包中，在Mac上的路径是：/Users/当前用户/Documents/Arduino/libraries/IRremote/
用编辑器打开此文件，找到代码行：
#define RAWBUF  101 
将101改为一个更大的值，最大可以是255，我们将其改成255，保存文件，**然后重启Arduino开发环境**，再次打开IRrecvDumpV2文件（File->Examples->IRremote->IRrecvDumpV2），重新将这个文件上传至Arduino板子。再重新打开Serial Monitor，拿着空调遥控器，对着红外接收头再按一下开机按钮，这时你可以看到监控界面里头记录下了完整的IR code：
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/IR_code_correct.jpg)
有几点需要注意：
1. 从以上截图中可以看到，我使用的这款海尔空调开机键对应的IR code是一个长度为229的数组，我们需要将unsigned int rawData[229]后面的数组保存下来，在后面步骤中，我们要将这个数组中的值通过Arduino发送到空调。
2. 不同的空调品牌或者型号这个数组的长度有可能不一样，这时正常的，在记录这个值的时候可以拿遥控器对着红外接收头多按几次，观察这个数组的长度变化，有些时候因为噪音（干扰），比如遥控器和接收头之间有遮挡，这个数组的长度会有所不同，请确保在无干扰的情况下记录IR code。
3. 你可能会想到一个问题，如果你家遥控器发出的IR code的长度大于了255怎么办,请参见[这篇文章](https://www.analysir.com/blog/2014/03/19/air-conditioners-problems-recording-long-infrared-remote-control-signals-arduino/)，在这篇文章介绍了如何支持800+的数组长度，你也可以直接从这里[下载源代码](https://www.analysir.com/blog/wp-content/uploads/2014/03/Arduino_Record_Long_AirConditioner_Infrared_Signals_10.txt)，并将其放到一个新建的Arduino文件中，并写入Arduino板子。需要注意的是，使用此代码，**需要将CHQ1838D的引脚连接到2号口**。我将以上源码中的54行注释掉了，以便可以方便的将串口监控中的结果拷贝到数组中使用。我修改过的代码[可在这里找到](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/tree/master/code/Arduino_Record_Long_AirConditioner_Infrared_Signals)。

4. 也许你已经观察到了，多次按同一个遥控器上的键（比如开机键），每次取得的IR code是不同的，但是仔细观察几次得到的数组后会发现，尽管几次得到的数组中对应位置的数字也许不同，但是他们的差值确实很小的，数组中的数字其实表示的是高低电平信号持续的时间，持续的时间是可以有误差的，只要误差在范围之类，其IR code（整个数组）表示的意义就是一样的。

二、Arduino发射IR code

有了刚刚取得的IR code（数组），我们就可以搭建电路将IR信号通过Arduino发射出去

所需硬件：
* Arduino UNO
* 红外线发射二极管
* 90欧电阻一个（或相近阻值电阻）
* 跳线
* 面包板

电路图如下：
![](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/blob/master/img/IR_code_sender_circuit.png)

代码部分：

打开Arduino开发环境，Arduino开发环境中选择File->Examples->IRremote->IRsendRawDemo,拷贝代码，新建一个Arduino文件[IRSender_ac](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/tree/master/code/IRSender_ac)，将所有代码拷贝到新建文件,用刚刚取得的数组，替换代码中32行中的数组，保存文件，将代码写入Arduino板子。

现在你可以将你的红外发射二极管对准空调，每过五秒钟，你所截取的IR code就会被发送至空调。如果空调没有反应，请调整红外发射二极管的朝向，确保正对空调，且距离不要过远。
在实际操作时，可以用电池盒给Arduino 供电，将电池盒、面包板以及Arduino 放置在一个硬板上，移动硬板，调整到空调的距离。硬板主要确保电路连接的稳定，如果用手直接拿着电池盒、面包板和Arduino，很难避免它们之间不会相对移动，又因为电路目前是通过跳线连接，跳线的移动可能会使发射出去的IR信号中夹杂噪音，从而导致发射出去的信号不能操控空调。

下一节，我们将把将电路接入AWS IoT。

有问题请发送邮件到 ycm@outlook.com





