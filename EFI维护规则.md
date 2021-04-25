## 维护宗旨

帮助小白少踩坑，可以快速吃上黑苹果

## 如何维护/共享EFI

### 如何提交个人修改 

> 目前主仓库为：https://github.com/gclm/Hackintosh-LEGION-Y7000P-I7-9750H

- fork 主仓库
- 在个人仓库进行修改，修改完发起pr（Pull requests）
- 合并pr

### 发版要求

> 本项目遵循[语义化版本 2.0.0](https://semver.org/lang/zh-CN/)

1. **稳定版**：

   稳定版保证随时可以使用，其中包含了比较稳定的功能。您可以通过下列命令获取稳定版的EFI

   ```shell
   git clone -b master https://github.com/gclm/Hackintosh-LEGION-Y7000P-I7-9750H.git
   ```
   
2. **开发版**

   开发版保证大多数情况下可以使用，其中相对于稳定版额外包含了一些改动，比如新功能、错误修复和功能变更等。 您可以通过下列命令获取开发版的EFI

   ```shell
   git clone -b dev https://github.com/gclm/Hackintosh-LEGION-Y7000P-I7-9750H.git
   ```

3. **分支说明**

   - master：稳定版分支，保证随时可用。
   - dev：开发版分支，保证大多数情况下可用。
   - feature-xxxx：新功能开发分支，不保证可用性，开发完成后会合并到 `dev` 分支。
   - bugfix-xxxx：错误修复分支，不保证可用性，修复完成后一般会合并到 `dev` 分支， 如果错误比较严重会直接合并到 `master` 分支。
   - change-xxxx：功能变动分支，不保证可用性，开发完成后会合并到 `dev` 分支。
   
4. **发布稳定版要求**

   必须有50%的维护者进行测试后才可以发布
   
   