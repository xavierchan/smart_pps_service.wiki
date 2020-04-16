#【教师手册】报警装置

-----

## 一、教学目标

 1. 认识彩虹灯、OLED 显示屏模块和碰撞开关模块。
 2. 通过编程控制彩虹灯、OLED 显示屏模块和碰撞开关模块。
 3. 学习制作一个报警装置。

## 二、教学难点

 1. 读取碰撞开关模块的状态，并将其设为判断条件。
 2. 根据碰撞开关模块的状态，切换彩虹灯的颜色。
 
## 三、教学准备

 -  __教具__ 

 1. micro:bit
 2. 悟空扩展板
 3. USB 数据线
 4. 碰撞开关模块
 5. OLED 显示屏模块
 6. 母对母跳线
 

 - __设备与教材__ 

1. 电脑
2. MakeCode 编辑器
3. 教学 PPT
4. 学生手册
5. 活动手册

 - __MakeCode 扩展包__ 

1. Longan

## 四、重点指令解析

||~指令||~类别||~作用||
||  ![初始化彩虹灯](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/1.%E5%88%9D%E5%A7%8B%E5%8C%96%E5%BD%A9%E8%99%B9%E7%81%AF.png)  ||  流光溢彩灯  ||  初始化悟空扩展板上的彩虹灯。  ||
||  ![设置彩虹灯颜色](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/2.%E8%AE%BE%E7%BD%AE%E5%BD%A9%E8%99%B9%E7%9A%84%E9%A2%9C%E8%89%B2.png)  ||  流光溢彩灯  ||  设置悟空扩展板上彩虹灯的颜色，下拉列表可以选择对应的颜色，共 10 种。||
||  ![读取数字脚](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/3.%E8%AF%BB%E5%8F%96%E6%95%B0%E5%AD%97%E8%84%9A.png)   ||  引脚   ||  读取对应引脚的数字值。  ||
||  ![如果否则](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/4.%E5%A6%82%E6%9E%9C%E5%90%A6%E5%88%99.png)||  逻辑   ||  如果满足条件执行第一个语句块，否则执行第二个语句块。   ||
||  ![显示文本](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/5.%E6%98%BE%E7%A4%BA%E6%96%87%E6%9C%AC.png)  ||  OLED  ||  OLED 显示屏模块显示指定的字符串。  ||


## 五、教学步骤（共 45 分钟）


### 1. 课程引入（5 分钟）

（1）教师提问

- 同学们，你们会把自己觉得很珍贵、很重要的东西收藏起来吗？
- 你们会怎么样收藏和保管它们呢？
- 如果你的宝贝被别人发现了，有什么方法可以让我们立刻知道呢？

引导学生思考，并自由表发看法。通过提问引导学生制作一个“报警装置”。
 !!#0000ff 老师：同学们都各有各的想法，今天，我们就利用电子模块和 MakeCode 编程，一起来设计一个“报警装置"吧。!! 

（2）认识报警装置

-  __定义：__ 报警装置是指表示发生故障、事故或危险情况的信息显示装置。
-  __特点：__ 报警信号有足够的强度，容易引起人的不随意注意，或在性状上具有明显的特异性。
-  __分类：__ 按使用的代码特点和接收信息的感觉通道的性质，可分为 /视觉报警器、听觉报警器、触觉报警器和嗅觉报警器/ 等。
-  __举例：__ 生活中常见的报警装置有火灾报警装置、烟雾报警装置、燃气报警装置、声光报警装置、液位报警装置……

### 2. 需求分析（5 分钟）

 （1）利用下面的信息，指引学生分析需求，分解报警装置需要具备哪些功能。

- 报警装置需要有信号灯呈现出不同的状态。
- 报警装置需要检测内部物品是否被移动。

（2） 学生分小组讨论，计划需要哪些功能，并分析实现对应功能需要哪些电子模块。

