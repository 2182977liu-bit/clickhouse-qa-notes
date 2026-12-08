# 13 · Git 基本操作与多行提交信息（Vim 全流程）

> 工具篇。回答两件事：**一次提交怎么写好几行说明（用 Vim）**，以及**分支、提交、同步这些日常操作怎么做**。
> 每条命令都带中文注释；示例基于 Git 2.34（`switch` / `restore` 需要 Git ≥ 2.23）。

## 这一页在讲什么

| 主题 | 章节 |
| --- | --- |
| 首次配置（身份、编辑器、默认分支） | 一 |
| 日常五步工作流 | 二 |
| `git commit` 的各种写法 | 三 |
| **多行提交信息：Vim 按键级全流程 + 三种免编辑器写法** | 四 |
| 分支：创建、切换、合并、删除 | 五 |
| 远程同步：fetch / pull / push | 六 |
| 撤销与回退（按危险程度分级） | 七 |
| 临时保存现场 stash | 八 |
| 查看历史与差异 | 九 |
| `.gitignore` | 十 |
| **从指定地址克隆指定仓库**（HTTPS/SSH、指定分支、浅克隆、子模块、私有认证、只取子目录） | 十一 |
| **怎么分清本地分支与远程分支**（三种引用、`-r`/`-a`/`-vv`、跟踪关系、实时查服务器） | 十二 |
| **怎么添加云端分支**（push 建立、refspec 改名、基于远程/提交/标签建、孤儿分支、网页端建） | 十三 |
| **把改好的代码提交到指定仓库的指定分支（带说明）**：完整流程与四种分支/仓库错位场景 | 十四 |

**一句话结论**：`git commit` **不加 `-m`** 就会打开编辑器（设成 Vim 后按 `i` 输入、`Esc` 再 `:wq` 保存），第一行是标题、空一行后随便写多少行正文；不想开编辑器就用**多个 `-m`** 或 `-F` 读文件。

---

## 一、第一次用先配置

```bash
git config --global user.name  "qingsong"          # 提交作者名；--global 表示对当前用户的所有仓库生效
git config --global user.email "you@example.com"   # 提交邮箱；GitHub 用它把提交关联到你的账号
git config --global core.editor "vim"              # 关键：把 Git 的默认编辑器设为 Vim（不设可能是 nano）
git config --global init.defaultBranch main        # 新仓库默认分支名设为 main（老版本默认是 master）
git config --global pull.rebase false              # pull 时用 merge 而非 rebase（新手更安全，行为可预期）
git config --global core.quotepath false           # 中文文件名不转义成 \344\275\240 这种八进制
git config --list --show-origin                    # 查看所有生效配置，并显示每项来自哪个文件
```

| 参数 | 作用 | 备注 |
| --- | --- | --- |
| `--global` | 写进 `~/.gitconfig`，对所有仓库生效 | 不加则只写当前仓库的 `.git/config` |
| `--system` | 全机器生效 | 需要管理员权限，一般不用 |
| `core.editor` | Git 需要你输入文字时调用哪个编辑器 | 影响 commit、rebase -i、tag 等 |
| `init.defaultBranch` | `git init` 时的初始分支名 | 只影响新建仓库 |

---

## 二、日常五步工作流

```bash
git status                       # ① 看当前状态：哪些改了、哪些已暂存、在哪个分支
git add src/main.cpp             # ② 把指定文件放进「暂存区」（准备提交的清单）
git add -A                       #    或者：把所有改动（新增/修改/删除）都加入暂存区
git diff                         # ③ 看「工作区 vs 暂存区」的差异（还没 add 的部分）
git diff --staged                #    看「暂存区 vs 上次提交」的差异（即将被提交的内容）
git commit                       # ④ 提交：不带 -m 会打开编辑器写说明（见第四节）
git push                         # ⑤ 推送到远程当前分支
```

三个区域的关系，记住这张图就不会乱：

```
工作区（你编辑的文件）
   │ git add
   ▼
暂存区（index，准备提交的快照）
   │ git commit
   ▼
本地仓库（.git 里的提交历史）
   │ git push
   ▼
远程仓库（GitHub / Gitee）
```

---

## 三、`git commit` 的各种写法

```bash
git commit -m "fix: 修正分区裁剪的边界条件"   # 最常用：单行说明，-m = message
git commit -am "fix: 修正边界条件"            # -a = 自动暂存「已跟踪文件」的修改，跳过 git add
                                             # 注意：新建的未跟踪文件不会被 -a 带上
git commit                                   # 不带 -m：打开编辑器写多行说明（本篇重点）
git commit -v                                # -v = verbose，编辑器里附带本次 diff，边看边写
git commit --amend                           # 修改「最近一次」提交（说明或内容），会生成新的提交 ID
git commit --amend --no-edit                 # 只把新暂存的改动并入上次提交，说明保持不变
git commit --allow-empty -m "chore: 触发 CI"  # 允许空提交（没有文件改动也提交）
git commit -F msg.txt                        # 从文件读取提交说明（F = file）
git commit -S -m "feat: 带签名的提交"          # -S = GPG 签名（需先配置签名密钥）
```

| 参数 | 全称 | 作用 | 能否省略 |
| --- | --- | --- | --- |
| `-m` | `--message` | 直接给一行说明 | 省略则打开编辑器 |
| `-a` | `--all` | 自动暂存已跟踪文件的修改 | 可省；新文件仍需 `git add` |
| `-v` | `--verbose` | 编辑器中显示 diff | 可省 |
| `-F` | `--file` | 从文件读说明，`-F -` 表示从标准输入读 | 可省 |
| `--amend` | — | 改写上一次提交 | 可省；**已推送的提交慎用** |
| `--no-edit` | — | 配合 `--amend`，保留原说明 | 可省 |

---

## 四、多行提交信息：Vim 全流程

### 4.1 先确认编辑器是 Vim

```bash
git config --global core.editor "vim"   # 设为 Vim
git config --global core.editor         # 读回确认，应输出 vim
echo $GIT_EDITOR $EDITOR                # 这两个环境变量优先级高于 core.editor，非空时会覆盖它
```

优先级：`GIT_EDITOR` 环境变量 > `core.editor` 配置 > `VISUAL` > `EDITOR` > 编译时默认值（常见是 vi/nano）。**如果发现打开的不是 Vim，先看这两个环境变量。**

### 4.2 完整流程（按键级）

```bash
git add -A          # 先把改动放进暂存区
git commit          # 回车后 Git 打开 Vim，编辑 .git/COMMIT_EDITMSG 这个临时文件
```

打开后你会看到类似内容：

```

# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
#
# On branch main
# Changes to be committed:
#       modified:   src/main.cpp
```

按顺序操作：

1. 按 `i` —— 进入**插入模式**（左下角出现 `-- INSERT --`），此时才能打字；
2. 输入**第一行标题**，例如 `fix: 修正分区裁剪的边界条件`；
3. 按 **回车**，再按一次回车 —— **留出一个空行**（这是 Git 的约定：标题与正文之间必须空一行）；
4. 继续输入正文，想写几行写几行，每行按回车换行；
5. 按 `Esc` —— 退出插入模式，回到**普通模式**；
6. 输入 `:wq` 再按回车 —— `w` = 写入保存，`q` = 退出；Git 读到内容后完成提交。

正文示例（写完后长这样）：

