# Skills 迁移指南

本文档记录所有破坏性变更的迁移步骤。

## 版本迁移概览

| 变更版本 | 影响的Skills | 变更类型 | 迁移难度 |
|---------|-------------|---------|---------|
| 目前无破坏性变更 | - | - | - |

---

## 迁移指南模板

当需要添加迁移指南时,请按照以下格式:

### 从 vX.Y.Z 迁移到 vA.B.C

**影响范围**: [skill名称]

**变更日期**: YYYY-MM-DD

**变更原因**:
简要说明为什么需要这个破坏性变更

**破坏性变更内容**:
1. 具体变更1
2. 具体变更2

**迁移步骤**:

#### 步骤1: 备份数据
```bash
# 备份命令示例
cp -r ~/.claude/skills/[skill-name] ~/.claude/skills/[skill-name].backup
```

#### 步骤2: 更新依赖
```bash
# 更新命令示例
cd ~/.claude/skills/[dependent-skill]
# 更新SKILL.md中的依赖版本
```

#### 步骤3: 数据迁移
```bash
# 如果有数据格式变更,提供迁移脚本
python migrate_vX_to_vA.py
```

#### 步骤4: 验证
```bash
# 测试命令
# 运行完整工作流验证
```

**回滚方案**:
如果迁移失败,可以回滚到上一个版本:
```bash
cd ~/.claude/skills/[skill-name]
git checkout vX.Y.Z
```

**常见问题**:
- Q: 问题描述?
  - A: 解决方案

---

## 配置文件格式变更

### x-account-config.md 格式变更历史

#### v1.0.0 (2026-01-15)
- 初始版本
- Schema版本: 1.0.0
- 格式: Markdown with YAML frontmatter

---

## 文件格式规范变更

### file-conventions.md 变更历史

#### v1.0.0 (2026-01-15)
- 初始版本
- 定义了选题文件、内容文件、格式化文件的规范

---

## 会话状态Schema变更

### session-state-schema.md 变更历史

#### v1.0.0 (2026-01-15)
- 初始版本
- 定义了会话状态JSON结构

---

## 联系方式

如果在迁移过程中遇到问题:
1. 查看对应skill的CHANGELOG.md
2. 查看GitHub Issues
3. 参考compatibility-matrix.md确认版本兼容性

---

**最后更新**: 2026-01-15
**维护者**: [你的名字/GitHub用户名]
