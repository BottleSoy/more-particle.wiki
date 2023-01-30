# 粒子名称: soy:seq
## 灵感
如果将一切数据解耦，你会发现所有的内容都是由一组组数据编写而成，抛开一切的计算，只有数据的洪流，让数据引导粒子完成在空间中的华尔兹。
***

粒子格式:
```
soy:seq [<x at tick0>, <x at tick1>...] [<y at tick0>, <y at tick1>...] [<z at tick0>, <z at tick1>...] <age> <random> [<c at tick0>, <c at tick1>...] [<a at tick0>, <a at tick1>...] 
```

示例用法:
```
/[article soy:seq [0,0.1,0.2,0.3,0.4,0.5] [0] [0] 6 1 [16777215] [0.2] ~ ~ ~ 0 0 0 0 0 force 
```