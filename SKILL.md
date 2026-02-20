---
name: nodeseek-signin
description: 使用浏览器自动签到NodeSeek论坛，支持鸡腿X5或试试手气两种方式
version: 1.0.0
author: openclaw
permissions:
  - browser
  - network
config:
  username:
    type: string
    required: false
    description: NodeSeek用户名
  password:
    type: string
    required: false
    description: NodeSeek密码
  sign_type:
    type: string
    required: false
    default: "chicken"
    description: 签到类型：chicken(鸡腿X5) 或 random(试试手气)
---

# NodeSeek 自动签到

使用浏览器自动完成NodeSeek论坛的登录和签到。

## 输入参数

- `username`: NodeSeek用户名
- `password`: NodeSeek密码
- `sign_type`: 签到类型，默认"chicken"（鸡腿X5），可选"random"（试试手气）

## 执行流程

### 方式一：已有Cookie

如果已有登录态Cookie，直接访问签到页面：

1. 导航到 `https://www.nodeseek.com/board`
2. 等待页面加载完成
3. 查找签到按钮并点击

### 方式二：账号密码登录

如果提供用户名和密码，执行登录流程：

1. 导航到 `https://www.nodeseek.com/signIn.html`
2. 等待页面加载完成
3. 输入用户名到登录表单
4. 输入密码到登录表单
5. 等待Turnstile验证码解决（如有人机验证）
6. 点击登录按钮
7. 等待登录成功并跳转到首页
8. 导航到 `https://www.nodeseek.com/board`

### 执行签到

1. 在签到页面查找签到选项：
   - **鸡腿X5**: 查找包含"鸡腿X5"的选项并选中
   - **试试手气**: 查找包含"试试手气"的选项并选中
2. 查找并点击"签到"或"确认"按钮
3. 等待签到结果
4. 提取并返回签到结果消息

## 签到选项识别

- 鸡腿X5选项：通常包含文字"鸡腿X5"或"鸡腿 x5"
- 试试手气选项：包含文字"试试手气"或"随机"
- 签到按钮：包含"签到"文字的按钮

## 注意事项

1. 首次登录可能需要解决Turnstile验证码，需要人工辅助完成
2. 签到页面URL: `https://www.nodeseek.com/board`
3. 登录页面URL: `https://www.nodeseek.com/signIn.html`
4. 执行签到前确保已登录成功