```
fix: 修正分区裁剪的边界条件

之前 WHERE 只给日期时没有命中主键前缀，导致读取了整月数据。
现在把 EventDate 提前到排序键第二位，并补充 EXPLAIN 验证。

影响：查询扫描量下降，无接口变更。
```

**想放弃这次提交**：按 `Esc`，输入 `:q!` 回车（不保存退出）；或者把内容全删光只留注释行——Git 见到空说明会中止提交，提示 `Aborting commit due to empty commit message.`

### 4.3 Vim 最小按键表（只记这几个就够用）

| 按键 | 模式 | 作用 |
| --- | --- | --- |
| `i` | 普通 → 插入 | 在光标前开始输入 |
| `a` | 普通 → 插入 | 在光标后开始输入 |
| `o` | 普通 → 插入 | 在当前行下方新建一行并输入 |
| `Esc` | 插入 → 普通 | 停止输入，准备输命令 |
| `:wq` + 回车 | 普通 | **保存并退出 → 完成提交** |
| `:x` + 回车 | 普通 | 同上（等价写法） |
| `ZZ` | 普通 | 同上（不用输冒号） |
| `:q!` + 回车 | 普通 | **不保存退出 → 放弃提交** |
| `dd` | 普通 | 删除当前整行 |
| `u` | 普通 | 撤销上一步编辑 |
| `gg` / `G` | 普通 | 跳到文件开头 / 结尾 |

**最常见的卡住场景**：打开后直接打字发现乱跳——因为还在普通模式，先按 `i`。想退出却一直退不出——先按 `Esc` 再输 `:wq`。

### 4.4 提交信息的格式约定

```
<类型>: <一句话标题，不超过 50 字符>
                                     ← 必须空一行
<正文：为什么这么改、怎么改的、有什么影响，每行不超过 72 字符>

<可选脚注：Closes #123 / BREAKING CHANGE: ...>
```

常用类型：`feat` 新功能、`fix` 修 bug、`docs` 文档、`refactor` 重构、`perf` 性能、`test` 测试、`chore` 杂项。

为什么要空一行：`git log --oneline`、GitHub 提交列表都只取**第一行**当标题；不空行的话正文会被当成标题的一部分。

### 4.5 让每次提交都有模板（可选）

```bash
# ① 写一个模板文件
cat > ~/.gitmessage <<'EOF'
# 标题（50 字符内）：type: subject

# 正文（72 字符换行）：为什么改 / 怎么改 / 影响范围

# 脚注：Closes #issue
EOF

git config --global commit.template ~/.gitmessage   # ② 指定模板，之后 git commit 会预填这些提示行
git commit -v                                       # ③ -v 会在模板下方附上本次 diff，边看边写
```

模板里以 `#` 开头的行会被 Git 忽略，不会进入最终提交信息。

### 4.6 不想开编辑器？三种多行写法

```bash
# 写法一：多个 -m —— 每个 -m 成为一个段落，Git 自动在它们之间插入空行
git commit -m "fix: 修正分区裁剪的边界条件" \
           -m "之前只给日期条件时没命中主键前缀，读了整月数据。" \
           -m "现在把 EventDate 提到排序键第二位，并补 EXPLAIN 验证。"
# 结果：第 1 个 -m 是标题，后面每个 -m 各成一段正文

# 写法二：从文件读（说明很长、或要复用时最方便）
git commit -F .git/COMMIT_MSG_DRAFT.txt    # -F 指定文件；文件内容原样作为提交说明

# 写法三：从标准输入读（脚本里常用）
git commit -F - <<'EOF'
fix: 修正分区裁剪的边界条件

之前只给日期条件时没命中主键前缀，读了整月数据。
现在把 EventDate 提到排序键第二位。
EOF
# -F - 表示从 stdin 读；<<'EOF' 是 heredoc，单引号避免变量被展开
```

补充一种 Bash 写法（`$'...'` 里 `\n` 会被解释成换行）：

```bash
git commit -m $'fix: 修正边界条件\n\n补充说明第一行\n补充说明第二行'   # 仅 bash/zsh 支持 $'' 语法
```

### 4.7 写错了怎么改

```bash
git commit --amend              # 重新打开编辑器改「最近一次」提交说明（也可同时补内容）
git commit --amend -m "新的说明"  # 直接换成新的单行说明
git log -1 --pretty=full        # 查看最近一次提交的完整信息，确认改对了
```

**注意**：`--amend` 会生成**新的提交 ID**。如果这条提交已经推送到远程，再推就需要 `git push --force-with-lease`，且会影响协作者——**只在没推送过时随便用**。

---

## 五、分支操作

```bash
git branch                        # 列出本地分支，当前分支前面有 *
git branch -a                     # 列出本地 + 远程所有分支
git branch feature/login          # 创建分支（只创建，不切过去）
git switch feature/login          # 切换分支（Git 2.23+ 推荐，语义清晰）
git switch -c feature/login       # 创建并切换，-c = create
git switch -                      # 切回上一个分支（类似 cd -）
git checkout feature/login        # 老写法：切换分支（仍可用）
git checkout -b feature/login     # 老写法：创建并切换，-b = branch
git switch -c fix/bug origin/main # 基于远程 main 创建新分支并切换

git merge feature/login           # 把 feature/login 合并到「当前所在分支」
git merge --no-ff feature/login   # 强制生成一个合并提交，保留分支痕迹
git merge --abort                 # 合并冲突中途放弃，回到合并前状态

git branch -d feature/login       # 删除已合并的分支（-d 安全删除）
git branch -D feature/login       # 强制删除未合并的分支（-D 会丢提交，慎用）
git push origin --delete feature/login   # 删除远程分支
git branch -m old-name new-name   # 重命名分支（-m = move）
```

| 命令 | 用途 | 备注 |
| --- | --- | --- |
| `switch` | 只负责切分支 | 2.23+ 新增，不会误改文件 |
| `checkout` | 既切分支又能还原文件 | 语义重载，容易误操作，新手优先用 `switch` / `restore` |
| `merge` | 合并另一分支到当前分支 | 先切到「接收方」再 merge |
| `rebase` | 把当前分支的提交挪到另一分支之上 | 历史更线性，但**会改写提交 ID**，公共分支别用 |

**合并冲突处理三步**：

```bash
git status                     # ① 看哪些文件冲突（both modified）
# ② 打开文件，手工处理 <<<<<<< ======= >>>>>>> 三段标记，留下正确内容
git add <冲突文件>              # ③ 标记为已解决
git commit                     # ④ 完成合并提交（Git 已预填合并说明，:wq 即可）
```

---

## 六、远程同步

```bash
git remote -v                          # 查看远程仓库地址（fetch/push 各一行）
git remote add origin <URL>            # 添加远程仓库，origin 是习惯用的别名
git remote set-url origin <新URL>       # 修改远程地址（比如换成带 token 的地址）

git fetch origin                       # 只下载远程更新，不动你的工作区（最安全的同步）
git log HEAD..origin/main --oneline    # 看看远程比本地多了哪些提交
git merge origin/main                  # 确认后再合并进来（fetch + merge = pull）

git pull                               # 拉取并合并当前分支的远程更新
git pull --rebase                      # 拉取并把本地提交「垫」到远程之后，历史更线性
git push                               # 推送当前分支
git push -u origin main                # 首次推送并建立跟踪关系，-u = --set-upstream
git push --force-with-lease            # 强推的安全版：远程被别人更新过就拒绝（比 --force 安全）
git push origin --tags                 # 推送所有标签
```

