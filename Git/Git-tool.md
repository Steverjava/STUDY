# Git工具
### Git贮藏(stash)
在无法切分支又不能提交的情况下，需要改别的内容时，可以使用贮藏，将工作区返回最后一次提交的状态
- `git stash` 使用贮藏
- `git stash list` 查看藏了什么
- `git stash pop/apply` 从贮藏中拿出来
    - pop -> 删除贮藏
    - apply -> 不删除贮藏
    - apply --index -> 会将暂存状态一并取回
### Git重置揭密(reset)
- `git reset --soft HEAD~1` HEAD后退一步，撤销commit，不动暂存区与工作区
- `git reset (--mixed) HEAD~!` 撤销commit、add，工作区不动
- `git reset --hard HEAD~1` 撤销commit、add、删除工作区
### Git交互式变基(rebase -i)
将本地多个commit捏成一个提交
`git rebash -i HEAD~5`
弹出编辑器，列出最近的5个提交
```text
pick 1a2b3c4 update
pick 5d6e7f8 fix typo
pick 9a0b1c2 再改一下
pick 3d4e5f6 这次真改好了
pick 7a8b9c0 补充注释
```
将除了第一个之外的pick全改为squash(s)
```text
pick 1a2b3c4 update
squash 5d6e7f8 fix typo
squash 9a0b1c2 再改一下
squash 3d4e5f6 这次真改好了
squash 7a8b9c0 补充注释
```
保存后退出，再合并提交信息，保存退出
- pick 保存这个提交
- squash 合并到上一个提交
- reword 修改提交信息
- drop 删除这个提交
### Git调试
- `git blame 文件名` 输出文件的每一行，并且精确显示谁在什么时候、哪个提交里写了这一行
- `git bisect` 二分法找bug
    1. `git bisect start`
    2. `git bisect bad`
    3. `git bisect good 确定最后一个没问题的提交的SHA-1`
    4. Git会自动把代码切到中间的提交，测试后
        用`git bisect good/bad`
    5. `git bisect reset`回复原状 