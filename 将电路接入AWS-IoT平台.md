在这一节中，我们将把可以发射IR code的电路接入AWS IoT。
首先，我们要**抛弃**上一节中做好的Arduino Uno IR code发射电路。
是的，你没有看错，我们将抛弃Arduino Uno，转而用ESP12-E（NodeMCU1.0）代替Arduino Uno。
Arduino Uno自身不带WI-FI模块，因此在不加其他模块的情况下，无法连入互联网。NodeMCU是一个开源的物联网平台，你可以将它理解成Arduino Uno+WI-FI。