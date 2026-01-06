# 🚀 个人作品集网站 - 新手友好自动化部署指南

> 💡 **新手提示**: 跟着步骤一步步做，每做完一步就检查结果。遇到问题不要慌，我们的文档会告诉你怎么解决！

## 😊 为什么要自动化部署？

**传统方式**: 每次更新网站都要手动上传文件 → 创建容器 → 配置环境 → 测试... （要花 15 分钟）

**自动化方式**: 写完代码一键推送，系统自动更新网站！（只要 1 分钟）

| 对比项目 | 手动部署 | 自动化部署 |
|----------|----------|------------|
| **时间** | 15分钟/次 | 1分钟/次 |
| **出错率** | 容易出错 | 很少出错 |
| **维护** | 每次都要手动 | 设置一次，永久自动 |
| **功能** | 只能部署 | 还能回滚、监控、日志 |

## 📋 在开始之前，你需要准备什么？

### ✅ 必需工具检查表

- [ ] **GitHub 账户** - 免费的代码托管平台
- [ ] **本地电脑** - Windows/Mac/Linux 都可以
- [ ] **服务器 (VPS)** - 已安装 1Panel 的 Linux 服务器
- [ ] **网站代码** - 你的个人作品集网站文件

### 🔍 检查你的服务器

你的服务器需要安装：
- ✅ Docker (容器工具)
- ✅ 1Panel (管理面板)
- ✅ Git (版本控制工具)

> 🚨 **如果不确定**: 问你的服务器提供商，或者查看 1Panel 首页的版本信息

## 🎯 超简单 5 步部署流程

### 步骤 1：创建 GitHub 仓库（5 分钟）

GitHub 就像一个免费的"云硬盘"，专门存放代码。

#### 1.1 打开 GitHub 网站
1. 打开浏览器，访问：`https://github.com`
2. 点击右上角 **"Sign in"** 登录你的账户
3. 如果没有账户，点击 **"Sign up"** 免费注册

#### 1.2 创建新仓库
1. 点击右上角 **"+"** 图标
2. 选择 **"New repository"**
3. 填写信息：
   ```
   Repository name: portfolio-website
   Description: 我的个人作品集网站
   Public (公开)
   ```
4. **重要**：下面所有选项都不要勾选！
5. 点击绿色的 **"Create repository"** 按钮

#### 1.3 上传你的网站代码
1. 在新页面，点击 **"Add file"** → **"Upload files"**
2. 打开你的电脑文件管理器
3. 找到网站文件夹：`C:\Users\Administrator\Desktop\Cline\portfolio-website`
4. **选中所有文件**，拖拽到 GitHub 页面
5. 提交信息写：`上传我的个人网站`
6. 点击 **"Commit changes"**

> ✅ **检查**: 页面应该显示所有文件都上传成功了

---

### 步骤 2：配置服务器环境（10 分钟）

现在我们需要在你的服务器上设置自动更新。

#### 2.1 连接到服务器
1. 打开你的 1Panel 管理界面
2. 点击 **"终端"** 或 **"Terminal"** 按钮
3. 你会看到一个黑色的命令行窗口

#### 2.2 创建代码存放文件夹
在终端中输入这些命令（一行一行执行）：

```bash
# 创建专门的文件夹存放代码
sudo mkdir -p /opt/portfolio-source

# 进入这个文件夹
cd /opt/portfolio-source

# 下载你的代码从 GitHub
git clone https://github.com/zhangchuangpu/portfolio-website.git .

# 设置正确的权限
sudo chown -R 1000:1000 /opt/portfolio-source
```

> ✅ **检查**: 输入 `ls` 回车，应该看到你的网站文件

#### 2.3 修复 Git 权限问题
有些服务器的 Git 很严格，需要额外设置：

```bash
# 告诉 Git 这个文件夹是安全的
git config --global --add safe.directory /opt/portfolio-source
```

> 💡 **为什么需要这个?** 这是 Git 的安全保护，防止黑客攻击

---

### 步骤 3：创建自动更新脚本（5 分钟）