| 概念 | 含义 |
| --- | --- |
| `origin` | 远程仓库的默认别名，可自定义 |
| 跟踪关系（upstream） | 本地分支与远程分支的绑定；建立后 `git pull` / `git push` 可省略参数 |
| `fetch` vs `pull` | fetch 只下载；pull = fetch + merge（或 rebase） |
| `--force-with-lease` | 强推前检查远程是否被别人改过，避免覆盖同事的提交 |

---

## 七、撤销与回退（按危险程度分级）

```bash
# ① 安全：只改工作区文件
git restore src/main.cpp              # 丢弃该文件「未暂存」的修改，回到暂存区版本
git restore .                         # 丢弃所有未暂存修改（不可恢复，确认后再用）

# ② 安全：只改暂存区，不动文件内容
git restore --staged src/main.cpp     # 把文件移出暂存区（取消 add），改动仍在工作区

# ③ 中等：移动分支指针
git reset --soft  HEAD~1              # 撤销最近 1 次提交，改动「留在暂存区」（想重写提交说明时用）
git reset --mixed HEAD~1              # 撤销提交并取消暂存，改动留在工作区（默认模式）
git reset --hard  HEAD~1              # 撤销提交并「删除」改动 —— 危险，未提交内容会永久丢失

# ④ 安全：已推送的提交要撤销，用「反向提交」而不是改历史
git revert <commit-id>                # 生成一个新提交，内容是指定提交的反向操作
git revert --no-commit <commit-id>    # 只把反向改动放进暂存区，先不提交
```

| 命令 | 动工作区？ | 动暂存区？ | 动历史？ | 危险度 |
| --- | --- | --- | --- | --- |
| `restore <file>` | ✅ | ❌ | ❌ | 中（丢未提交改动） |
| `restore --staged` | ❌ | ✅ | ❌ | 低 |
| `reset --soft` | ❌ | ❌ | ✅ | 低 |
| `reset --mixed` | ❌ | ✅ | ✅ | 中 |
| `reset --hard` | ✅ | ✅ | ✅ | **高** |
| `revert` | ✅ | ✅ | 追加新提交 | 低（公共分支首选） |

`HEAD~1` 表示「当前提交的上一个」，`HEAD~3` 就是往前三个；`HEAD` 本身指当前所在提交。

---

## 八、临时保存现场：stash

```bash
git stash push -m "登录功能写了一半"   # 把工作区+暂存区的改动收起来，工作区变干净
git stash list                        # 查看所有暂存记录，形如 stash@{0}
git stash show -p stash@{0}           # 看某条 stash 的具体 diff（-p = patch）
git stash pop                         # 取出最近一条并「删除」该记录
git stash apply stash@{1}             # 取出指定一条但「保留」记录（可重复应用）
git stash drop stash@{0}              # 删除指定记录
git stash clear                       # 清空所有 stash（不可恢复）
```

典型场景：功能写到一半要紧急切分支修 bug —— 先 `stash`，切过去修完，切回来 `stash pop`。

---

## 九、查看历史与差异

```bash
git log --oneline -10                 # 最近 10 条提交，每条一行（只显示标题，这就是为什么要空行分段）
git log --oneline --graph --all       # 带分支图的历史，看合并关系最直观
git log -1 --pretty=full              # 最近一条的完整信息（作者、日期、完整说明）
git log -p src/main.cpp               # 该文件的历次改动（-p 显示每次的 diff）
git log --author="qingsong" --since="1 week ago"   # 按作者和时间过滤
git show <commit-id>                  # 看某次提交的完整内容与说明
git show <commit-id>:src/main.cpp     # 看某次提交时该文件的内容
git blame src/main.cpp                # 逐行显示「最后是谁、哪次提交」改的
git diff main feature/login           # 比较两个分支的差异
git diff --stat                       # 只看每个文件改了多少行，不看具体内容
```

---

## 十、`.gitignore`

```bash
cat > .gitignore <<'EOF'
build/            # 忽略整个 build 目录（结尾斜杠表示目录）
*.o               # 忽略所有 .o 目标文件
*.log             # 忽略所有日志
!important.log    # 例外：不忽略这个文件（! 取反）
.DS_Store         # macOS 目录元数据
EOF

git check-ignore -v build/main.o      # 查某个文件被哪条规则忽略了（-v 显示规则来源）
git rm --cached config.local.yaml     # 已被跟踪的文件：从版本控制移除但保留本地文件
```

**注意**：`.gitignore` 只对**未跟踪**的文件生效。已经提交过的文件，必须先 `git rm --cached` 才会被忽略。

---

## 十一、从指定地址克隆指定仓库

### 11.1 最基本的一条

```bash
git clone https://github.com/2182977liu-bit/clickhouse-qa-notes.git
#         └── 仓库地址（必填）
# 结果：在当前目录下创建 clickhouse-qa-notes/，自动把远程命名为 origin，并检出默认分支

git clone https://github.com/2182977liu-bit/clickhouse-qa-notes.git my-notes
#                                                                 └── 可选：指定本地目录名
# 不写目录名时，用仓库名（去掉 .git）作为目录名
```

命令形态：`git clone [选项] <仓库地址> [本地目录]`。**地址必填，目录可选，选项都放地址前面。**

### 11.2 四种地址形式，选哪种

| 形式 | 示例 | 认证方式 | 适用 |
| --- | --- | --- | --- |
| HTTPS | `https://github.com/owner/repo.git` | 用户名 + **PAT**（GitHub 已不支持账号密码） | 最通用，公司网络友好 |
| SSH | `git@github.com:owner/repo.git` | 本机 SSH 私钥 | 配好密钥后免密，推拉都方便 |
| Git 协议 | `git://host/repo.git` | 无认证、只读 | 已基本弃用，多数平台已关闭 |
| 本地路径 | `/srv/repos/repo.git` 或 `file:///srv/repos/repo.git` | 文件系统权限 | 从本机/挂载盘的另一份仓库克隆 |

```bash
git clone git@github.com:2182977liu-bit/clickhouse-qa-notes.git   # SSH：注意是冒号分隔，不是斜杠
git clone /home/user/repos/demo.git demo-copy                   # 本地路径克隆（默认用硬链接，很快）
git clone --no-hardlinks /home/user/repos/demo.git demo-copy    # 不用硬链接，完整复制对象（更安全）
```

### 11.3 指定分支 / 标签

```bash
git clone -b develop https://github.com/owner/repo.git      # -b = --branch，克隆后直接检出 develop 分支
git clone -b v1.2.0  https://github.com/owner/repo.git      # 也能填标签，结果是 detached HEAD（游离状态）
git clone -b main --single-branch https://github.com/owner/repo.git
#                 └── 只拉这一个分支的历史，其它分支不下载，省时间省空间
```

标签克隆后想继续开发，先落到分支上：

```bash
git switch -c fix-from-v1.2.0    # 基于当前检出的标签创建分支，避免 detached HEAD 丢提交
```

### 11.4 仓库太大：浅克隆与部分克隆

```bash
git clone --depth 1 https://github.com/owner/repo.git
#         └── 只要最近 1 次提交的历史（浅克隆）。代码全有，历史几乎没有，最快

git clone --depth 1 --single-branch -b main https://github.com/owner/repo.git
#         浅克隆 + 单分支 + 指定分支：CI 里最常用的组合

git clone --filter=blob:none https://github.com/owner/repo.git
#         └── 部分克隆：先不下载文件内容（blob），用到哪个文件再按需拉取，保留完整提交历史

git clone --filter=tree:0 https://github.com/owner/repo.git
#         └── 更激进：连目录树也按需拉取（适合超大仓库）
```