- 彩虹灯：利用不同颜色灯光，区分报警装置的工作状态。
- OLED 显示屏模块：利用文本方式显示报警装置的状态。
- 碰撞开关模块：利用碰撞开关模块的状态切换，识别内部物品是否被移动。

此处只是一个参考方案，用于引出本节课所用的电子模块，学生如果有其他方案，可让学生课后自己尝试。

### 3. 相关知识学习（10 分钟）

 （1）认识彩虹灯，学习控制彩虹灯的开启、关闭和颜色转换。

- 介绍并展示彩虹灯
悟空扩展板上拥有 4 颗彩虹灯，分为 LED0 、 LED1 、 LED2 、 LED3 ，已经连接至 micro:bit 主板的 P16 口，可以使用 Longan 扩展库里流光溢彩灯积木块驱动使用。
![彩虹灯](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/5.png)


- 电子模块拼接与实操演示
1）将 micro:bit 插入悟空扩展板的插销座。（注意 micro:bit 带 LOGO 一面，朝向蜂鸣器开关一侧）
![mb+悟空](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/1.%E5%AE%9E%E7%89%A9%E5%9B%BE/mb%2B%E6%82%9F%E7%A9%BA.png)
2）利用 MakeCode 编辑器中对应的指令积木进行控制，实现让彩虹灯亮起与熄灭。通过指令积木初始化彩虹灯，将引脚设置为 P16 ， LED 数量为 4  。根据实际需要选择所需颜色，黑色效果为熄灭。
![开启彩虹灯](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/6.%E5%BC%80%E5%90%AF%E5%BD%A9%E8%99%B9%E7%81%AF.png)
![熄灭彩虹灯](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/7.%E7%86%84%E7%81%AD%E5%BD%A9%E8%99%B9%E7%81%AF.png)


- 任务
a.让学生自主完成电子模块拼接，实现彩虹灯的亮起与熄灭。
b.让学生自主完成实现更换彩虹灯颜色。
![更换颜色](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/8.%E6%9B%B4%E6%8D%A2%E9%A2%9C%E8%89%B2.png)
c.让学生自主探索控制彩虹灯呈现闪烁效果。闪烁的频率可以通过改变暂停的时间间隔来调整。
![闪烁](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/9.%E9%97%AA%E7%83%81.png)


（2）认识碰撞开关模块，学习读取碰撞开关模块的状态。
- 介绍并展示碰撞开关模块
碰撞开关模块是一种基于碰撞元件的传感器模块，电路设计简单，灵敏度高。
![碰撞开关模块](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/1.%E5%AE%9E%E7%89%A9%E5%9B%BE/%E7%A2%B0%E6%92%9E%E5%BC%80%E5%85%B3%E6%A8%A1%E5%9D%97.png)


