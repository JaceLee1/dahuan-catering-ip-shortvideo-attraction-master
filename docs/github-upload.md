# GitHub 上传步骤

以下命令在发布包根目录执行：

```bash
cd /Users/qh/Workspace/09_Codex工作区/02_项目模板/本机Skills管理/01_正式启用Skills/dahuan-catering-ip-shortvideo-attraction-master-github-package
```

## 方式一：已有 GitHub 仓库

替换仓库地址后执行：

```bash
git init
git add .
git commit -m "Add dahuan catering IP shortvideo attraction skill"
git branch -M main
git remote add origin https://github.com/<github-user-or-org>/<repo>.git
git push -u origin main
```

## 方式二：使用 GitHub CLI 创建新仓库

先确认已经登录：

```bash
gh auth status
```

创建公开仓库：

```bash
git init
git add .
git commit -m "Add dahuan catering IP shortvideo attraction skill"
gh repo create dahuan-catering-ip-shortvideo-attraction-master --public --source=. --remote=origin --push
```

创建私有仓库：

```bash
git init
git add .
git commit -m "Add dahuan catering IP shortvideo attraction skill"
gh repo create dahuan-catering-ip-shortvideo-attraction-master --private --source=. --remote=origin --push
```

## 上传后给用户的安装命令

如果用户的工具支持 `gh skill install`：

```bash
gh skill install <github-user-or-org>/<repo> dahuan-catering-ip-shortvideo-attraction-master --scope user
```

如果用户手动安装：

```bash
git clone https://github.com/<github-user-or-org>/<repo>.git
```

然后复制：

```text
skills/dahuan-catering-ip-shortvideo-attraction-master
```

到目标工具的 Skills 目录。