浅克隆后续想补历史：

```bash
git fetch --deepen=50      # 再往前补 50 个提交
git fetch --unshallow      # 一次性补全所有历史，转成完整仓库
```

| 方式 | 历史 | 文件内容 | 适合 |
| --- | --- | --- | --- |
| 普通克隆 | 完整 | 全量 | 日常开发 |
| `--depth 1` | 只有最近 1 条 | 全量 | CI、只看最新代码 |
| `--filter=blob:none` | 完整 | 按需拉 | 大仓库、要看历史但磁盘紧张 |
| `--sparse` + sparse-checkout | 完整 | 只检出指定目录 | 单体仓库只关心一个子目录 |

### 11.5 带子模块的仓库

```bash
git clone --recurse-submodules https://github.com/ClickHouse/ClickHouse.git
#         └── 克隆主仓库的同时，把 .gitmodules 里声明的子模块也一并拉下来
#         等价老写法：--recursive

git clone --recurse-submodules -j8 https://github.com/ClickHouse/ClickHouse.git
#                              └── -j8：8 个子模块并行拉取，快很多
```

**已经克隆完才想起子模块**（目录是空的）：

```bash
git submodule update --init --recursive    # 初始化并拉取所有层级的子模块
```

### 11.6 私有仓库怎么认证

**方式一：SSH 密钥（推荐，配一次长期免密）**

```bash
ssh-keygen -t ed25519 -C "you@example.com"   # 生成密钥对：-t 算法，-C 注释（一般填邮箱）
cat ~/.ssh/id_ed25519.pub                    # 打印公钥，把这段内容贴到 GitHub → Settings → SSH keys
ssh -T git@github.com                        # 测试连通，成功会显示 Hi <用户名>!
git clone git@github.com:owner/private-repo.git   # 之后克隆/推送都免密
```

**方式二：HTTPS + 个人访问令牌（PAT）**

```bash
git clone https://github.com/owner/private-repo.git
# 提示 Username 填 GitHub 用户名；Password 处「粘贴 PAT」，不是账号密码

git config --global credential.helper store        # 记住凭据（明文存 ~/.git-credentials，仅自用机器）
git config --global credential.helper 'cache --timeout=3600'   # 只在内存缓存 1 小时，更安全
```

**把令牌写进 URL（不推荐，仅临时脚本用）**

```bash
git clone https://<TOKEN>@github.com/owner/private-repo.git
# 令牌会明文留在 .git/config 和 shell 历史里；用完记得 git remote set-url origin 换回不带令牌的地址
```

### 11.7 只克隆仓库里的某个子目录

```bash
git clone --filter=blob:none --sparse https://github.com/owner/repo.git
#         └── 先不下载文件内容      └── 初始只检出根目录下的文件
cd repo
git sparse-checkout set docs/notes    # 只检出这两个目录，其它目录不出现在工作区
git sparse-checkout list              # 查看当前检出范围
git sparse-checkout disable           # 恢复成完整检出
```

### 11.8 其它常用变体

```bash
git clone -o upstream https://github.com/owner/repo.git   # -o：把远程别名改成 upstream（默认叫 origin）
git clone --no-tags https://github.com/owner/repo.git     # 不拉标签，仓库标签极多时能省不少
git clone --bare https://github.com/owner/repo.git        # 裸仓库：只有 .git 内容，没有工作区（做服务端）
git clone --mirror https://github.com/owner/repo.git      # 镜像：裸仓库 + 完整引用映射（做备份/迁移）
git clone -c core.quotepath=false https://github.com/owner/repo.git   # -c：克隆时顺手写一条仓库级配置
```

克隆完的三条验证：

```bash
cd clickhouse-qa-notes
git remote -v          # 确认远程地址对不对（fetch/push 各一行）
git branch -a          # 看本地与远程分支，确认检出的分支是想要的那个
git log -1 --oneline   # 看最新一条提交，确认内容拉全了
```

### 11.9 克隆相关报错

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `Repository not found` | 地址拼错、仓库是私有的、或没有访问权限 | 核对 owner/repo 拼写；私有库先配 SSH 或 PAT |
| `Permission denied (publickey)` | SSH 公钥没加到平台，或用错了密钥 | `ssh -T git@github.com` 测试；确认公钥已上传 |
| `Support for password authentication was removed` | HTTPS 还在用账号密码 | Password 处改填 PAT |
| `SSL certificate problem` | 企业代理替换了证书 | 配置企业根证书；临时排查可用 `-c http.sslVerify=false`（**不要长期关闭**） |
| `RPC failed; curl 56 / early EOF` | 网络中断、仓库过大 | 改浅克隆 `--depth 1`，或 `git config --global http.postBuffer 524288000` |
| `destination path 'xxx' already exists and is not an empty directory` | 目标目录已存在且非空 | 换个目录名，或先清空该目录 |
| `warning: remote HEAD refers to nonexistent ref` | 远程默认分支被删/改名 | `git branch -a` 看有哪些分支，再 `git switch <分支>` |
| 克隆下来子模块目录是空的 | 没带 `--recurse-submodules` | `git submodule update --init --recursive` |
| 克隆很慢 | 跨境网络 | 用浅克隆 / `--filter=blob:none`；或配置代理 `git config --global http.proxy http://127.0.0.1:端口` |

---

## 十二、怎么分清本地分支与远程分支

### 12.1 先分清三种东西（很多困惑来自把它们混成一个）

| 名称 | 引用路径 | 存在于哪 | 能不能直接提交 | 怎么更新 |
| --- | --- | --- | --- | --- |
| **本地分支** | `refs/heads/main` | 你的 `.git` 里 | ✅ 能，`git commit` 就往上加 | 你自己提交 |
| **远程跟踪分支** | `refs/remotes/origin/main` | **也在你本地**，是远程的只读快照 | ❌ 不能（切过去会 detached HEAD） | `git fetch` / `git pull` 时才刷新 |
| **远程仓库上的分支** | 服务器上的 `refs/heads/main` | GitHub/Gitee 服务器 | ❌ 只能通过 `git push` 间接更新 | 别人 push |

**最容易误解的一点**：`git branch -a` 里看到的 `remotes/origin/xxx` **不是云端的实时状态**，而是「上次 fetch 时云端长什么样」的本地缓存。别人刚推的新分支，你不 fetch 是看不到的。

### 12.2 一眼分辨：看前缀和星号

```bash
git branch          # 只列「本地分支」；当前分支前面有 *
git branch -r       # -r = --remotes，只列「远程跟踪分支」，名字形如 origin/main
git branch -a       # -a = --all，两者都列；远程的带 remotes/ 前缀
```

在本仓库的真实输出：

```
$ git branch
* main                      ← 星号 = 当前所在分支；没有 remotes/ 前缀 = 本地分支

$ git branch -r
  origin/main               ← 带 origin/ = 远程跟踪分支

$ git branch -a
* main
  remotes/origin/main       ← 带 remotes/ 前缀 = 远程侧
```

判断口诀：**名字里有 `remotes/` 或 `origin/` 的就是远程侧，光秃秃一个名字的就是本地分支。**

补充两个符号：`*` 表示当前分支；`+` 表示该分支正在**另一个 worktree** 里被检出。

