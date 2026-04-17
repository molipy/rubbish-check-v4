# rubbish-check-v4
基于深度学习的【垃圾识别】系统实现~2026原创+计算机毕设


## 项目介绍
本项目为一个基于深度学习的垃圾识别系统，旨在实现生活垃圾的智能分类识别与信息化管理。系统以前后端分离方式开发，前端采用 Vue3 与 Element Plus 构建交互界面，提供图片上传、识别结果展示、分类说明查询及历史记录查看等功能；后端采用 Flask 搭建轻量级服务接口，负责接收图片、调用模型推理并返回识别结果。算法部分基于 TensorFlow 框架实现，并采用 ResNet50 作为核心卷积神经网络模型，对常见垃圾类别进行训练与预测。用户可通过网页端上传垃圾图片，系统在较短时间内完成分类判断，并输出对应类别及处理建议。该系统将人工智能技术应用于垃圾分类场景，具有较强的实用性与演示价值，可为校园、社区等场景提供智能化辅助分类方案。
![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/76fdbea0b051431f8b761f4cccdefdd2.png)

![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/5613e749b7f74317839ec6973f9d81de.png)

![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/f8d455cbc0b54a2cbbfb7ce3e16cd303.png)

## 演示视频 and 完整代码 and 安装
地址：https://www.yuque.com/ziwu/qkqzd2/mdnn1pv4z3tsxzig
