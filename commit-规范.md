# 概述

git commit 是降低后续维护成本的重要工具。一般来说，commit message应该清晰明了，说明本次提交的目的，具体做了什么操作。因此在实际开发工作中，应该尽可能避免提交千奇百怪、中英文混合使用以及 “bug fix” 等不良 commit message。

# 格式

```plain
<type>(<scope>): <subject>
```
- 「必须」type    指代此次 commit 的类型，类型见下表。
- 「可选」scope   说明此次提交的影响范围，如全局则可不写。
- 「必须」subject 是 commit 的简短描述，一般不超过 50 字。建议使用中文且结尾不加标点符号。

## type 类型表

type 能且只能使用以下类型，**如果在一个 commit 中存在多中 type 类型，则建议分次进行 commit**。

1. feat：新功能（feature）。

2. fix/to：修复bug，可以是QA发现的BUG，也可以是研发自己发现的BUG。

  - fix：产生diff并自动修复此问题。适合于一次提交直接修复问题 
  - to：只产生diff不自动修复此问题。适合于多次提交。最终修复问题提交时使用fix 

3. docs：文档（documentation）。

4. style：格式（不影响代码运行的变动）。

5. refactor：重构（即不是新增功能，也不是修改bug的代码变动）。

6. perf：优化相关，比如提升性能、体验。

7. test：增加测试。

8. chore：构建过程或辅助工具的变动。

9. revert：回滚到上一个版本。

10. merge：代码合并。

11. sync：同步主线或分支的Bug。
