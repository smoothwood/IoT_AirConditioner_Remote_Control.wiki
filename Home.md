现在许多新出厂的空调已经可以方便地接入物联网（IoT），使用户可以远程操控。但对于早年生产的空调，通常只配有遥控器，用户只能在有限的距离中面对空调进行操作。

重庆的夏天，室内跟室外一样热，如果能预计什么时候回家，可以使用空调的定时开机功能，在回家之前给室内降温。但如果回家时间未知，就只能回家之后再开空调，温度降下来之前，每一秒钟都是煎熬。在重庆经历过夏天的的人都有深刻体会。如果没有，欢迎各位7，8月的时候来重庆发抖音。

所以，该项目的目标是使用Arduino实现空调遥控器的功能，同时将此Arduino 接入物联网平台，从而实现在异地操作空调，在回家之前提前开机降温。

该项目包含以下3个部分：

1. [Arduino实现空调遥控器的功能](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/wiki/Arduino%E5%AE%9E%E7%8E%B0%E7%A9%BA%E8%B0%83%E9%81%A5%E6%8E%A7%E5%99%A8%E7%9A%84%E5%8A%9F%E8%83%BD)
1. [将电路接入AWS IoT平台](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/wiki/%E5%B0%86%E7%94%B5%E8%B7%AF%E6%8E%A5%E5%85%A5AWS-IoT%E5%B9%B3%E5%8F%B0)
1. [通过手机与AWS IoT进行交互，从而控制自制的空调遥控器，手机App部分将使用Flutter实现](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/tree/master/code/flutter_iot)