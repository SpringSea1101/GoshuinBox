# Git相关

当然可以。你现在最需要的不是一次学完整个 Git，而是先把“以后做御朱印收集 app 时不会丢代码、能同步到 GitHub”的基础流程搭起来。

可以把 Git 理解成：

- `git`：你电脑本地的代码存档系统
- `GitHub`：把这些存档同步到网上，方便备份、展示、以后协作
- `commit`：一次明确的存档
- `push`：把本地存档上传到 GitHub
- `pull`：把 GitHub 上的最新内容拉回电脑

**推荐设置路线**

1. 先确认电脑有没有 Git

```
git --version
```

如果显示类似 `git version ...`，说明已经装好了。

1. 设置你的 Git 身份

GitHub 用户名是 `SpringSea1101`，所以可以先这样设置：

```
git config --global user.name "SpringSea1101"
git config --global user.email "你的邮箱"
```

邮箱建议用 GitHub 账号绑定的邮箱。之后每次提交代码，Git 都会用这个身份记录作者。

1. 推荐用 GitHub CLI 登录 GitHub

如果你用 Mac，之后可以装 GitHub 官方命令行工具：

```
brew install gh
gh auth login
```

登录时大致选择：

```
GitHub.com
HTTPS
Login with a web browser
```

这样以后上传代码会简单很多。

1. 创建你的御朱印 app 项目

比如项目叫 `goshuin-collection`：

```
mkdir goshuin-collection
cd goshuin-collection
git init
```

然后你开始写代码。第一次存档：

```
git add .
git commit -m "Initial commit"
```

1. 在 GitHub 上新建仓库

去你的 GitHub：

https://github.com/SpringSea1101

点右上角 `+` → `New repository`

仓库名可以叫：

```
goshuin-collection
```

然后不要勾选 README，因为本地已经有项目的话，先保持空仓库更简单。

1. 把本地项目连接到 GitHub

GitHub 创建仓库后会给你类似这样的地址：

```
git remote add origin https://github.com/SpringSea1101/goshuin-collection.git
git branch -M main
git push -u origin main
```

之后日常流程就只有三步：

```
git add .
git commit -m "写清楚这次改了什么"
git push
```

**你以后最常用的命令**

查看现在改了什么：

```
git status
```

保存改动：

```
git add .
git commit -m "Add shrine stamp list page"
```

上传到 GitHub：

```
git push
```

从 GitHub 拉取最新版本：

```
git pull
```

**我的建议**

你现在可以先用一个很简单的工作方式：

1. 每完成一个小功能就 `commit`
2. 每天结束前 `push`
3. commit 信息用英文或中文都可以，但要写清楚，比如：
   - `Add shrine detail page`
   - `新增御朱印详情页`
   - `Fix stamp image upload bug`

如果你愿意，我可以下一步直接帮你检查你这台电脑现在的 Git 是否已经配置好，然后一步步带你把当前项目 `/Users/spring/Documents/HiToTrip` 连接到你的 GitHub。