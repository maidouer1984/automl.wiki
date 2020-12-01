AutoML相关技术点介绍

1、NAS技术

2016年，Google发表论文NeuralArchitecture Search with Reinforcement Learning，他们使用强化学习进行神经网络结构搜索（NAS），并在图像分类和语言建模任务上超越了此前手工设计的网络。如图1所示，经典的NAS方法使用RNN作为控制器（controller）产生子网络（child network），再对子网络进行训练和评估，得到其网络性能（如准确率），最后更新控制器的参数。

![](http://5b0988e595225.cdn.sohucs.com/images/20190715/0b32a1d411d14bdb8f5a2179bb444d3f.jpeg)
图1