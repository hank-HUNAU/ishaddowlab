# 用户指令记忆

本文件记录了用户的指令、偏好和教导，用于在未来的交互中提供参考。

## 格式

### 用户指令条目
用户指令条目应遵循以下格式：

[用户指令摘要]
- Date: [YYYY-MM-DD]
- Context: [提及的场景或时间]
- Instructions:
  - [用户教导或指示的内容，逐行描述]

### 项目知识条目
Agent 在任务执行过程中发现的条目应遵循以下格式：

[项目知识摘要]
- Date: [YYYY-MM-DD]
- Context: Agent 在执行 [具体任务描述] 时发现
- Category: [运维部署|构建方法|测试方法|排错调试|工作流协作|环境配置]
- Instructions:
  - [具体的知识点，逐行描述]

## 条目

### PWA 安装弹窗文案更新
- Date: 2026-05-19
- Context: 用户要求修改保存到桌面的弹窗文案
- Instructions:
  - 标题：`Hankilab Lingua Centre`
  - 副标题 (Chrome/Edge)：`添加快捷方式`
  - 副标题 (iOS Safari)：`点击 底部 [分享] 图标 选择「添加到主屏幕」`
  - 按钮：`安装`（iOS 上 `知道了`）
  - 页脚链接：`添加快捷方式`（原为"安装应用"）
  - manifest.json：`name` → `Hankilab Lingua Centre`，`short_name` → `Hankilab`
  - 样式及其他逻辑维持现状

### 首页 UI 更新
- Date: 2026-05-19
- Context: 用户要求修改首页文案
- Instructions:
  - 页面标题：`Hankilab语言学习中心`
  - 副标题：`Hankilab lingua centre`
  - 页脚署名：`Hankilab语言学习中心`
  - 版本链接：已删除

### 课文页 UI 更新
- Date: 2026-05-19
- Context: 用户要求修改课文页文案
- Instructions:
  - 页脚署名：已删除
  - 更新提示：移除"刷新"按钮，仅保留文字提示

### 清单页 UI 更新
- Date: 2026-05-19
- Context: 用户要求修改清单页文案
- Instructions:
  - 页脚署名：已删除

### NCE1 音频和字幕从 Supabase 远程读取
- Date: 2026-05-19
- Context: Agent 在执行第一册音频替换时发现
- Category: 环境配置
- Instructions:
  - Supabase 项目 ID：`jikhdympaifsmubmwilp`
  - 存储桶名：`nce1-audio`（音频和 LRC 在同一桶）
  - 文件命名：`001.mp3` / `001.lrc` ~ `143.mp3` / `143.lrc`（共 72 课，奇数编号）
  - 公开 URL 格式：`https://jikhdympaifsmubmwilp.supabase.co/storage/v1/object/public/nce1-audio/<编号>.mp3`
  - LRC 分隔符为 ` | `（带前后空格），解析逻辑使用 `body.includes('|')` 可正确识别
  - 修改位置：`assets/lesson.js` 第 158-175 行，当 `book === 'NCE1'` 时从 Supabase 加载
  - NCE2-NCE4 仍使用本地文件
  - 本地 NCE1 文件夹保留 LRC 作为备选，MP3 不再需要本地副本

### 待实现：逐句揭晓 + 听写评分
- Date: 2026-05-19
- Context: 用户确认基于 6 步影子跟读训练法改进应用
- Instructions:
  - 听读模式底部新增"逐句揭晓"按钮，点击后按顺序显示已播放过的句子
  - 设置面板新增"盲听 → 听写"选项
  - 开启后每句播放完毕弹出输入框，用户输入后显示原句对比
  - 差异部分高亮显示（红色删除、绿色新增）
  - 课文结束后弹出总结卡片：总句数 / 听写正确数 / 正确率
  - 错误句子列表可点击跳转重听
  - 历史记录持久化到 localStorage