### 12.3 看「本地分支有没有对应的云端分支」：`-vv`

```bash
git branch -vv      # -vv = 非常详细，显示每条本地分支的「跟踪关系」和最新提交
```

真实输出：

```
* main 0fdc947 [origin/main] docs(13): 补齐「从指定地址克隆指定仓库」整节
                └── 方括号里就是它跟踪的远程分支
```

三种情况：

| 输出样子 | 含义 |
| --- | --- |
| `[origin/main]` | 有对应云端分支，且已同步 |
| `[origin/main: ahead 2, behind 1]` | 本地比远程多 2 个提交、少 1 个提交（该 push 也该 pull） |
| `[origin/feat: gone]` | 跟踪的远程分支**已被删除**，本地还留着 |
| **没有方括号** | 纯本地分支，从没推送过 / 没设跟踪关系 |

### 12.4 当前分支与同步状态

```bash
git status                       # 第一行 On branch main 就是当前本地分支
                                 # 第二行 Your branch is up to date with 'origin/main' 说明跟踪关系
git status -sb                   # 精简版：## main...origin/main（三个点后面是远程分支）
git rev-parse --abbrev-ref HEAD  # 只输出当前分支名，适合写脚本；detached 时输出 HEAD
git branch --show-current        # 同上，更直观（Git 2.22+）；detached 时输出空
```

`git status -sb` 的输出解读：

```
## main...origin/main            ← 本地 main 跟踪 origin/main，已同步
## main...origin/main [ahead 1]  ← 本地领先 1 个提交，需要 push
## feature                       ← 只有本地名、没有 ... 部分 = 没有云端对应分支
## HEAD (no branch)              ← 处于 detached HEAD，不在任何分支上
```

### 12.5 精确列出：用引用路径判断

```bash
git for-each-ref --format='%(refname:short) | %(objectname:short) | upstream=%(upstream:short)' refs/heads refs/remotes
# refs/heads  = 本地分支集合
# refs/remotes = 远程跟踪分支集合
# %(upstream:short) 显示跟踪目标，空 = 没有跟踪关系
```

真实输出：

```
main        | 0fdc947 | upstream=origin/main     ← 本地分支，跟踪 origin/main
origin/main | 0fdc947 | upstream=                ← 远程跟踪分支，它自己不跟踪谁
```

也可以直接看文件：`.git/refs/heads/` 下是本地分支，`.git/refs/remotes/origin/` 下是远程跟踪分支（ packed 后在 `.git/packed-refs` 里）。

### 12.6 想知道「云端此刻真的有哪些分支」

```bash
git ls-remote --heads origin        # 直接问服务器，不依赖本地缓存；输出 <提交ID> refs/heads/<分支名>
git ls-remote --heads origin feature/login   # 查某个分支在云端是否存在：有输出=存在，无输出=不存在
git remote show origin              # 汇总：远程分支、本地分支、跟踪配置、是否过期（需要联网）
```

真实输出：

```
$ git ls-remote --heads origin
0fdc947c2c61683a0cba909440e033811ea0c26b	refs/heads/main
```

**`git branch -r` 与 `git ls-remote` 的区别**：前者读本地缓存（快、可能过期），后者实时联网（准、慢）。排查「同事说推了但我看不到」时用后者。

### 12.7 三种常见场景怎么处理

```bash
# 场景一：远程有 feature，本地没有 —— 拉下来并自动建立跟踪
git fetch origin                 # 先刷新远程跟踪分支
git switch feature               # 本地不存在但远程唯一匹配时，Git 自动创建并跟踪 origin/feature
git switch -c feature origin/feature   # 显式写法：基于远程分支创建本地分支并跟踪

# 场景二：本地有 feature，云端没有 —— 首次推送并建立跟踪
git push -u origin feature       # -u = --set-upstream，推送同时绑定跟踪关系

# 场景三：云端分支已删，本地 git branch -a 还显示 —— 清理过期引用
git fetch --prune                # 拉取时顺手删掉已在远程消失的跟踪分支
git remote prune origin          # 只清理，不拉取
git branch -d feature            # 本地那条也删掉（确认已合并）
```

### 12.8 直接切到远程分支会怎样

```bash
git switch origin/main     # ❌ 错误用法：远程跟踪分支是只读的，会进入 detached HEAD
git switch main            # ✅ 正确：切到本地分支
git switch -c tmp origin/main   # ✅ 想基于远程状态做实验：新建一个本地分支
```

`git branch` 此时会显示 `* (HEAD detached at origin/main)`——**看到 `detached` 就说明你不在任何本地分支上**，此时的提交不属于任何分支，切走后容易丢，赶紧 `git switch -c 新分支名` 落到分支上。

---

## 十三、怎么添加云端分支

### 13.1 核心观念：云端分支是「推」出来的，不是「建」出来的

Git 没有 `git branch --remote` 这种命令。**在云端新增一个分支，唯一常规做法是：本地先有分支（或提交），再 `git push` 上去。** push 的那一刻，云端才出现这个分支。

```
本地 git switch -c feature   →   本地 refs/heads/feature 有了
        │
        │ git push -u origin feature
        ▼
云端 refs/heads/feature 出现  +  本地 refs/remotes/origin/feature 出现  +  跟踪关系建立
```

### 13.2 标准三步（最常用）

```bash
git switch -c feature/login          # ① 本地创建并切换到新分支（-c = create）
                                     #    此时云端还没有它，git branch -r 看不到
git push -u origin feature/login     # ② 推送并建立跟踪关系
                                     #    -u = --set-upstream；origin 是远程别名；最后是分支名
git branch -vv                       # ③ 验证：应显示 [origin/feature/login]
```

第 ② 步执行后，Git 会输出类似 `* [new branch] feature/login -> feature/login`——**`[new branch]` 就是「云端新增成功」的标志**。

之后再推只需 `git push`（因为 `-u` 已经绑定了跟踪关系）。

### 13.3 已有本地分支，只是没推过

```bash
git branch                           # 确认本地分支名，比如 feature/login
git push -u origin feature/login     # 直接推，云端即刻新增
```

省事写法（Git 2.37+）：

```bash
git config --global push.autoSetupRemote true   # 开启后，首次 git push 会自动建云端分支并设跟踪
git push                                        # 不用再写 -u origin <分支名>
```

### 13.4 云端想用不同的名字：refspec `本地:远程`

```bash
git push -u origin feature/login:feat/login-v2
#                  └── 本地分支名  └── 云端要创建的分支名（两者可以不同）
```

`冒号前 = 源（本地），冒号后 = 目标（云端）`。这是 push 的通用语法，下面几种玩法都基于它。

### 13.5 不建本地分支，直接凭空造一个云端分支

```bash
git push origin main:refs/heads/release-1.0
#               └── 把本地 main 的内容，推成云端一个叫 release-1.0 的新分支
#               refs/heads/ 前缀写全，明确表示「创建分支」而不是标签

git push origin HEAD:refs/heads/backup-today
#               └── HEAD = 当前所在提交，用它建一个云端备份分支（本地不必新建分支）

git push origin 0fdc947:refs/heads/hotfix-base
#               └── 用「某个具体提交 ID」建云端分支，常用于从历史某点拉修复分支

git push origin refs/tags/v1.0.0:refs/heads/release-1.0
#               └── 用「标签」建云端分支
```

这类推送**不会**自动建立本地跟踪关系，本地也不会多出分支；需要的话再：

