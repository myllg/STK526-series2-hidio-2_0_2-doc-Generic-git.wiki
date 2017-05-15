Welcome to the STK526-series2-hidio-2_0_2-doc-Generic-git wiki!

1.修改demo的板引脚定义与自己的板引脚对应 /lib_board/stk_526/stk_526.h

2.修改按钮发送的数据

3.修改报告描述符，报告描述符的定义必须字节对齐（8位）如果定义了5位的数据必须定义3位保留位，因为发送的数据是按字节发送（一字节8位）

4.report_size(1)： 一位表示一个控制项； report_size(2):两位表示一个控制项；

5.report_count(5): 表示定义5个控制项，用usage描述这5项需要控制什么。 实际发送的数据按这个定义取值。

6.如果只有一个usagePage不能有reportID，如果有两个及以上usagePage，需要添加reportID,一个reportID占一个字节。如果有reportID，在发送数据时，需把第一字节定义为reportID（reportID必须在第一字节）




PS:叫你平时多看书就不信，你看连句说都不会话。
                                                                             
                                                                          --------------哥都不知道自己在写些什么( ▼-▼ )