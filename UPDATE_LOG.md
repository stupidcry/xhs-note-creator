# 更新日志 - 添加输出目录最佳实践

**更新日期**: 2026-02-27  
**更新内容**: 添加独立输出目录的使用说明

---

## 📋 更新原因

用户反馈需要明确说明如何组织输出文件，避免直接在 workspace 根目录下生成文件造成污染。

---

## ✅ 更新内容

### 1. SKILL.md 更新

#### 新增：使用独立输出目录的建议

**更新前**（注意事项第 1 条）：
```markdown
1. **Markdown 文件应保存在工作目录**，渲染后的图片也保存在工作目录
```

**更新后**（拆分为 3 条）：
```markdown
1. **使用独立的输出目录**（推荐做法）
   - 建议为每次渲染任务创建独立的输出文件夹
   - 避免直接在 workspace 根目录下生成文件，防止污染工作区
   - 示例：`python scripts/render_xhs.py content.md -o ./output/2026-02-27-my-notes`

2. **Markdown 文件应保存在工作目录**，渲染后的图片也保存在同一目录
   - 用户数据（Markdown 内容、生成的图片）应放在工作目录
   - 不要在技能目录中混入用户数据

3. **技能目录仅存放脚本和模板，不存放用户数据**
   - ...
```

#### 新增：使用示例部分

添加了详细的目录组织示例：

```markdown
**使用方式**：
```bash
# 方式 1：使用独立输出目录（推荐）
mkdir -p ./output/2026-02-27-my-notes
python .../render_xhs.py content.md -t professional -m auto-split -o ./output/2026-02-27-my-notes

# 方式 2：直接在当前目录生成
python .../render_xhs.py content.md -t professional -m auto-split -o ./my-notes-output
```

**最佳实践**：
- 为每个项目/笔记创建独立的输出文件夹
- 使用有意义的文件夹名称（如日期 + 主题）
- 定期清理旧的输出文件
- 不要在 workspace 根目录直接生成文件
```

### 2. 新增文件：USAGE_EXAMPLES.md

创建了详细的使用示例文档，包含：

- ✅ 推荐的目录结构对比（推荐 vs 不推荐）
- ✅ 三种目录组织方案：
  - 方案 A：按项目组织
  - 方案 B：按日期组织（推荐）
  - 方案 C：使用临时目录
- ✅ 完整使用流程示例
- ✅ 目录命名建议
- ✅ 清理建议
- ✅ 好的做法 vs 避免的做法

---

## 📁 目录组织示例

### ❌ 不推荐：直接在根目录生成

```
~/.openclaw/workspace/
├── content.md
├── cover.png           # ❌ 污染根目录
├── card_1.png          # ❌ 难以管理
└── skills/
```

### ✅ 推荐：使用独立目录

```
~/.openclaw/workspace/
├── output/
│   ├── 2026-02-27-ai-notes/
│   │   ├── content.md
│   │   ├── cover.png
│   │   └── card_1.png
│   └── 2026-02-28-tech-notes/
└── skills/
```

---

## 🎯 使用命令示例

### 基础用法

```bash
# 1. 创建输出目录
mkdir -p ~/.openclaw/workspace/output/2026-02-27-my-notes

# 2. 准备工作内容
cat > ~/.openclaw/workspace/output/2026-02-27-my-notes/content.md << 'EOF'
---
emoji: "🤖"
title: "我的笔记"
subtitle: "2026-02-27"
---

# 内容...
EOF

# 3. 渲染（指定输出目录）
python ~/.openclaw/workspace/skills/xhs-note-creator/scripts/render_xhs.py \
  ~/.openclaw/workspace/output/2026-02-27-my-notes/content.md \
  -t professional \
  -m auto-split \
  -o ~/.openclaw/workspace/output/2026-02-27-my-notes
```

### 高级用法

```bash
# 批量生成多个笔记
for topic in "ai-notes" "tech-share" "life-hacks"; do
  mkdir -p ~/.openclaw/workspace/output/$topic
  # ... 准备工作内容 ...
  python .../render_xhs.py content.md -o ~/.openclaw/workspace/output/$topic
done
```

---

## 📊 更新影响

### 修改的文件

1. **SKILL.md**
   - 更新注意事项章节
   - 添加使用独立输出目录的建议
   - 添加最佳实践说明

2. **新增文件**
   - `USAGE_EXAMPLES.md` - 详细使用示例

### 保留的内容

- ✅ 原始所有功能说明
- ✅ 原始渲染参数
- ✅ 原始主题和模式
- ✅ OpenClaw 适配说明
- ✅ 原有的 5 条注意事项（重新编号）

---

## 🎯 后续建议

### 用户应该做的

1. 立即开始使用独立输出目录
2. 为现有项目整理目录结构
3. 定期清理旧的输出文件

### 技能维护

1. 考虑添加自动创建输出目录的功能
2. 考虑添加输出目录清理工具
3. 考虑添加项目模板功能

---

## 总结

通过这次更新，`xhs-note-creator` skill 现在明确说明了：

- ✅ **为什么**要使用独立输出目录
- ✅ **如何**使用独立输出目录
- ✅ **最佳实践**是什么

这有助于保持工作区的整洁，避免文件污染，提高工作效率！