```bash
git fetch origin                     # 刷新远程跟踪分支
git switch release-1.0               # 本地不存在但远程唯一匹配 → 自动创建并跟踪
```

### 13.6 基于云端最新状态建分支（推荐先 fetch）

```bash
git fetch origin                          # 先把远程状态拉到本地缓存
git switch -c hotfix origin/main          # 基于「远程 main」创建本地分支，避免带上本地未推的提交
git push -u origin hotfix                 # 推上去，云端新增 hotfix
```

对比：`git switch -c hotfix`（不写起点）是基于**当前本地 HEAD**，可能包含你本地还没推的提交——想要「干净的从主干拉分支」，就显式写 `origin/main`。

### 13.7 建一个与现有历史无关的云端分支（孤儿分支）

```bash
git switch --orphan gh-pages     # --orphan：新建「无父提交」的分支，工作区文件保留但历史清空
git rm -rf .                     # 清掉暂存区里的旧文件（按需，小心执行）
# ... 放入新内容 ...
git add -A
git commit -m "chore: 初始化文档站点分支"
git push -u origin gh-pages      # 云端出现一个独立历史的分支
```

典型用途：`gh-pages` 文档站点、完全独立的资料分支。

### 13.8 在网页端建，再拉到本地

GitHub / Gitee 网页上：仓库首页左上角分支下拉框 → 输入新分支名 → 点 “Create branch: xxx from main”。

然后本地：

```bash
git fetch origin                 # 不 fetch 的话本地看不到网页上新建的分支
git switch feature-from-web      # 自动创建本地分支并跟踪
```

### 13.9 验证与善后

```bash
git ls-remote --heads origin              # 实时问服务器：新分支到底有没有
git branch -vv                            # 本地跟踪关系是否建立
git branch -r                             # 本地缓存里的远程分支（fetch 后才有）

git push origin --delete feature/login    # 删除云端分支（等价写法：git push origin :feature/login）
git branch -d feature/login               # 再删本地分支（-d 安全删除，未合并会拒绝）
```

### 13.10 添加云端分支的报错对照

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `src refspec feature does not match any` | 本地根本没有这个分支（名字拼错），或仓库还没有任何提交 | `git branch` 核对名字；新仓库先 `git commit` 一次 |
| `The current branch has no upstream branch` | 首次推送没指定远程与分支 | `git push -u origin <分支名>` |
| `! [rejected] ... (fetch first / non-fast-forward)` | 云端已存在同名分支且历史分叉 | 先 `git pull` 合并；确认可覆盖时用 `--force-with-lease` |
| `protected branch hook declined`（GH006） | 目标是受保护分支（如 main） | 改建普通分支后发 PR，或让管理员放行 |
| `remote: Permission ... denied` / 403 | 对该仓库没有写权限 | 确认账号权限；fork 后推到自己的 fork |
| `fatal: 'origin' does not appear to be a git repository` | 没有名为 origin 的远程 | `git remote -v` 查看，必要时 `git remote add origin <URL>` |
| 推上去了但 `git branch -r` 看不到 | 只推送不刷新缓存的边界情况 | `git fetch origin` 后再看；或 `git ls-remote --heads origin` |
| `error: --set-upstream requires ...` | `-u` 后面缺远程或分支名 | 写全 `git push -u origin <分支名>` |

---

## 十四、把改好的代码提交到指定仓库的指定分支（带说明）

### 14.1 先回答三个问题，流程就确定了

| 问题 | 怎么查 | 影响 |
| --- | --- | --- |
| 目标仓库是不是当前的 `origin`？ | `git remote -v` | 不是 → 见 14.5，加远程或直接推 URL |
| 目标分支存不存在？ | `git branch -a` / `git ls-remote --heads origin` | 不存在 → 见 14.3，先建再 `-u` 推 |
| 我的改动现在在哪个分支上？ | `git status` 第一行 | 不在目标分支 → 见 14.4，先搬运改动 |

三个都「对得上」时，就是下面的标准流程。

### 14.2 标准流程（目标仓库=origin，目标分支已存在）

```bash
# ① 确认现状：改了哪些文件、当前在哪个分支
git status

# ② 确认目标仓库地址没错（fetch/push 两行都看一下）
git remote -v

# ③ 切到目标分支（已经在这个分支上就跳过这步）
git switch feature/login

# ④ 先同步远程，避免推送时被拒（二选一）
git pull --rebase          # 把本地提交垫到远程之后，历史线性（推荐）
git pull                   # 或者普通合并式拉取

# ⑤ 暂存改动
git add src/main.cpp src/util.cpp    # 精确添加：只提交这几个文件（推荐，避免误提交）
git add -A                           # 或全部添加：新增/修改/删除都进暂存区

# ⑥ 复核「即将提交的内容」，这一步能挡住 90% 的误提交
git diff --staged

# ⑦ 提交并写说明（单行）
git commit -m "fix: 修正分区裁剪的边界条件"

#    或者写多行说明：不带 -m，进 Vim（i → 标题 → 空行 → 正文 → Esc → :wq，详见第四节）
git commit

# ⑧ 推送到「指定仓库的指定分支」
git push origin feature/login
#        └── 远程别名  └── 分支名；建立过跟踪关系后可简写为 git push

# ⑨ 验证
git log -1 --pretty=full       # 看提交说明是否完整（标题+正文）
git status -sb                 # 应显示 ## feature/login...origin/feature/login 且无 ahead
git ls-remote --heads origin feature/login   # 实时确认云端该分支已指向新提交
```

**记住顺序**：`status → add → diff --staged → commit → push`。提交（commit）只写进**本地**仓库，推送（push）才上云端——这是两步，不是一步。

### 14.3 目标分支还不存在

```bash
git switch -c feature/login          # 基于当前 HEAD 建本地分支
# 想从干净的主干拉分支就先 fetch，再显式指定起点：
git fetch origin
git switch -c feature/login origin/main

git add -A
git commit -m "feat: 新增登录接口"
git push -u origin feature/login     # -u 首次推送并建立跟踪，输出里会有 [new branch]
```

详见第十三节。

### 14.4 改动在别的分支上（最常见的错位）

**情况一：还没 commit，只是文件改了**

```bash
git stash push -m "登录改动"    # 把改动收起来，工作区变干净
git switch feature/login        # 切到目标分支
git stash pop                   # 把改动放回来
git add -A
git commit -m "feat: 新增登录接口"
git push origin feature/login
```

改动不多且无冲突时，也可以直接 `git switch feature/login`——Git 会把未提交的改动一起带过去；带不过去会报错，这时再用 stash。

**情况二：已经 commit 到了错误的分支（比如提在 main 上了）**

```bash
git log -1 --oneline            # 记下那条提交的 ID，比如 a1b2c3d
git switch feature/login        # 切到正确的目标分支
git cherry-pick a1b2c3d         # 把那条提交「摘」过来
git push origin feature/login

# 善后：把 main 上那条误提交撤掉（确认 main 没有别人的新提交、且该提交未推送过）
git switch main
git reset --hard HEAD~1         # ⚠️ 危险操作：会丢弃工作区改动，执行前先 git status 确认干净
```

如果误提交**已经推到云端 main**，不要用 reset 改历史，改用 `git revert a1b2c3d` 生成一条反向提交再推。

### 14.5 目标是「另一个仓库」，不是当前 origin

