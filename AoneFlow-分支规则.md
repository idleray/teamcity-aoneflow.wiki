# 引言
[Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) 诞生于十年前，现在仍然有很多公司内使用。但Gitflow有很大的缺点：
- 流程复杂，分支合并规则繁琐

    Gitflow 的分支命名规范定义了多种分支，在不同的阶段合并不同的分支。

- 易合难分

    feature 分支的代码合并到 develop 分支后，如果后续又想把代码从 develop 删除，是比较困难和麻烦的。

# 为什么选择 AoneFlow
业务导向的互联网公司（比如电子商务类）会存在多需求并行开发，但需求上线时间不确定，或需求在上线前会撤回。那么 AoneFlow 是一个合适的选择。

# AoneFlow 分支规则
AoneFlow 有三种分支类型：主干分支、特性分支、发布分支。结合本人在公司的开发流程，定义了以下的分支命名规则：
- master

    主干分支，这是唯一的长期分支。

- feature/xxx

    特性分支，用于需求开发。
- bugfix/xxx

    bugfix 分支，流程与 feature 分支相同。

- daily/xxx

   每日构建分支。属于发布分支，用于每日构建的CI。

- qa-x

   测试分支，属于发布分支。用于测试环境的CI。

- release_prd

   生产环境分支，属于发布分支。用于生产环境发布。