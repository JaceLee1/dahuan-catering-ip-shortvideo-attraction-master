# 大欢餐饮IP短视频招商专家

为餐饮IP、餐饮培训、餐饮加盟、技术教学、门店调改、一店五开、摆摊创业、社区小食堂等项目生成短视频招商选题、脚本、拍摄清单、承接话术与周复盘建议。

[使用范围、版权与免责声明](USAGE.md) · [合规边界](#合规边界) · [测试用例](docs/test-scenarios.md)

本仓库提供以下技能文件。

```text
skills/
  dahuan-catering-ip-shortvideo-attraction-master/
    SKILL.md
    agents/openai.yaml
    references/
```

## 适用工具

可直接安装到支持 Agent Skills 的工具中，例如 Codex、Copilot、Claude Code、Cursor、Gemini CLI 等。

对于 WorkBuddy、Coze 等平台，如果不支持原生 Agent Skills 导入，请参考：

- [WorkBuddy 使用说明](./docs/workbuddy.md)
- [Coze 使用说明](./docs/coze.md)

## 安装方式一：手动安装

下载或克隆本仓库后，将以下目录复制到你的 Skill 目录：

```text
skills/dahuan-catering-ip-shortvideo-attraction-master
```

常见安装位置：

```text
~/.agents/skills/
~/.codex/skills/
~/.copilot/skills/
~/.claude/skills/
```

复制后结构应类似：

```text
~/.agents/skills/
  dahuan-catering-ip-shortvideo-attraction-master/
    SKILL.md
    agents/openai.yaml
    references/
```

## 安装方式二：GitHub CLI

如果你的工具支持 `gh skill install`，可使用：

```bash
gh skill install <github-user-or-org>/<repo> dahuan-catering-ip-shortvideo-attraction-master --scope user
```

如果安装到指定 Agent Host，需要按对应工具文档追加参数。

## 调用方式

最稳定的调用方式：

```text
使用 $dahuan-catering-ip-shortvideo-attraction-master
你现在是大欢餐饮IP短视频招商专家，先帮我采集项目信息。
```

客户侧自然语言调用：

```text
使用大欢餐饮IP短视频招商专家，帮我给一个餐饮项目做短视频招商内容规划。
```

## 标准工作流

1. 先采集项目信息。
2. 根据项目阶段判断内容路由。
3. 首轮只输出：选题、脚本、拍摄清单、剪辑建议。
4. 等人工审核确认。
5. 审核后再输出：发布标题、封面标题、评论区引导、私信承接话术、电话承接问题清单、微信承接话术、复盘报告模板。
6. 做周复盘时，按内容链路分析，不强行把成交归因到单条视频。

## 合规边界

本 Skill 不允许输出以下承诺：

- 承诺收益
- 承诺回本
- 承诺学完达到某个营业额
- 承诺学完做到和IP一样
- 把个案结果包装成普遍结果

## 测试

发布前建议按 [测试用例](./docs/test-scenarios.md) 跑一轮。

## 版本说明

当前版本：`v0.1.0`

建议先在内部真实项目上测试，再开放给客户使用。
