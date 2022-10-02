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