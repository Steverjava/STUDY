# 分布式Git
### 作为贡献者
1. 提交信息(Commit Message)
    - 格式
    ```text
    <type>(<scope>): <subject>

    <body>

    <footer>
    ```
    - 类型 type：
        |名称|含义|
        |---|---|
        |feat|新功能
        |fix|修复 Bug
        |docs|文档变更
        |style|代码格式调整，不影响逻辑
        |refactor|重构，不新增功能也不修复 Bug
        |perf|性能优化
        |test|测试相关
        |build|构建系统或依赖变更
        |ci|CI 配置变更
        |chore|杂项维护
        |revert|回滚提交
    - 作用域 scope:
        auth、user、order、api……
    - 标题 subject:
        - 动词开头，简洁说明改了什么
        - 不超过 50 个字符
        - 不以句号结尾
    - 正文 body:
        - 说明为什么改、改了什么、有什么影响
        - 每行建议不超过 72 个字符
    - 脚注 footer:
        - BREAKING CHANGE: 不兼容变更说明
        - Closes /#123 / Fixes /#456
    
    例如：
    ```text
    feat(auth): 支持手机号验证码登录

    新增手机号验证码登录流程，保留原有密码登录方式。

    Closes /#123
    ```
2. 一个提交一件事
3. 将分支变基到最新的master上，让提交历史是一条直线
### 作为维护者
1. 拉取别人的PR到本地测试
    ```bash
    # 把他仓库的地址加为一个远程仓库（取名叫 jessica）
    git remote add jessica git://github.com/jessica/myproject.git

    # 拉取他的代码
    git fetch jessica

    # 基于他的分支创建一个本地分支
    git checkout -b ruby-client jessica/ruby-client
    ```
2. 合并别人的代码
    - Merge:会产生一个合并提交，历史会分叉
    - Rebase:把别人的分支rebase到主线后
    - Cherry-pick:从别人的几个提交中挑出几个合并
    `git cherry-pick e43a6` -> 会将这个提交的改动作为一个新提交应用到当前分支上
3. GitHub 快速拉取PR
    - 某个PR的编号是#958
    - 执行`git fetch origin refs/pull/958/head`
    - 然后`git checkout FETCH_HEAD`就在本地看到了这个PR的代码
4. 打标签发布(Release)
    - `git tag -a v1.0 -m "Version 1.0"` -> 创建一个附注标签
    - `git push origin v1.0` -> 推送标签到服务器
    - `git archive master --prefix='project/' --format=zip > project-v1.0.zip` -> 如果你要发给别人源码包