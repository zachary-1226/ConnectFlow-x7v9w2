# ConnectFlow

这是一个基于 Django 框架开发的本地社交网络项目，旨在提供一个简洁、高效的社交互动平台。

## 项目简介
ConnectFlow 支持用户注册、登录，并可以加入不同的兴趣小组，发布动态和交流想法。

## 如何运行
1. 安装依赖：
   ```bash
   pip install -r requirements.txt
   ```
2. 初始化数据库：
   ```bash
   python launcher.py migrate
   ```
3. 启动服务：
   ```bash
   python launcher.py runserver
   ```
   启动后请访问：`http://127.0.0.1:8000`
