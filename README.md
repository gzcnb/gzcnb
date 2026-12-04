![Azitide · 摄像头和雷达数据汇入共享内存，运动规划与动作执行形成控制闭环](./assets/architecture-light.svg)

你好，我是 **Azitide**。我用 C++ 和 Python 做机器人开发，平时折腾移动机器人、嵌入式视觉和机械臂。这里放项目代码，真机调试的过程和踩过的坑都写在[技术手记](https://azitide.github.io/)里。

## 最近在做的实验

**夹爪松开了，方块就算放好了吗？**

有一次用 SO-101 做叠放实验，橙色方块已经放在灰色方块上了。可夹爪一往回退，又把橙色方块带了下来。只看松爪那一帧，我也会以为成功了。

现在我用两路相机记录动作，让 Qwen 帮忙核对结果。接下来想试试，能不能让机械臂记住这次失败，下次自己调整退出路径。

[SO-101 实验代码](https://github.com/gzcnb/so101-self-learning) · [真机自学习策略](https://azitide.github.io/post/SO101-%E7%9C%9F%E6%9C%BA%E8%87%AA%E5%AD%A6%E4%B9%A0.html)

## 移动机器人与机器视觉

**[AMR-Viz-Planner](https://github.com/gzcnb/AMR-Viz-Planner) · 地图与路径规划**

为第 48 届世界技能大赛自主移动机器人赛项开发。用 Python 在地图上标注路径点，再用树莓派上的 C++ 程序计算最短路径，输出机器人行驶所需的全局坐标。

<details>
<summary>查看我为移动机器人设计的多线程感知与执行控制框架</summary>

我把传感器采集和运动控制放在不同的线程中。雷达、摄像头等设备的感知数据通过共享内存交给控制主循环，机器人根据规划路径和实时反馈修正动作。

[![多线程感知与执行控制框架](https://raw.githubusercontent.com/gzcnb/AMR-Viz-Planner/main/image/architecture-detail-light.png)](https://github.com/gzcnb/AMR-Viz-Planner/blob/main/image/architecture-detail-light.png)

</details>

**[ROS 2 × YOLOv8](https://github.com/gzcnb/ROS2_YOLOv8_RK3588_object_detect) · RK3588 端侧目标检测**

我把 YOLOv8 部署到 RK3588 的 NPU 上，封装成 ROS 2 功能包，支持单张图片检测和 USB 摄像头实时检测。[部署笔记](https://azitide.github.io/post/YOLOv8_RK3588_detect.html)

## 常用工具

`C++` `Python` `ROS 2` `OpenCV` `RKNN` `Linux` `Raspberry Pi` `Orange Pi`

> 希望我们的工作可以稍微推动一下这个世界进步！
