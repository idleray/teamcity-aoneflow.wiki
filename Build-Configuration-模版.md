## Build Configuration 模版
AoneFlow 流水线的自动化管理通过 TeamCity 的 Build Configuration 来实现。
> 以 tool 命名的模板是借用TeamCity的功能实现的工具。

### template_tool_create_daily
  创建每日构建分支。分支名规则是`daily/_time_`，time精确到秒。  
  创建一个 Build Step，Runner Type 选择“Command Line”
```
buildBranch=%teamcity.build.branch%
echo "$buildBranch"
if [ "refs/heads/master" != "$buildBranch" ]; then
    echo "必须在master分支执行!"
    exit 1
fi

date="`TZ=Asia/Shanghai date +\%Y\%m\%d\%H\%M\%S`"
dailyBranch=daily/$date

git checkout -b $dailyBranch origin/master || exit $?
echo "push $dailyBranch to remote"
GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git push origin HEAD || exit $?
```
在 Comman Line 执行 push 操作，如果 gi t库是使用 http 协议，需要输入用户密码，而脚本是 TeamCity 自动执行，运行会报错。因此，git库使用 SSH 协议。
`Build Features` 增加 `SSH agent`，在SSH agent 中选择一个私钥：

<img width="1112" alt="9A2FB226-E39A-4B81-B35D-E08F2799D41F" src="https://user-images.githubusercontent.com/381755/193225292-29a6a5cc-4a3a-437f-ad4a-86dd5d5c5bd8.png">

为了避免[SSH Host Key Checking](https://www.jetbrains.com/help/teamcity/2022.04/ssh-agent.html#Disabling+SSH+Host+Key+Checking)，在每个命令前增加GIT_SSH_COMMAND的命令
```
GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no"