- 电子模块拼接与实操演示
1）将碰撞开关模块拼接到悟空拓展板的 P0 引脚，注意确保线的颜色和扩展板上的颜色一致。
![mb+悟空+碰撞](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/1.%E5%AE%9E%E7%89%A9%E5%9B%BE/mb%2B%E6%82%9F%E7%A9%BA%2B%E7%A2%B0%E6%92%9E.png)
2）利用 MakeCode 编辑器中对应的指令积木进行控制，实现读取碰撞开关模块的状态。通过指令积木初始化碰撞开关模块，将引脚设置为 P0 ，读取并显示 P0 引脚的数值。
![读取碰撞开关](https://course.longan.link/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/10.%E8%AF%BB%E5%8F%96%E7%A2%B0%E6%92%9E%E5%BC%80%E5%85%B3.png)


- 任务
a.让学生自主完成碰撞开关模块的拼接，读取碰撞开关模块的状态。
b.让学生自主探索利用碰撞开关模块的状态，实现在屏幕上切换表情的效果。
![切换表情](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/11.%E5%88%87%E6%8D%A2%E8%A1%A8%E6%83%85.png)


（3）认识 OLED 显示屏模块，学习初始化显示屏和显示字符串。

- 介绍并展示 OLED 显示屏模块
这是一款 OLED 显示屏，用于打印在屏幕想要显示的数据信息（不支持显示中文）。
![OLED显示屏](/tfl/pictures/202004/tapd_52711123_1585734491_89.png)

- 电子模块拼接与实操演示
1）将 OLED 显示屏模块拼接到悟空扩展板的 I2C 母接口。
![mb+悟空+OLED](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/1.%E5%AE%9E%E7%89%A9%E5%9B%BE/mb%2B%E6%82%9F%E7%A9%BA%2Boled.png)
2）利用 MakeCode 编辑器中对应的指令积木进行控制，实现在屏幕上显示文本的效果。通过指令积木初始化 OLED 显示屏模块，将显示宽度设为 128 像素，高度设为 64 像素。在屏幕中显示“ Hello! ”字符串。
![显示hello](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/12.%E6%98%BE%E7%A4%BAhello.png)


- 任务
a.让学生自主完成 OLED 显示屏模块的拼接、初始化和显示文本。
b.让学生自主完成在屏幕上多行显示英文、数字、符号等文本。
![显示字符串](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/13.%E6%98%BE%E7%A4%BA%E5%AD%97%E7%AC%A6%E4%B8%B2.png)



 !!#0000ff 老师：同学们，我们已经掌握了彩虹灯、碰撞开关模块和 OLED 显示屏模块的用法了，接下来让我们一起将刚刚所学的知识运用到设计报警装置的程序中去吧。!! 


### 4. 功能实现（20分钟）

（1） 电路连接与结构搭建

- 用 SUB 线连接 micro:bit 与电脑 ，再把它插到悟空扩展板的插销座，注意 micro:bit 带 LOGO 一面，朝向蜂鸣器开关一侧。
- 碰撞开关模块连接到 P0 引脚，注意确保线的颜色和扩展板上的颜色一致。（悟空主板上的蜂鸣器开关需要处于关闭状态，否则 P0 引脚可能会被占用。）
- 将 OLED 显示屏模块插入悟空扩展板的 I2C 母接口。
- 利用各种材料制作一个保险箱造型的模型，将电路安装其中。
![mb+悟空+碰撞+OLED](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/1.%E5%AE%9E%E7%89%A9%E5%9B%BE/mb%2B%E6%82%9F%E7%A9%BA%2B%E7%A2%B0%E6%92%9E%2Boled.png)

具体结构可自由搭建，无特殊要求。即使无结构和模型，也不影响编程。



（2） 程序设计
- 初始化彩虹灯、碰撞开关模块和 OLED 显示屏模块。
 ![程序1](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/%E7%A8%8B%E5%BA%8F1-%E5%88%9D%E5%A7%8B%E5%8C%96.png)



- 利用碰撞开关模块的状态，判断报警装置是否处于安全状态。
1）运用条件判断指令“如果...则...否则...”区分两个情况。
2）读取碰撞开关模块的状态值。
3）将条件设置为判断碰撞开关模块的状态是否为 0 。
![程序2](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/%E7%A8%8B%E5%BA%8F2.png)


- 当碰撞开关模块的金属片被按下时， P0 引脚数值为 0 ，装置处于安全状态。彩虹灯亮起绿光，OLED 显示屏模块显示文本 “Your treasure is safe”。
![程序3](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/%E7%A8%8B%E5%BA%8F3.png)


- 当碰撞开关模块的金属片被松开时， P0 引脚数值为 1 ，装置处于警报状态，彩虹灯亮起红光并持续闪烁， OLED 显示屏模块显示文本 “Dangerous!!!”。
![程序4](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/%E7%A8%8B%E5%BA%8F4.png)


 !!#0000ff 老师：同学们，思考一下，还有什么其他办法可以提高报警装置的警报功能呢？（可以引导学生思考除了有信号灯作为提示之外，还可以发出警报声。）!!

### 5.练习与总结（5分钟）

（1） 随堂练习及答案解释

- 单选题
1）下列关于彩虹灯的说法中错误的是（  ）
A. 开启彩虹灯，需要初始化 
B. 彩虹灯闪烁的频率可以通过改变暂停时间间隔来调节
C. 暂停时间间隔越长，彩虹灯闪烁的频率越快
D. 彩虹灯可以实现多种颜色灯光的转换
 !!#ff0000 答案：C !!
 !!#ff0000 解析：彩虹灯闪烁的频率和暂停时间间隔有关，暂停时间越短，闪烁频率越快，相反，暂停时间越长，闪烁频率越慢。!!
2）本节课使用的 OLED 显示屏模块的分辨率是（  ）
A. 5 x 5
B. 128 x 64
C. 90 x 90
D. 128 x 32
 !!#ff0000 答案：B!! 
 !!#ff0000 解析：OLED 显示屏模块的规格是宽度为 128 像素，高度为 64 像素。!!
3）以下哪一个指令积木用于初始化碰撞开关模块。
A. ![OLED 初始化](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/14.OLED%E5%88%9D%E5%A7%8B%E5%8C%96.png)
B. ![初始化彩虹灯](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/1.%E5%88%9D%E5%A7%8B%E5%8C%96%E5%BD%A9%E8%99%B9%E7%81%AF.png)
C. ![读取数字脚](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/3.%E8%AF%BB%E5%8F%96%E6%95%B0%E5%AD%97%E8%84%9A.png)
D. ![碰撞初始化](https://e-course.oss-cn-shenzhen.aliyuncs.com/microbit%20%E5%A5%97%E4%BB%B6/4.%20%E6%8A%A5%E8%AD%A6%E8%A3%85%E7%BD%AE/2.%E6%8C%87%E4%BB%A4%E7%A7%AF%E6%9C%A8/15.%E7%A2%B0%E6%92%9E%E5%88%9D%E5%A7%8B%E5%8C%96.png)
 !!#ff0000 答案：D!! 
 !!#ff0000 解析：使用指令积木控制碰撞开关模块前，需要先初始化碰撞开关模块所连接的引脚。!!


- 填空题
1）碰撞开关模块的金属片被按下时，状态为 /  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   / ，金属片松开时，状态为 /  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   / 。
 !!#ff0000 答案：0、1 。!! 
 !!#ff0000 解析：碰撞开关模块是一种基于碰撞元件的传感器模块，电路设计简单，灵敏度高。按下金属片电路断开，信号为 0 ，相反，电路导通，信号为 1 。!!
2）使用彩虹灯前需要先初始化，选择 /  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   / 引脚，设置 LED 颗数为 /  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   / 。
 !!#ff0000 答案：P16 、4 。!! 
 !!#ff0000 解析：通过指令积木初始化彩虹灯，将引脚设置为 P16 ，LED数量为 4 。根据实际需要选择所需颜色，黑色效果为熄灭。!!

（2）学生分组分享交流，老师答疑总结。

- 老师带领学生回顾本节知识点和难点，加以巩固。
- 学生之间相互分享学习心得，说出在项目实施过程中遇到的难题和自己的解决方式。
- 学生独立完成随堂练习，老师公布答案并讲解。




## 六、教学反思

课程结束后老师对本节课进行总结和反思。具体包含以下内容：

 

1. 学生对本节课知识点的掌握程度，是否出现多名学生遇到教学难度问题时无法理解和自主解决。
2. 学生在动手实操时遇到什么问题，项目的可操作性是否设置合理。
3. 在学生自主实操中，课堂纪律如何，是否出现难以把控的场面。对控课时采取的措施是否得到，有什么可以优化的地方。
4. 教学是否达到预期的教学效果。


