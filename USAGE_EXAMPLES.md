# 使用示例 - 目录组织最佳实践

## 📁 推荐的目录结构

### ❌ 不推荐：直接在 workspace 根目录生成

```
~/.openclaw/workspace/
├── content.md          # Markdown 文件
├── cover.png           # ❌ 直接生成，污染根目录
├── card_1.png          # ❌ 文件太多时难以管理
└── skills/
```

### ✅ 推荐：使用独立的输出目录

#### 方案 A：按项目组织

```
~/.openclaw/workspace/
├── projects/
│   └── my-redbook-notes/
│       ├── content.md
│       └── output/
│           ├── cover.png
│           ├── card_1.png
│           └── card_2.png
└── skills/xhs-note-creator/
```

**命令**：
```bash
cd ~/.openclaw/workspace/projects/my-redbook-notes
python ../../skills/xhs-note-creator/scripts/render_xhs.py content.md -o ./output
```

#### 方案 B：按日期组织（推荐）

```
~/.openclaw/workspace/
├── output/
│   ├── 2026-02-27-ai-notes/
│   │   ├── content.md
│   │   ├── cover.png
│   │   └── card_1.png
│   └── 2026-02-28-tech-notes/
└── skills/xhs-note-creator/
```

**命令**：
```bash
# 创建输出目录
mkdir -p ~/.openclaw/workspace/output/2026-02-27-ai-notes

# 准备工作内容
cat > ~/.openclaw/workspace/output/2026-02-27-ai-notes/content.md << 'EOF'
---
emoji: "🤖"
title: "AI 笔记"
subtitle: "2026-02-27"
---

# AI 相关内容
...
EOF

# 渲染
python ~/.openclaw/workspace/skills/xhs-note-creator/scripts/render_xhs.py \
  ~/.openclaw/workspace/output/2026-02-27-ai-notes/content.md \
  -t professional \
  -m auto-split \
  -o ~/.openclaw/workspace/output/2026-02-27-ai-notes
```

#### 方案 C：使用临时目录

```bash
# 创建临时工作区
WORK_DIR=$(mktemp -d -d /tmp/redbook-XXXX)

# 准备工作内容
cat > $WORK_DIR/content.md << 'EOF'
---
emoji: "🚀"
title: "临时笔记"
---

内容...
EOF

# 渲染
python ~/.openclaw/workspace/skills/xhs-note-creator/scripts/render_xhs.py \
  $WORK_DIR/content.md \
  -o $WORK_DIR

# 查看结果
ls -la $WORK_DIR/*.png

# 清理（可选）
# rm -rf $WORK_DIR
```

---

## 📝 完整使用流程示例

### 示例 1：创建技术分享笔记

```bash
# 1. 创建项目目录
mkdir -p ~/.openclaw/workspace/output/tech-share-2026-02
cd ~/.openclaw/workspace/output/tech-share-2026-02

# 2. 创建 Markdown 内容
cat > content.md << 'EOF'
---
emoji: "💡"
title: "5 个效率神器"
subtitle: "让工作效率翻倍"
---

# 📝 神器一：Notion

> 全能型笔记工具...

# ⚡ 神器二：Raycast

快速启动工具...
EOF

# 3. 渲染图片
python ~/.openclaw/workspace/skills/xhs-note-creator/scripts/render_xhs.py \
  content.md \
  -t professional \
  -m auto-split \
  -o ./output

# 4. 查看生成的文件
ls -la output/
# 输出：
# cover.png
# card_1.png
# card_2.png

# 5. （可选）发布到小红书
# export XHS_COOKIE=your_cookie
python ~/.openclaw/workspace/skills/xhs-note-creator/scripts/publish_xhs.py \
  --title "5 个效率神器" \
  --desc "工作效率翻倍的秘密武器" \
  --images output/cover.png output/card_1.png output/card_2.png
```

### 示例 2：批量生成多个笔记

```bash
# 为每个主题创建独立目录
for topic in "ai-notes" "tech-share" "life-hacks"; do
  mkdir -p ~/.openclaw/workspace/output/$topic
  cp template.md ~/.openclaw/workspace/output/$topic/content.md
  
  python ~/.openclaw/workspace/skills/xhs-note-creator/scripts/render_xhs.py \
    ~/.openclaw/workspace/output/$topic/content.md \
    -o ~/.openclaw/workspace/output/$topic
done
```

---

## 🎯 目录命名建议

### 推荐格式

```
output/
├── YYYY-MM-DD-主题/          # 按日期 + 主题
├── project-名称/             # 按项目名称
└── category-子类别/          # 按分类
```

### 示例

```
output/
├── 2026-02-27-ai-notes/
├── 2026-02-28-tech-share/
├── 2026-03-01-life-hacks/
├── project-redbook-series/
└── category-work/
```

---

## 🧹 清理建议

### 定期清理旧文件

```bash
# 删除 30 天前的输出
find ~/.openclaw/workspace/output -type d -mtime +30 -exec rm -rf {} +

# 或者手动清理
rm -rf ~/.openclaw/workspace/output/2026-01-*
```

### 保持工作区整洁

```bash
# 查看工作区根目录的文件
ls -la ~/.openclaw/workspace/

# 应该只看到：
# - 项目文件夹/
# - output/ (输出目录)
# - skills/ (技能目录)
# 不应该看到散落的 .png 文件
```

---

## 📋 总结

### ✅ 好的做法

- [x] 为每个项目/笔记创建独立目录
- [x] 使用有意义的目录名（日期 + 主题）
- [x] 所有输出文件放在输出目录内
- [x] 定期清理旧文件

### ❌ 避免的做法

- [ ] 直接在 workspace 根目录生成文件
- [ ] 使用无意义的临时文件名
- [ ] 让输出文件散落在各处
- [ ] 长期不清理旧文件

通过遵循这些最佳实践，可以保持工作区的整洁和可管理性！
