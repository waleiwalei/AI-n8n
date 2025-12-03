# 小红书自动化工作流配置指南

## 🚀 快速开始

### 1. 导入工作流
1. 打开你的n8n实例
2. 点击左上角菜单 → "Import from File"
3. 选择 `xiaohongshu-workflow.json` 文件
4. 工作流将自动导入

### 2. 必需配置项

#### 2.1 配置邮件发送（必须）
在"发送邮件通知"节点中配置SMTP：
- **Gmail配置**：
  - SMTP Host: smtp.gmail.com
  - Port: 587
  - User: 你的Gmail邮箱
  - Password: 应用专用密码（不是登录密码）
  - Security: STARTTLS

- **QQ邮箱配置**：
  - SMTP Host: smtp.qq.com
  - Port: 587
  - User: 你的QQ邮箱
  - Password: 授权码（在QQ邮箱设置中获取）

#### 2.2 配置图片生成API（选择其一）

**方案A：SiliconFlow（推荐，每天免费额度）**
1. 访问 https://siliconflow.cn/
2. 注册账号并获取API Key
3. 在"生成AI图片"节点中填入你的API Key

**方案B：使用本地Stable Diffusion**
1. 安装Stable Diffusion WebUI
2. 启用API模式
3. 修改节点URL为本地地址

**方案C：使用通义万相API**
1. 访问阿里云通义万相
2. 申请API Key（有免费额度）
3. 修改HTTP Request节点配置

### 3. 可选配置项

#### 3.1 Google Drive备份
- 在Google Cloud Console创建项目
- 启用Drive API
- 创建OAuth2凭据
- 在n8n中配置Google Drive凭据

#### 3.2 企业微信推送
- 创建企业微信机器人
- 获取Webhook URL
- 在对应节点中填入URL

#### 3.3 数据库记录
- 使用Airtable或Google Sheets
- 配置API连接
- 用于避免重复内容

## 📝 工作流节点说明

### 核心节点功能：

1. **每日定时触发**
   - 默认每天早上8点触发
   - 可修改cron表达式调整时间

2. **获取今日金句**
   - 从一言API获取书籍类金句
   - 可替换为其他金句API

3. **处理金句和生成提示词**
   - 智能分析金句内容
   - 生成匹配的场景描述
   - 自动生成小红书文案

4. **生成AI图片**
   - 使用快乐小狗固定形象
   - 卡通风格，温馨治愈系

5. **图片添加文字**
   - 在图片上叠加金句文字
   - 可调整字体大小和位置

6. **发送通知**
   - 邮件包含完整文案和图片
   - 直接复制粘贴即可发布

## 🎨 自定义修改建议

### 修改小狗形象提示词
在"处理金句和生成提示词"节点中，找到`imagePrompt`变量：
```javascript
// 可以修改为其他动物或风格
const imagePrompt = `Cartoon style, cute cat...` // 改成猫
```

### 修改文案模板
在同一节点中，找到`xiaohongshuContent`变量：
```javascript
const xiaohongshuContent = `你的自定义文案模板...`;
```

### 添加更多金句来源
可以添加多个HTTP Request节点，从不同API获取金句：
- 今日诗词API
- 名人名言API
- 自建金句数据库

## 🔧 常见问题解决

### Q1: 图片生成失败
- 检查API Key是否正确
- 确认API额度是否用完
- 尝试更换图片生成服务

### Q2: 邮件发送失败
- 检查SMTP配置
- Gmail需要使用应用专用密码
- QQ邮箱需要开启SMTP服务

### Q3: 定时触发不工作
- 确认n8n服务持续运行
- 检查时区设置是否正确
- 查看执行日志排查错误

### Q4: 金句重复
- 可以添加数据库记录节点
- 保存历史记录避免重复
- 或增加金句来源多样性

## 💡 进阶优化

### 1. 添加天气信息
```javascript
// 在处理金句节点中添加
const weather = await getWeatherAPI();
const content = `今日天气：${weather}\n${quote}`;
```

### 2. 节日特别版
```javascript
// 检查是否为节日
const holidays = ['春节', '情人节', '中秋节'];
if (isHoliday(today)) {
  // 使用节日特别提示词
}
```

### 3. 多平台同步
- 添加更多输出节点
- 同时发送到多个平台
- 如微博、朋友圈等

## 📊 效果追踪

建议记录以下数据：
- 每日金句内容
- 生成的图片URL
- 发布时间
- 互动数据（手动记录）

用于分析哪类内容更受欢迎，持续优化。

## 🎯 使用建议

1. **先测试再自动化**
   - 手动运行几次确保流程正确
   - 调整好图片风格和文案
   - 再开启定时自动化

2. **保持内容质量**
   - 定期更新提示词
   - 避免内容同质化
   - 保持快乐小狗形象一致性

3. **互动运营**
   - 虽然是自动生成，但要手动回复评论
   - 根据用户反馈调整内容方向
   - 保持账号活跃度

## 📞 需要帮助？

- n8n官方文档：https://docs.n8n.io/
- 一言API文档：https://developer.hitokoto.cn/
- SiliconFlow文档：https://docs.siliconflow.cn/

祝你的小红书账号越来越火！🔥