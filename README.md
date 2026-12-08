从零创建一个本地仓库并完成首次提交，认识 .git 目录与提交哈希。
新建实验目录并进入：mkdir git-lab && cd git-lab
初始化仓库：git init；执行 ls -a（Windows 用 dir /a）确认出现隐藏目录 .git。
创建 README.md，写入学号、姓名与实验日期。
执行 git status，此时 README.md 显示为 Untracked。
执行 git add README.md 后再次 git status，显示为 Changes to be committed。
提交：git commit -m 'docs: 初始化仓库并添加 README'
执行 git log --oneline，记录生成的提交哈希。