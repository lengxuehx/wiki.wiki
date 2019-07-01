## 1. 相关分支

  * 两个长期分支：master和dev， master用于发布，不允许直接提交代码，只接受来自dev分支和hotfix/xxx的merge； dev是任何新的特性开发的基础分支

  * 特性分支： 临时分支，任何新的功能开发应当基于dev创建新的特性分支feature/xxx，完成代码并测试后提交target为dev分支的merge request，经review后完成merge，merge后删除该feature/xxx分支

  * 修复分支： 临时分支，dev分支上发现bug后，相关人员基于dev分支创建修复分支fix/xxx，完成代码并测试后提交target为dev分支的merge request，经review后完成merge，merge后删除该fix/xxx分支(小的fix可以直接在dev分支上提交)

  * 热修复分支： 临时分支，已经发布的代码如果发现bug，相关人员基于master创建新的热修复分支hotfix/xxx，完成测试后提交target为master分支的merge request，经review后merge到master分支， 并cherry-pick到dev分支

## 2. 研发流程