```bash
# 方式一：加一个远程别名（长期往这个仓库推时用）
git remote add target https://github.com/owner/other-repo.git   # target 是自定义别名
git push target feature/login:main
#               └── 本地分支    └── 目标仓库的分支名（可以不同名）

# 方式二：临时推一次，不留远程配置
git push https://github.com/owner/other-repo.git HEAD:refs/heads/feature/login
#        └── 直接写仓库地址                        └── HEAD=当前提交，推成目标仓库的该分支

git remote -v                   # 确认远程配置
git remote remove target        # 用完删掉临时远程
```

fork 工作流同理：`origin` 指向自己的 fork，`upstream` 指向原仓库；**推到 origin，再在网页上向 upstream 发 PR**。

### 14.6 说明怎么写（三种任选）

```bash
# ① 单行：够用的日常提交
git commit -m "fix: 修正登录超时未重试的问题"

# ② 多行免编辑器：每个 -m 是一个段落
git commit -m "fix: 修正登录超时未重试的问题" \
           -m "超时后直接抛错，未走重试分支，导致弱网下登录失败率升高。" \
           -m "改为最多重试 3 次，间隔 200ms；补充单元测试覆盖超时路径。"

# ③ 多行 Vim：git commit 不带 -m，i → 标题 → 空行 → 正文 → Esc → :wq
git commit
```

推荐格式：

```
fix: 一句话标题（50 字符内）
                                  ← 空一行
为什么改 / 怎么改的 / 影响范围（每行 72 字符内）

Closes #123
```

### 14.7 推送被拒怎么办

```bash
git pull --rebase origin feature/login   # 云端有别人的新提交：先把本地提交垫到后面
# 若有冲突：手工解决 → git add <文件> → git rebase --continue
git push origin feature/login            # 再推

git push --force-with-lease              # 仅在「确认要覆盖、且分支只有自己用」时使用
                                         # 比 --force 安全：远程被别人改过就拒绝
```

推到受保护分支（如 main）被拒时，正确做法是**推到一个新分支再发 PR**，而不是想办法绕过保护。

### 14.8 新建的文件必须显式 `git add`（最容易漏的一步）

**核心规则**：新建的文件是 **untracked（未跟踪）**，Git 默认不管它；`git commit -am` 的 `-a` **只会自动暂存「已跟踪文件」的修改，绝不会带上新文件**。

```bash
git status
# 输出里会分成三段，看清楚新文件在哪一段：
#   Changes to be committed:      ← 已暂存，会被提交
#   Changes not staged for commit:← 已跟踪文件改了但没暂存
#   Untracked files:              ← 新建的文件在这里，不 add 就永远提交不上去
```

正确做法：

```bash
git add src/new_module.cpp include/new_module.h   # ① 精确添加新文件（推荐）
git add -A                                        # ② 或全仓库添加：新增+修改+删除一起进暂存区
git add .                                         # ③ 添加当前目录及子目录下的所有变更

git status                                        # ④ 复核：新文件应出现在 "Changes to be committed"
                                                  #    并标记为 new file: xxx
git diff --staged --stat                          # ⑤ 看清单：新文件会显示为新增行数

git commit -m "feat: 新增 xxx 模块"                # ⑥ 提交
git push origin feature/login                     # ⑦ 推送
```

四种写法的区别：

| 命令 | 新文件 | 已跟踪文件的修改 | 删除 | 范围 |
| --- | --- | --- | --- | --- |
| `git add <文件>` | ✅ | ✅ | ✅ | 指定路径 |
| `git add .` | ✅ | ✅ | ✅ | 当前目录及子目录 |
| `git add -A` | ✅ | ✅ | ✅ | **整个仓库**（不受当前目录影响） |
| `git add -u` | ❌ | ✅ | ✅ | 只处理已跟踪文件 |
| `git commit -am` | **❌** | ✅ | ✅ | 只处理已跟踪文件 |

**这就是「我明明 commit 了，云端却没有新文件」的唯一常见原因。**

### 14.9 新文件的三个特殊情况

**① 新文件被 `.gitignore` 挡住了**

```bash
git status --ignored              # 连被忽略的文件一起列出来，看它是不是在 Ignored files 段
git check-ignore -v src/new.cpp   # 查是被哪条规则、哪个 .gitignore 文件的第几行忽略的
git add -f src/new.cpp            # 确认要提交时强制添加（-f = --force）；更好的做法是改 .gitignore
```

**② 新建的是空目录**

Git **只跟踪文件，不跟踪目录**。空目录无论怎么 `git add` 都提交不上去。惯例是放一个占位文件：

```bash
touch logs/.gitkeep               # 建一个空占位文件（名字随意，.gitkeep 是约定俗成）
git add logs/.gitkeep
git commit -m "chore: 保留 logs 目录"
```

**③ 误加了不想提交的文件**

```bash
git restore --staged build/output.o   # 移出暂存区，文件本身还在（Git 2.23+）
git rm --cached config.local.yaml     # 已跟踪的文件：从版本控制移除但保留本地文件
```

顺带提醒：新建的大文件（模型、数据集、编译产物）不要提交进 Git，历史里删不干净、仓库会永久变大——用 `.gitignore` 挡掉或走 LFS。

### 14.10 一条龙速记

```bash
git status && git remote -v          # 看清现状（新文件在 Untracked files 段）
git switch <目标分支>                 # 站对分支
git pull --rebase                    # 先同步
git add -A && git diff --staged      # 暂存并复核（-A 才会带上新建文件，-am 不会）
git commit                           # 写说明（Vim 多行）
git push origin <目标分支>            # 上云
git log -1 --pretty=full             # 验收
git show --stat HEAD                 # 确认新文件确实在这次提交里（应出现 new file mode）
```

---

## 全命令速查表

| 场景 | 命令 |
| --- | --- |
| **克隆仓库** | `git clone <地址> [目录名]` |
| 克隆指定分支 | `git clone -b <分支> <地址>` |
| 大仓库快速克隆 | `git clone --depth 1 --single-branch -b main <地址>` |
| 带子模块克隆 | `git clone --recurse-submodules -j8 <地址>` |
| 只要某个子目录 | `git clone --filter=blob:none --sparse <地址>` + `git sparse-checkout set <目录>` |
| **看本地分支** | `git branch`（`*` = 当前） |
| **看远程分支** | `git branch -r`（带 `origin/` 前缀） |
| 看全部 | `git branch -a`（带 `remotes/` 的是远程侧） |
| 看跟踪关系与领先落后 | `git branch -vv` |
| 实时查云端分支 | `git ls-remote --heads origin` |
| 清理已删的远程引用 | `git fetch --prune` |
| **新增云端分支** | `git switch -c <名>` → `git push -u origin <名>` |
| 云端用别的名字 | `git push -u origin 本地名:云端名` |
| 不建本地分支直接造云端分支 | `git push origin HEAD:refs/heads/<新分支>` |
| 基于远程主干拉分支 | `git fetch` → `git switch -c <名> origin/main` → `git push -u origin <名>` |
| 删除云端分支 | `git push origin --delete <名>` |
| **提交到指定仓库指定分支** | `git switch <分支>` → `git pull --rebase` → `git add -A` → `git commit` → `git push origin <分支>` |
| **提交新建文件** | `git add <新文件>` 或 `git add -A`（`-am` 不会带新文件） |
| 查新文件为何加不进来 | `git status --ignored` / `git check-ignore -v <文件>` |
| 推到另一个仓库 | `git remote add target <URL>` → `git push target 本地分支:目标分支` |
| 改动搬去别的分支（未提交） | `git stash push` → `git switch <分支>` → `git stash pop` |
| 改动搬去别的分支（已提交） | `git switch <分支>` → `git cherry-pick <提交ID>` |
| 配置身份 | `git config --global user.name/user.email` |
| 设编辑器为 Vim | `git config --global core.editor "vim"` |
| 看状态 | `git status` |
| 暂存 | `git add <file>` / `git add -A` |
| 看即将提交的内容 | `git diff --staged` |
| 单行提交 | `git commit -m "type: subject"` |
| **多行提交（Vim）** | `git commit` → `i` → 标题 → 空行 → 正文 → `Esc` → `:wq` |
| 多行提交（免编辑器） | `git commit -m "标题" -m "正文段1" -m "正文段2"` |
| 从文件读说明 | `git commit -F msg.txt` |
| 改上次说明 | `git commit --amend` |
| 建并切分支 | `git switch -c feature/x` |
| 切分支 | `git switch main` |
| 合并 | `git merge feature/x` |
| 删分支 | `git branch -d feature/x` |
| 同步 | `git fetch` → `git merge origin/main`，或 `git pull` |
| 首次推送 | `git push -u origin main` |
| 取消暂存 | `git restore --staged <file>` |
| 撤销提交保留改动 | `git reset --soft HEAD~1` |
| 撤销已推送的提交 | `git revert <id>` |
| 临时存现场 | `git stash push -m "..."` / `git stash pop` |

