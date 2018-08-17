引自：https://blog.csdn.net/m0_37780420/article/details/80484949

训练自己的数据，输出预测结果很容易出现Nan,表示输出的结果不是一个数，not a number， 最有可能是梯度爆炸造成的，解决该问题的思路大概有如下几种：

1、数据归一化（减小均值和方差，或者加入正则化，例如BN，L2norm）

2、更换参数初始化方法（对于CNN，一般用Xavier或者msra的厨师haunted方法）

3、减小学习率，减小batch size；

4、加入gradient clipping

mxnetde gradient clipping 在optimizer_params中设置参数