这个脚本就像一个"智能机器人"，会自动检查更新并重新部署网站。

#### 3.1 创建脚本文件
在终端中执行：

```bash
# 创建脚本存放文件夹
sudo mkdir -p /opt/scripts

# 创建智能更新脚本
sudo tee /opt/scripts/update-portfolio.sh > /dev/null <<'EOF'
#!/bin/bash
SOURCE_DIR="/opt/portfolio-source"
LOG_FILE="/var/log/portfolio-update.log"

echo "$(date): 🚀 开始检查网站更新..." >> $LOG_FILE

cd $SOURCE_DIR || {
    echo "$(date): ❌ 无法进入代码目录" >> $LOG_FILE
    exit 1
}

# 检查 Git 仓库是否正常
if ! git rev-parse --git-dir > /dev/null 2>&1; then
    echo "$(date): ❌ Git 仓库有问题" >> $LOG_FILE
    exit 1
fi

# 检查是否有新代码
echo "$(date): 🔍 检查 GitHub 是否有更新..." >> $LOG_FILE
git fetch origin master 2>> $LOG_FILE

if git diff --quiet HEAD origin/master 2>/dev/null; then
    echo "$(date): ✅ 没有发现新代码" >> $LOG_FILE
    exit 0
fi

echo "$(date): 🎉 发现新代码，开始自动更新..." >> $LOG_FILE

# 下载最新代码
git pull origin master >> $LOG_FILE 2>&1 || {
    echo "$(date): ❌ 下载代码失败" >> $LOG_FILE
    exit 1
}

# 停止旧网站
echo "$(date): 🛑 停止旧网站..." >> $LOG_FILE
docker stop portfolio-website >> $LOG_FILE 2>&1 || true
docker rm portfolio-website >> $LOG_FILE 2>&1 || true

# 重新构建网站
echo "$(date): 🔨 重新构建网站..." >> $LOG_FILE
docker build -t portfolio-website:latest . >> $LOG_FILE 2>&1

if [ $? -ne 0 ]; then
    echo "$(date): ❌ 构建失败" >> $LOG_FILE
    exit 1
fi

# 启动新网站
echo "$(date): ✅ 启动新网站..." >> $LOG_FILE
docker run -d \
  --name portfolio-website \
  -p 3001:3001 \
  -e NODE_ENV=production \
  -e PORT=3001 \
  --restart unless-stopped \
  portfolio-website:latest >> $LOG_FILE 2>&1

if [ $? -ne 0 ]; then
    echo "$(date): ❌ 启动失败" >> $LOG_FILE
    exit 1
fi

# 等待网站完全启动
sleep 15

# 检查网站是否正常运行
if docker ps | grep -q portfolio-website; then
    echo "$(date): 🎊 更新成功！网站运行正常" >> $LOG_FILE
else
    echo "$(date): ❌ 更新失败，网站没有启动" >> $LOG_FILE
    exit 1
fi

echo "$(date): ✨ 自动更新完成！" >> $LOG_FILE
EOF
```

#### 3.2 给脚本"执行权限"
```bash
# 让脚本可以运行
sudo chmod +x /opt/scripts/update-portfolio.sh
```

> ✅ **检查**: 输入 `ls -la /opt/scripts/update-portfolio.sh`，应该看到文件权限包含 `x`

---

### 步骤 4：设置自动检查更新（3 分钟）

让服务器每 10 分钟自动检查一次是否有新代码。

#### 4.1 在 1Panel 中创建定时任务
1. 在 1Panel 左侧菜单找到 **"计划任务"**
2. 点击 **"创建计划任务"**
3. 填写表单：

| 字段 | 填写内容 | 解释 |
|------|----------|------|
| **Type** | 选择 `Shell Script` | 脚本类型 |
| **Name** | `upwebsite` | 任务名字，随便起 |
| **Trigger cycle** | `10` + 选择 `min` | 每10分钟检查一次 |
| **Script** | `/opt/scripts/update-portfolio.sh` | 刚才创建的脚本 |
| **Trigger SMS alert** | ✅ 勾选 | 更新失败发短信提醒 |
| **Retain records** | `7` | 保存7天的运行记录 |

