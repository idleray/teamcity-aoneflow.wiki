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