# Git 分支
### 分支基本概念
- 提交：`git commit`-> 会创建一个提交对象(包含一个指向项目快照的指针、基本信息、一个指向父提交的指针)
```text
C1 ← C2 ← C3 ← C4
```
- 分支：一个“指针”，指向某个提交。
```text
C1 ← C2 ← C3 ← C4
                ↑
              master
```
- HEAD：特殊指针，指向你当前所在的分支
```text
C1 ← C2 ← C3 ← C4
                ↑
              master ← HEAD
```

---

### 创建和切换分支
- `git branch` -查看当前所有分支
- `git branch testing` -创建新分支（会在当前提交上创建一个新指针“testing”）
    ```text
    C1 ← C2 ← C3 ← C4
                    ↑
             master   testing
                ↑
              HEAD
    ```
- `git checkout teseting/git switch testing` -切换分支
    ```text
    C1 ← C2 ← C3 ← C4
                    ↑
             master   testing
                        ↑
                       HEAD
    ```
- `git checkout -b testing/git switch -c testing` -创建并立即切换

---
### 在分支上提交
`git commit -a -m "在 testing 上做修改"`
```text
C1 ← C2 ← C3 ← C4   ←  C5
                ↑      ↑
              master  testing ← HEAD
```
当你切回master，工作区文件会变回指向的C4的状态。
不同的分支可以有不同的代码状态，互不干扰。

---
### 合并分支
1. 先切回目标分支
`git checkout master`
2. 执行合并
`git merge testing`
 - A.快速合并(fast-forward)
    如果master指向的提交是testing的祖先
    Git只需要把master的指针移到C5
    ```text
    C1 ← C2 ← C3 ← C4 ← C5
                        ↑
                  master, testing
    ```
 - B.三方合并
    如果两个分支分叉了：
    ```text
              C4 ← C5  (testing)
              /
        C1 ← C2 ← C3   (master)
    ```
    1.找到分支的共同祖先
    2.把C2、C5、C3三个快照做三方合并
    3.生成一个新的合并提交C6
    ```text
               C4 ← C5
               /      \
        C1 ← C2 ← C3 ← C6  (master)
    ```
<br/>

3. 合并冲突
另一个分支改了同一个文件的同一部分。
打开冲突文件：
```text
    <<<<<<< HEAD
    你的版本
    =======
    对方的版本
    >>>>>>> testing
```
 1.手动编辑，决定保留部分，删掉标记
 2.`git add 冲突文件` 标记为已解决
 3.`git commit` 完成合并
 <br/>

`git merge --abort` -放弃合并
<br/>

4. 删除已合并的分支
`git branch -d testing`
如果没合并，Git会拒绝删除，需要使用 `-D`强删。 

---
### 远程分支
当你克隆一个仓库时，Git会：
 - 把远程仓库命名为 `origin`
 - 下载所有数据
 - 创建一个本地 `master`分支
 - 同时创建一个 `origin/master`指针
    *`origin/master`是远程跟踪分支，记录的是你<b>最后一次和远程通信时，远程master在哪</b>，它是一个书签，无法直接编辑。*
<br>

```text
远程服务器：        origin/master → C5

你本地：            master → C3
                   origin/master → C5
```
本地的master和远程的master可以不同步。
- `git fetch origin` -抓取远程更新 *会更新远程，但不会自动合并，不会改变工作区*
- `git pull origin master` -拉取并合并
- `git push origin master` -推送本地分支
- `git checkout -b serverfix origin/serverfix` -Git 会自动创建一个本地`serverfix`，跟踪`origin/serverfix`
- `git branch -vv` -查看跟着关系
- `git push origin --delete serverfix` -删除远程分支

### 变基
例如：
```text
        C4 ← C5  (experiment)
       /
C1 ← C2 ← C3     (master)
```
这个分支如果使用“merge”->`git checkout experiment`、`git merge master`，则会变成
```text
        C4 ← C5 ← C6  (experiment)
       /         /
C1 ←  C2  ←  C3 ←
```
产生合并提交C6，并在历史形成分叉  
如果使用“rebase”-> `git checkout experiment`、`git rebase master`,则会变成
```text
C1 ← C2 ← C3 ← C4' ← C5'  (experiment)
                ↑
              master
```
- Git会找到共同祖先C2
- 把experiment上的C4、C5提出来
- 指向master的C3，生成新的C4'和C5'

**rebase会重写提交生成新的SHA-1！**
### 工作树
- 创建新工作树 `git worktree add <新目录路径> <分支名>` 如果没有分支想要一起创建分支则加入 `-b` 在路径与分支名中间即可
- 查看所有工作树 `git worktree list`
- 删除工作树 `git worktree remove`
- 清理失效的记录 `git worktree prune`