## 易错点 / 报错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `Please tell me who you are` | 没配 user.name / user.email | 配好这两项再提交 |
| 打开的不是 Vim 而是 nano | `GIT_EDITOR`/`EDITOR` 环境变量覆盖了配置 | `echo $GIT_EDITOR $EDITOR`，清掉或改 `core.editor` |
| Vim 里打字光标乱跳、字符被吞 | 还在普通模式 | 先按 `i` 进入插入模式 |
| 退不出 Vim | 在插入模式直接输 `:wq` | 先 `Esc`，再 `:wq` 回车 |
| `Aborting commit due to empty commit message` | 说明为空或全是 `#` 注释行 | 重新 `git commit` 写上内容 |
| 正文被当成标题的一部分 | 标题与正文之间没空行 | 第一行后空一行再写正文 |
| `! [rejected] ... (fetch first)` | 远程有你本地没有的提交 | 先 `git pull`（或 fetch + merge）再 push |
| `HEAD detached at ...` | 直接 checkout 了某个提交/标签，不在分支上 | `git switch -c 新分支名` 把改动落到分支上 |
| `refusing to merge unrelated histories` | 两个仓库没有共同祖先（如本地 init 后又关联远程） | 确认内容后 `git pull --allow-unrelated-histories` |
| `--amend` 后推不上去 | amend 改写了提交 ID，与远程分叉 | 未共享分支用 `git push --force-with-lease`；已共享改用 `revert` |
| 中文文件名显示成八进制 | `core.quotepath` 默认开启 | `git config --global core.quotepath false` |
| `.gitignore` 不生效 | 文件已被跟踪 | `git rm --cached <file>` 后再提交 |
| 同事推的分支我 `git branch -a` 看不到 | 远程跟踪分支是本地缓存，没刷新 | `git fetch origin`；要实时确认用 `git ls-remote --heads origin` |
| `git branch -vv` 显示 `[origin/x: gone]` | 云端分支已被删除 | `git fetch --prune` 清理引用，再决定是否删本地分支 |
| 切分支后提交「不见了」 | 切到了 `origin/x`，处于 detached HEAD | `git switch -c 新分支名` 把提交落到分支上 |
| commit 完了云端却没变化 | commit 只写本地，还没 push | `git push origin <分支>`；`git status -sb` 看是否 ahead |
| 提交到了错误的分支 | 提交前没切分支 | 未推送用 `cherry-pick` 搬走 + 原分支 `reset`；已推送用 `revert` |
| `git switch` 报「local changes would be overwritten」 | 未提交改动与目标分支冲突 | `git stash push` → 切分支 → `git stash pop` |
| **提交后云端没有新建的文件** | 新文件是 untracked，`-am` 不会带上 | `git add <新文件>` 或 `git add -A` 后重新提交 |
| 新文件 `git add` 了却没进暂存区 | 被 `.gitignore` 忽略 | `git check-ignore -v <文件>` 定位规则；改规则或 `git add -f` |
| 新建的空目录推不上去 | Git 只跟踪文件不跟踪目录 | 目录里放一个 `.gitkeep` 占位文件 |

## 动手顺序

1. 新建练习仓库：`git init demo && cd demo`，配好 `user.name` / `user.email` / `core.editor`。
2. 建一个文件、`git add`、然后 **`git commit` 不带 `-m`**，用 `i` → 标题 → 空行 → 两行正文 → `Esc` → `:wq` 走一遍。
3. `git log -1 --pretty=full` 确认多行说明完整保存；`git log --oneline` 确认只显示标题。
4. 再用多个 `-m` 提交一次，对比两种方式的结果是否一致。
5. `git switch -c feature/x` 改点东西提交，`git switch main` 后 `git merge feature/x`，用 `git log --oneline --graph` 看合并痕迹。
6. 故意制造一次冲突（两个分支改同一行），走一遍「status → 手工改 → add → commit」。
7. 换个目录练克隆：`git clone --depth 1 -b main <你的仓库地址> demo-clone`，再用 `git remote -v` / `git branch -a` / `git log -1` 三条验证。
8. 在克隆出来的仓库里依次跑 `git branch`、`git branch -r`、`git branch -a`、`git branch -vv`，对照前缀和方括号，认清哪些是本地、哪些是远程缓存。
9. 练一次新增云端分支：`git switch -c test-branch` → `git push -u origin test-branch`，看输出里的 `[new branch]`，再用 `git ls-remote --heads origin` 确认，最后 `git push origin --delete test-branch` 删掉。
10. 专门验一次新文件：新建一个文件后先试 `git commit -am "test"`（会发现它没被提交），再 `git add <新文件>` 重新提交，用 `git show --stat HEAD` 对比两次结果。

## 来源

- Git 官方文档 `git clone`（`-b` / `--depth` / `--filter` / `--sparse` / `--recurse-submodules`）：<https://git-scm.com/docs/git-clone>
- `git sparse-checkout`：<https://git-scm.com/docs/git-sparse-checkout>
- `git branch`（`-r` / `-a` / `-vv` / `--show-current`）：<https://git-scm.com/docs/git-branch>
- `git ls-remote`（实时查询远程引用）：<https://git-scm.com/docs/git-ls-remote>
- `git push`（refspec `源:目标`、`-u`、`--delete`、`--force-with-lease`）：<https://git-scm.com/docs/git-push>
- Git 官方文档 `git commit`（`-m` / `-F` / `--amend` / 编辑器选择）：<https://git-scm.com/docs/git-commit>
- `git config`（`core.editor`、`commit.template`）：<https://git-scm.com/docs/git-config>
- `git switch` / `git restore`（Git 2.23 引入）：<https://git-scm.com/docs/git-switch>、<https://git-scm.com/docs/git-restore>
- `git reset` / `git revert`：<https://git-scm.com/docs/git-reset>、<https://git-scm.com/docs/git-revert>
- 提交信息格式约定（标题 50 / 正文 72、空行分段）：Git 项目 `Documentation/SubmittingPatches` 与 Conventional Commits 规范
