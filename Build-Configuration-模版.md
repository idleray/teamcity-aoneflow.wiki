## Build Configuration 模版
AoneFlow 流水线的自动化管理通过 TeamCity 的 Build Configuration 来实现。
> 以 tool 命名的模板是借助 TeamCity 的功能来实现的工具。

### template_tool_create_daily
  创建每日构建分支。分支名规则是`daily/time`，time 精确到秒。  
  创建一个 Build Step，Runner Type 选择 “Command Line”
```
branch=qa-%qa_branch%
echo $branch

buildBranch=%teamcity.build.branch%
echo "$buildBranch"
if [ "refs/heads/master" != "$buildBranch" ]; then
    echo "必须在master分支执行!"
    exit 1
fi

branchExisted=$(GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git ls-remote --heads origin $branch)
echo "$branch是否存在：$branchExisted"
if [ -n "$branchExisted" ]; then
    echo "删除远程$branch--->"
    GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git push origin --delete $branch || exit $?
fi

localBranch=$(git branch --list $branch)
if [ -n "$localBranch" ]; then
  echo "删除本地$branch--->"
  git branch -D $branch || exit $?
fi

echo "创建$branch"
git checkout -b $branch origin/master
GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git push origin HEAD || exit $?
```
在 Command Line 执行 push 操作，如果 git 库是使用 http 协议，需要输入用户密码，而脚本是 TeamCity 自动执行，运行会报错。因此，git 库使用 SSH 协议。
`Build Features` 增加 `SSH agent`，在 SSH agent 中选择一个私钥：

<img width="1112" alt="9A2FB226-E39A-4B81-B35D-E08F2799D41F" src="https://user-images.githubusercontent.com/381755/193225292-29a6a5cc-4a3a-437f-ad4a-86dd5d5c5bd8.png">

为了避免[SSH Host Key Checking](https://www.jetbrains.com/help/teamcity/2022.04/ssh-agent.html#Disabling+SSH+Host+Key+Checking)，在每个命令前增加 GIT_SSH_COMMAND 的命令
```
GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no"
```

### template_tool_create_qa
创建 qa 分支。这个工具会删除已有的 qa 分支，并从 master 分支创建新的分支，push 到远程。
```
branch=qa-%qa_branch%
echo $branch

buildBranch=%teamcity.build.branch%
echo "$buildBranch"
if [ "refs/heads/master" != "$buildBranch" ]; then
    echo "必须在master分支执行!"
    exit 1
fi

branchExisted=$(GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git ls-remote --heads origin $branch)
echo "$branch是否存在：$branchExisted"
if [ -n "$branchExisted" ]; then
    echo "删除远程$branch--->"
    GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git push origin --delete $branch || exit $?
fi

localBranch=$(git branch --list $branch)
if [ -n "$localBranch" ]; then
  echo "删除本地$branch--->"
  git branch -D $branch || exit $?
fi

echo "创建$branch"
git checkout -b $branch origin/master
GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git push origin HEAD || exit $?
```
同理，template_tool_create_qa 也要增加 `SSH agent` 功能。  
`%qa_branch%`是一个 Configuration Parameters  
<img width="768" alt="8EB0B51C-8835-44CB-B1A5-4EC081A77835" src="https://user-images.githubusercontent.com/381755/193422144-d787c70d-af96-46c9-966b-a93f30bd8c1f.png">

### template_tool_create_release_prd
和 `template_tool_create_qa` 类似，创建生产环境发布分支。

**step 1、检查 release_prd 分支**  
为了确保 release_prd 分支的正确性，在创建前需要检查仓库的状态。
```
buildBranch=%teamcity.build.branch%
echo "$buildBranch"
branch="release_prd"
#git branch -a

branchExisted=$(GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git ls-remote --heads origin $branch)
echo "$branch is：$branchExisted"
if [ -z "$branchExisted" ]; then
    echo "$branch不存在"
    exit 0
fi

if [ "refs/heads/master" != "$buildBranch" ]; then
    echo "必须在master分支执行!"
    exit 1
fi

echo "fetch $branch分支的最新修改"
GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git fetch origin $branch

echo "比较远程release_prd和master的不同"
branchDiff=$(git diff origin/release_prd..origin/master)
if [ -n "$branchDiff" ]; then
    echo "release_prd和master代码不一致，请检查！"
    exit 1
fi
```
**step 2、创建 release_prd 分支**
```
branch="release_prd"
echo $branch

branchExisted=$(GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git ls-remote --heads origin $branch)
echo "$branch是否存在：$branchExisted"
if [ -n "$branchExisted" ]; then
    echo "删除远程$branch--->"
    GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git push origin --delete $branch || exit $?
fi

localBranch=$(git branch --list $branch)
if [ -n "$localBranch" ]; then
  echo "删除本地$branch"
  git branch -D $branch || exit $?
fi

echo "创建$branch"
git checkout -b $branch origin/master  || exit $?
GIT_SSH_COMMAND="ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no" git push origin HEAD || exit $?
```
### template_flow_automerge
这是整个流程的核心，用于自动化合并分支。  
`Build Step` 创建一个 Command Line，但并没有实际的构建步骤，目的是为了触发 [Automatic merge](https://www.jetbrains.com/help/teamcity/2022.04/automatic-merge.html)
<img width="941" alt="6CD19DD3-A1D3-485E-94DB-7FD51F8EE3FE" src="https://user-images.githubusercontent.com/381755/193422802-fb9d3137-4961-4d2e-b932-1f3943252923.png">

`Triggers` 使用 `VCS Trigger`，监听 `Feature` 和 `<default>` 分支。
> default 指向的是 master 分支

<img width="921" alt="ABC8397D-0023-465A-94E2-1B67EDE1F226" src="https://user-images.githubusercontent.com/381755/193422824-0b757034-1af0-47d9-b58d-b3bc2af7d283.png">

`Build Features` 增加 `Automatic merge`  
<img width="689" alt="2FBEB1D4-0013-4203-AD34-D82BE9850BEB" src="https://user-images.githubusercontent.com/381755/193422854-9f289f1b-77c3-45f6-a0e4-929460027f6c.png">  
`Branch filter` 中填写需要合并的分支。特性分支可以有多个。除了特性分支，default（master）分支也要加入，保证最新的代码能自动合并。  
`Merge into branch` 填写合并目标分支。上例是合并到release_daily分支。  
如果需要，可以创建多个 `Automatic merge`  
<img width="1107" alt="BC9B8D51-19F3-4EF0-A35D-6093BEC76EB9" src="https://user-images.githubusercontent.com/381755/193422885-ef9f5bcd-e525-44de-9504-29cc346be26a.png">
> 注意：创建 `Automatic merge` 后，并不会自动进行合并。只有 `Branch filter` 指定的分支触发build时，才会把对应的分支合并到 `Merge into branch` 指定的分支。

### template_tool_merge_to_master
用于手动把 `release_prd` 分支合并到 `master` 分支。  
Build Step：
```
echo "合并 release_prd 到 master"
buildBranch=%teamcity.build.branch%
echo "$buildBranch"

if [ "release_prd" != "$buildBranch" ]; then
    echo "必须在release_prd分支执行合并!"
    exit 1
fi
```
在 `Build Features` 增加 `Automatic merge`  
<img width="762" alt="A7AE582F-6CC4-42F2-9370-5C235F939712" src="https://user-images.githubusercontent.com/381755/193422928-cd789137-f92b-44b7-9930-fe6b30826da9.png">
