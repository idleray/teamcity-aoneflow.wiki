## 流水线父工程
在 TeamCity 创建2个父工程。
- 【AoneFlow流水线】工程
- 【AoneFlow流水线_PRD】工程


下图是创建好的示例：

<img width="266" alt="22D0C36A-0E3B-451F-BDA9-3C9A37373BD9" src="https://user-images.githubusercontent.com/381755/193219953-f5e593a5-860b-47b3-acc6-3efbc2b48d58.png">

## 【AoneFlow流水线】工程
【AoneFlow流水线】是日常开发和测试流水线的父工程，保存通用的数据，包括`VCS Roots`、`SSH Keys`、`Build Configuration Templates`。

- VCS Roots

  git 库的配置。git 库的 url 选择 SSH 协议访问，具体原因在后面说明。  
  <img width="712" alt="56D5A255-4DA0-4F2B-AD88-6B9014A0E47B" src="https://user-images.githubusercontent.com/381755/193219501-3af25bd8-7073-411c-b42e-5d88139bf464.png">  
  `Default branch`设置为 master。  
  `Branch specification` 指定feature、bugfix、daily、qa分支。

- SSH Keys

  上传访问 git 库的私钥。

- Build Configuration Templates

  实现自动化管理的模板，包括`template_tool_create_daily`、`template_tool_create_qa`、`template_flow_automerge`。

## 【AoneFlow流水线_PRD】工程
【AoneFlow流水线_PRD】是上线发布流水线的父工程。与【AoneFlow流水线】类似，但配置有区别。
- VCS Roots

  `Default branch`设置为 master。  
  `Branch specification` 指定 release_prd 分支。

- SSH Keys

  上传访问 git 库的私钥。这个私钥具有读写保护分支的权限。

- Build Configuration Templates

  实现自动化管理的模板，包括`template_tool_create_release_prd`、`template_tool_merge_to_master`。