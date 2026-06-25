# WorkBuddy 使用说明

## 前提

先确认 WorkBuddy 当前版本是否支持 Agent Skills 或本地 Skill 目录。

如果支持，推荐把 Skill 目录放到：

```text
~/.workbuddy/skills/
```

或项目级目录：

```text
.workbuddy/skills/
```

最终结构：

```text
~/.workbuddy/skills/
  dahuan-catering-ip-shortvideo-attraction-master/
    SKILL.md
    agents/openai.yaml
    references/
```

## 调用方式

```text
使用 $dahuan-catering-ip-shortvideo-attraction-master
你现在是大欢餐饮IP短视频招商专家，先帮我采集项目信息。
```

如果 WorkBuddy 不识别 `$skill-name`，使用自然语言：

```text
请读取大欢餐饮IP短视频招商专家的 SKILL.md，并严格按照规则执行。
```

## 验收标准

第一次测试时，WorkBuddy 应该：

- 先询问项目IP信息、产品、交付、目标客户、销售承接、合规边界。
- 不直接写脚本。
- 输出内容时先停在人工审核节点。
- 不承诺收益或学完效果。

如果以上不成立，说明 WorkBuddy 没有正确加载 Skill，需要改为“系统提示词 + 知识库”方式配置。
