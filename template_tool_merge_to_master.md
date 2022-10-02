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