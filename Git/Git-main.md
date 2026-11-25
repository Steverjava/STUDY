# Git 基础
### Git 基本概念
![工作流程](../Material/git-command.jpg)[^1]
- **工作区(workspace)** —本地目录
- **暂存区(stage/index)** —存放在`.git`下的index文件
- **版本库/本地仓库(local repositort)** —`.git`目录
- **远程仓库(remote repository)** —服务器上的仓库

![关系](../Material/1352126739_7909.jpg)[^1]
- **未跟踪(Untracked)** —工作区
- **已跟踪(Tracked)** —暂存区
- **已修改(modifiled)** —工作区
- **已暂存(staged)** —暂存区
- **已提交(committed)** —版本库

---

### Git配置

```bash
git config --global user.name "xxxx" #提交者名字
git config --global user.email xxxx@xxxx.xxx #提交者邮箱
```
`git conig --list` —查看配置信息

---

### 创建Git仓库
- 把现有文件夹变成 Git 仓库
``` bash
cd 项目文件夹
git init # git初始化
```
*完成后生成`.git`文件夹*

- 网上克隆仓库
```bash
git clone https://...... .git 新库名(可选)
```

---

### 操作命令
##### 基本
- `git status` —查看当前状态
- **`git add` —把文件加入暂存区**
- **`git commit` —提交**
*-m "xxx" —提交说明*
*-a —把已追踪的文件暂存并提交*
- `git log` —提交历史
*--oneline —每个提交一行显示*
*--stat —哪些文件、多少行*
*-p —修改的具体内容*
*-x —只看最近的X行*
##### 撤销操作
- `git commit --amend` —重做提交**会替换上一次的提交**
- `git reset --soft HEAD~1` —撤销提交，保留暂存区和工作区
- `git reset --mixed HEAD~1` —撤销提交，取消暂存，保留工作区
- `git reset --hard HEAD~1` —撤销提交，取消暂存，覆盖工作区
- `git checkout --文件名` —将该文件用暂存区的版本覆盖工作区的版本
##### 远程仓库
- `git remote` —列出远程仓库的简写名
- `git remote -v` —列出详细的URL
- `git remote add pb https://......` —添加远程仓库并用pb作为代称
- `git fetch origin` —拉取不合并
- `git pull origin master` —拉取并合并到当前分支
- `git push origin master` —推送到远程
- `git remote show origin` —查看远程仓库详情
- `git remote rename pb paul` —重命名远程仓库
- `git remote remove paul` —删除远程仓库
##### 打标签
- `git tag` —列出所有标签
- `hit -l "xxx"` —查找标签
- `git tag -a vxxx -m "xxx"` —附注标签*包含打标签者信息、日期、说明*
- `git tag vxxx` —轻量标签
- `git tag -a vxxx 7位哈希值` —给过去的提交打标签
- `git push origin vxxx` —推送单个标签
- `git push origin --tags` —推送所有标签
- `git tag -d vxxx` —删除本地标签
- `git push origin --delete vxxx` —删除远程标签
##### 差异对比
- `git diff` —工作区与暂存区
*--staged —暂存区与上次提交*

---

### Git `.gitignore`文件
```gitignore
*.[oa] #忽略所有.o和.a文件
*~ #忽略所有以~结尾的文件
*.log #忽略所有的.log文件
node_modules/ #忽略node_modules 目录 （任何层级）
/TODO #只忽略当前目录下的TODO
doc/*.txt #只忽略doc/*.txt
doc/**/*.pdf #忽略doc/下所有子目录里的.pdf
!lib.a #例外
```

[^1]: 来自菜鸟教程