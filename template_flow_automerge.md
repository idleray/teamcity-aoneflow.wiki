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
