Python order函数 返回对应字符的Ascall码

symbol:网络的定义

context:我们用来执行设备的列表

model模块：

bind : Prepares environment for the computation by allocating memory.

allocate memory given the input data and label shapes

metric.create:Creates evaluation metric from input metric name. 根据输入度量的名字来创建度量标准

#use accuracy as the metric

metric = mx.metric.create('acc')

我们可以认为model是一个机器，这个机器可以执行symbol定义的的网络程序

BaseModel； The base class of a module

Module: Module is a basic module that rap a symbol

SequentialModel:A SequentialModel is a container module that can chain multiple modles

BucketingModle: This module helps to deal efficiently with vary-length inputs

numpy.ravel 返回一个连续扁平的数组

Group Multiple Symbols将多个symbols组合到一起,例如可以将softmax和线性回归层进行联合

['softmax_output', 'regression_output']

symbol和NDarray相比，一个重要的区别是我们首先声明计算然后将计算绑定到要运行的数据。

module的eval方法联合了bind方法和forward方法




