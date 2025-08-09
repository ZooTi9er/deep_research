# Deep Research 项目 Docker 部署重启指南

## 项目概述

Deep Research 是一个基于 Next.js 15 的 AI 深度研究平台，支持多种 AI 模型和网络搜索能力，能够生成全面的研究报告。

## 今日修改内容

### 1. GitHub 链接删除任务

#### Header 组件修改 (`src/components/Internal/Header.tsx`)
- ✅ 删除了标题"Deep Research"外的 GitHub 链接包装
- ✅ 删除了 GitHub 图标按钮及其链接
- ✅ 清理了不再使用的 `Github` 图标 import

#### 主页组件修改 (`src/app/page.tsx`)
- ✅ 删除了 footer 中版权信息的 GitHub 链接，现在显示为纯文本

#### 保持的功能
- ✅ 所有功能按钮完整保留（设置、历史、知识库）
- ✅ 响应式设计和样式保持不变
- ✅ 标题和版本号显示正常

### 2. 添加公司名称

#### 主页 footer 修改 (`src/app/page.tsx`)
- ✅ 在页面底部添加"探博科技"文字
- ✅ 使用 `mt-1` 类添加适当的上边距
- ✅ 保持现有的 `text-sm text-gray-600` 样式和居中对齐
- ✅ 确保在打印模式下隐藏

## 最终效果

- 🎯 标题"Deep Research"不再是可点击的 GitHub 链接
- 🎯 右上角不再显示 GitHub 图标按钮
- 🎯 页面底部显示版权信息和"探博科技"文字
- 🎯 界面更加简洁，专注于核心研究功能

## Docker 部署重启步骤

### 1. 查看当前运行状态
```bash
docker-compose ps
```

### 2. 停止当前运行的容器
```bash
docker-compose down
```

### 3. 重新启动容器
```bash
docker-compose up -d
```

### 4. 确认容器运行状态
```bash
docker-compose ps
```

## 访问信息

- **本地访问地址**: http://localhost:3333
- **容器名称**: deep-research
- **镜像**: xiangfa/deep-research
- **端口映射**: 3333:3000

## Docker Compose 配置

当前使用的 `docker-compose.yml` 配置：

```yaml
version: '3.9'

services:
  deep-research:
    image: xiangfa/deep-research
    container_name: deep-research
    environment:
      - ACCESS_PASSWORD=${ACCESS_PASSWORD}
      - GOOGLE_GENERATIVE_AI_API_KEY=${GOOGLE_GENERATIVE_AI_API_KEY}
    ports:
      - "3333:3000"
    restart: unless-stopped
```

## 环境变量

确保 `.env` 文件包含必要的环境变量：
- `ACCESS_PASSWORD`: 服务器访问密码
- `GOOGLE_GENERATIVE_AI_API_KEY`: Google AI API 密钥

## 验证修改效果

重启后，请验证以下内容：

1. **页面标题**: 确认"Deep Research"标题不再是可点击的链接
2. **GitHub 图标**: 确认右上角没有 GitHub 图标按钮
3. **底部信息**: 确认页面底部显示"Created with ❤️ by U14App team"和"探博科技"
4. **功能按钮**: 确认设置、历史、知识库按钮正常工作
5. **响应式设计**: 确认在不同屏幕尺寸下显示正常

## 故障排除

如果遇到问题，可以尝试：

1. **查看容器日志**:
   ```bash
   docker-compose logs -f
   ```

2. **重新构建镜像**:
   ```bash
   docker-compose down
   docker-compose build --no-cache
   docker-compose up -d
   ```

3. **检查环境变量**:
   ```bash
   docker-compose config
   ```

## 总结

✅ Docker 容器已成功重启
✅ 所有修改已应用到运行环境
✅ 项目现在在 http://localhost:3333 上运行
✅ 界面更加简洁，显示"探博科技"公司名称

---
*文档生成时间: 2025-08-08*
*操作人员: Claude AI Assistant*