# 自动化学习系统

一个基于 Python 的自动化学习系统，支持自动登录、验证码识别（文字验证码和滑块验证码）、课程列表获取和学习时长记录等功能。

## 功能特性

- ✅ 自动登录系统
- ✅ 文字验证码自动识别（ddddocr）
- ✅ 滑块验证码自动识别（captcha-recognizer）
- ✅ 拟人化滑动轨迹生成
- ✅ 课程列表自动获取
- ✅ 学习时长自动记录
- ✅ HTTP代理支持（用于调试）
- ✅ Cookie会话自动管理

## 环境要求

- Python 3.7+
- Windows / Linux / macOS

## 安装依赖

```bash
pip install -r requirements.txt
```

或者单独安装：

```bash
pip install requests Pillow ddddocr captcha-recognizer numpy opencv-python urllib3
```

## 配置说明

### 1. 修改目标网址

在 `main.py` 文件中修改基础URL配置：也就是学生登陆学习的网址

```python
# 基础URL
BASE_URL = "https://xxxxxxxxx.xxxxxx.com"
```

将 URL 修改为你需要访问的目标网站地址。

### 2. 修改账号密码

在 `main.py` 文件中修改以下配置：

```python
# 用户配置 - 请修改为你的实际账号密码
USERNAME = "xxxxxxxxxxx"  # 学号
PASSWORD = "xxxxxxxxxxx"  # 密码
```

### 3. （可选）配置HTTP代理

如果需要抓包调试，可以启用代理：

```python
USE_PROXY = True  # 设置为 True 启用代理
PROXY_CONFIG = {
    "http": "http://127.0.0.1:8888",
    "https": "http://127.0.0.1:8888",
}
```

### 4. （可选）配置eduSign

如果系统需要 eduSign 参数，可以从浏览器F12抓包获取后配置：

```python
EDU_SIGN_CONFIG = "xxxxxxxxxxxxxxxxxxxxx"
```

程序会自动从页面中提取 eduSign，如果提取失败再使用此配置。

## 使用方法

### 运行程序

```bash
python main.py
```

### 执行流程

1. **登录阶段**
   - 访问首页获取初始Cookie
   - 获取并识别文字验证码
   - 发送登录请求
   - 处理可能的滑块验证码
   - 从学生主页提取动态参数（eduToken、eduCId、userId等）

2. **课程获取**
   - 获取课程列表
   - 解析课程信息（courseVersionID、teachplanCourseVersionId、sign等）

3. **学习模拟**
   - 构建学习配置
   - 发送学习时长记录请求
   - 循环执行（每轮间隔30秒）

## 核心功能说明

### 验证码识别

#### 文字验证码
- 使用 ddddocr 库自动识别
- 识别失败时可手动查看 `verify_code.png` 图片

#### 滑块验证码
- 使用 captcha-recognizer 库自动识别缺口位置
- 生成拟人化滑动轨迹（总时长约2秒）
- 轨迹特点：
  - 前70%匀速移动
  - 中间20%减速
  - 最后10%微调
  - Y轴随机抖动（±1像素）
  - 时间分布线性化

### 动态参数获取

程序会自动从 `/student/` 页面提取以下参数：
- `eduToken` - 用户令牌
- `eduCId` - 课程ID
- `userId` / `userAccountId` - 用户账户ID
- `userName` - 用户名
- `stationId` - 站点ID
- `eduSign` - 签名（可能需要手动配置）

### 学习时长记录

- 自动构建学习配置
- 生成临时token（基于MD5哈希）
- 发送时长记录到服务器
- 支持多门课程循环学习

## 项目结构

```
autoxueqi/
├── main.py                      # 主程序文件
├── requirements.txt             # Python依赖列表
├── .gitignore                   # Git忽略文件配置
├── verify_code.png              # 文字验证码图片（运行时生成）
├── slider_captcha_bg.png        # 滑块验证码背景图（运行时生成）
├── slider_captcha_scaled.png    # 缩放后的滑块图（运行时生成）
└── student_page_debug.html      # 学生主页HTML（调试用，运行时生成）
```

## 常见问题

### 1. 登录失败

- 检查账号密码是否正确
- 查看验证码识别是否准确
- 检查是否需要滑块验证
- 查看响应内容中的错误信息

### 2. 滑块验证失败

- 确保安装了 `captcha-recognizer` 库
- 检查网络连接是否正常
- 查看 `slider_captcha_bg.png` 确认图片是否正常
- 调整轨迹生成参数（步数、时间间隔等）

### 3. 403错误

- 可能是触发了反爬虫机制
- 检查是否需要滑块验证（403.5）
- 尝试启用代理查看完整请求
- 检查 eduSign 是否正确

### 4. 动态参数获取失败

- 查看 `student_page_debug.html` 文件
- 检查页面结构是否变化
- 确认正则表达式是否匹配
- 手动从浏览器F12获取参数

## 调试技巧

### 1. 启用代理抓包

```python
USE_PROXY = True
PROXY_CONFIG = {
    "http": "http://127.0.0.1:8888",
    "https": "http://127.0.0.1:8888",
}
```

### 2. 查看生成的调试文件

- `verify_code.png` - 文字验证码图片
- `slider_captcha_bg.png` - 滑块验证码背景图
- `student_page_debug.html` - 学生主页HTML源码

### 3. 打印详细信息

程序已内置详细的日志输出，包括：
- 请求状态码
- 响应内容
- Cookie信息
- 动态参数值
- 轨迹数据

## 注意事项

⚠️ **重要提示：**

1. 本工具仅用于学习和研究目的
2. 请遵守目标网站的使用条款
3. 不要频繁请求，避免对服务器造成压力
4. 建议设置合理的请求间隔
5. 账号安全责任自负

## 技术栈

- **requests** - HTTP请求库
- **Pillow** - 图像处理
- **ddddocr** - OCR文字识别
- **captcha-recognizer** - 滑块验证码识别
- **numpy** - 数值计算
- **opencv-python** - 计算机视觉
- **urllib3** - HTTP客户端

## 许可证

本项目仅供学习交流使用。

## 更新日志

### v1.0.0
- 实现自动登录功能
- 支持文字验证码识别
- 支持滑块验证码识别
- 实现拟人化滑动轨迹
- 自动获取动态参数
- 课程列表获取
- 学习时长记录
- HTTP代理支持

## 贡献

欢迎提交 Issue 和 Pull Request！

## 联系方式

如有问题或建议，请通过 Issue 反馈。
