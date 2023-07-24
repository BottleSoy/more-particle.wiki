# 粒子名称: soy:seq
命令格式:
```
soy:seq [<x at tick0>, <x at tick1>...] [<y at tick0>, <y at tick1>...] [<z at tick0>, <z at tick1>...] <age> <random> [<c at tick0>, <c at tick1>...] [<a at tick0>, <a at tick1>...] 
```
* **x** 为粒子的X坐标(相对于粒子的生成位置)
* **y** 为粒子的y坐标(相对于粒子的生成位置)
* **z** 为粒子的z坐标(相对于粒子的生成位置)
* **age** 为粒子的寿命(单位:tick)
* **random** 为粒子的随机寿命(单位:tick，不能填写0，最小填写1)
* **c** 为粒子的颜色(单位:rgb)
* **a** 为粒子的大小(默认例子大小是0.15(具体的不太清楚))
示例用法:
```
/particle soy:seq [0,0.1,0.2,0.3,0.4,0.5] [0] [0] 6 1 [16777215] [0.2] ~ ~ ~ 0 0 0 0 0 force 
```