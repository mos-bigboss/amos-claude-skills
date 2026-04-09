---
name: commit
description：用conventional commit格式自動生成commit message
disable-model-invocation: true
---
幫我commit目前所有的修改。
commit message規則：
1. 用conventional commit格式（feat：、fix：、refactor:等開頭）
2. 第一行不超過50個字元
3. 如果改動比較多，加body說明為什麼改
先用git diff看改了什麼，再決定commit message。