4. 点击 **"确定"** 保存

> ✅ **检查**: 在任务列表中应该能看到新创建的任务，状态是"Active"

---

### 步骤 5：测试自动化部署（5 分钟）

验证整个系统是否正常工作。

#### 5.1 做一个小的测试修改
1. 在你的本地电脑上，打开网站代码
2. 编辑 `client/src/components/Hero.tsx` 文件
3. 在文件顶部的注释中加一行：
   ```javascript
   * Auto-deployment test: Updated at 2026-01-06
   ```

#### 5.2 推送代码到 GitHub
在你的本地电脑命令行中：

```bash
# 进入网站文件夹
cd C:\Users\Administrator\Desktop\Cline\portfolio-website

# 添加修改的文件
git add .

# 提交修改
git commit -m "Test auto deployment"

# 推送到 GitHub
git push origin master
```

#### 5.3 等待并检查自动更新
1. 等待 10 分钟
2. 检查服务器日志：
   ```bash
   # 在服务器终端中查看
   tail -f /var/log/portfolio-update.log
   ```

3. 检查网站是否更新：
   - 访问你的网站
   - 查看页面源码，搜索 "Auto-deployment test"

> 🎉 **成功标志**: 日志显示"更新成功"，网站包含新注释

## 🔧 遇到问题怎么办？（超详细解决方案）

### 问题 A：Git 权限错误
**错误信息**: `fatal: detected dubious ownership in repository`

**解决方法**:
```bash
# 在服务器终端执行
git config --global --add safe.directory /opt/portfolio-source
```

### 问题 B：找不到脚本文件
**错误信息**: `command not found`

**解决方法**:
1. 检查脚本是否存在：
   ```bash
   ls -la /opt/scripts/update-portfolio.sh
   ```
2. 如果不存在，重新创建脚本
3. 确保有执行权限：`sudo chmod +x /opt/scripts/update-portfolio.sh`

### 问题 C：Git 分支错误
**错误信息**: `src refspec main does not match any`

**解决方法**:
- 使用 `master` 而不是 `main`：
  ```bash
  git push origin master
  ```

### 问题 D：定时任务不执行
**检查方法**:
1. 在 1Panel 的"计划任务"页面查看执行记录
2. 手动测试脚本：`/opt/scripts/update-portfolio.sh`
3. 检查脚本路径是否正确

### 问题 E：网站更新失败
**检查步骤**:
1. 查看详细日志：`cat /var/log/portfolio-update.log`
2. 检查 Docker 状态：`docker ps | grep portfolio`
3. 检查容器日志：`docker logs portfolio-website`

## 📱 日常使用超级简单！

### 更新网站（只需要 3 步）
1. **修改代码** - 在本地编辑文件
2. **提交推送** - `git add . && git commit -m "更新内容" && git push origin master`
3. **等待自动更新** - 10分钟后网站自动更新

### 监控网站状态
```bash
# 查看最近的更新日志
tail -10 /var/log/portfolio-update.log

# 检查网站是否运行
docker ps | grep portfolio

# 查看网站访问地址
echo "网站地址: http://你的服务器IP:3001"
```

## 🎊 恭喜你！

现在你拥有了一个**自动化的专业部署系统**！

- ✅ **高效**: 从15分钟→1分钟
- ✅ **可靠**: 自动检查，自动部署
- ✅ **智能**: 失败自动提醒
- ✅ **省心**: 设置一次，永久自动

## 📞 需要帮助？

1. **遇到问题**: 先查看日志 `tail -20 /var/log/portfolio-update.log`
2. **找不到解决方案**: 查看上面的"遇到问题怎么办？"部分
3. **还是不会**: 把错误信息发给我，我帮你解决！

---

**🎯 记住**: 技术就是这样，跟着步骤做，一次就会了！祝你的网站越办越好！

*新手友好指南 v1.0 - 2026年1月6日*
