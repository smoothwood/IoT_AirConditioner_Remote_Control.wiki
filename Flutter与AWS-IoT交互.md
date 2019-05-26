为了实现Flutter与AWS IoT交互，首先我们需要构建一个服务器程序。服务器程序接收Flutter端发送过来的命令，再转发至AWS IoT。
我们没有使用Flutter直接发送命令道AWS IoT的原因是，访问AWS IoT需要AWS的IAM 账号，直接将此账号存储于手机端不现实(考虑在实际应用中会有许多用户，给每个用户注册一个IAM账号并非最佳实践）。同时，将IAM账号这种敏感信息存于手机端也并非安全。

我们使用NodeJS构建这个服务器端程序，代码如下：[https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/tree/master/code/Server](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/tree/master/code/Server)

有几点需要注意，使用以上代码需要首先安装4个依赖包，分别是：
1. aws-signaturev4-generator, 此包用于生成访问AWS IoT的签名URL
2. mqtt，此包用于发送mqtt消息
3. express，用于构建RESTful API
4. body-parser，解析Flutter POST到服务器的数据，此例中为JSON

请填写你的AWS IAM Access key ID 和 Secret access key到第九行代码中
使用：node server.js 运行代码，并POST如下格式的JSON到http://127.0.0.1:6666/command
{
"topic":"airconditionertopic",
"messsage":"on"
}

此时消息”on“ 会被发送至AWS IoT。

然后我们再创建一个简单的Flutter程序，post json 数据到刚刚创建的NodeJS服务器端，代码如下：

[https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/tree/master/code/flutter_iot](https://github.com/smoothwood/IoT_AirConditioner_Remote_Control/tree/master/code/flutter_iot)