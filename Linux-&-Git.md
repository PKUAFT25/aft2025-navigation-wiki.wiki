Linux是无数程序员打造的标准开发生态，绝大多数专业的工具链到服务器都基于此

Git是团队协作/代码版本管理的标准工具，一个小项目就能上手，而一场算子比赛就是不二之选

对于使用 Win 的同学，强烈建议装一下 [wsl](https://learn.microsoft.com/en-us/windows/wsl/install)（Linux 子系统）；对于 Mac 同学，由于底层类似，所有指令几乎都能照搬，或者借助 [brew](https://brew.sh/) 安装

参考入门文档：

* [[清华科协2025暑培](https://summer25.net9.org/basic/index_basic/)](https://summer25.net9.org/basic/index_basic/)
* [[中科大Linux用户协会 Linux101](https://101.lug.ustc.edu.cn/)](https://101.lug.ustc.edu.cn/)

以下速查来自 acwing

## 1. 常用文件管理命令

1.  `ctrl c`: 取消命令，并且换行
2.  `ctrl u`: 清空本行命令
3.  `tab` 键：可以补全命令和文件名，如果补全不了快速按两下 `tab` 键，可以显示备选选项
4.  `ls`: 列出当前目录下所有文件，蓝色的是文件夹，白色的是普通文件，绿色的是可执行文件
5.  `pwd`: 显示当前路径
6.  `cd XXX`: 进入 `XXX` 目录下, `cd ..` 返回上层目录
7.  `cp XXX YYY`: 将 `XXX` 文件复制成 `YYY`，`XXX` 和 `YYY` 可以是一个路径，比如 `../dir_c/a.txt`，表示上层目录下的 `dir_c` 文件夹下的文件 `a.txt`
8.  `mkdir XXX`: 创建目录 `XXX`
9.  `rm XXX`: 删除普通文件; `rm XXX -r`: 删除文件夹
10.  `mv XXX YYY`: 将 `XXX` 文件移动到 `YYY`，和 `cp` 命令一样，`XXX` 和 `YYY` 可以是一个路径；重命名也是用这个命令
11.  `touch XXX`: 创建一个文件
12.  `cat XXX`: 展示文件 `XXX` 中的内容
13.  **复制文本**
     *   Windows/Linux 下：`Ctrl + insert`
     *   Mac 下：`command + c`
14.  **粘贴文本**
     *   Windows/Linux 下：`Shift + insert`
     *   Mac 下：`command + v`

## 2. tmux

### 功能

*   分屏。
*   允许断开 Terminal 连接后，继续运行进程（跑长时间的训练 `tmux + nohup` 稳）。

### 结构

一个 `tmux` 可以包含多个 `session`，一个 `session` 可以包含多个 `window`，一个 `window` 可以包含多个 `pane`。

**实例：**

```
tmux:
    session 0:
        window 0:
            pane 0
            pane 1
            pane 2
            ...
        window 1
        window 2
        ...
    session 1
    session 2
    ...
```

### 操作

1.  `tmux`：新建一个 session，其中包含一个 window，window 中包含一个 pane，pane 里打开了一个 shell 对话框。
2.  按下 **Ctrl + a** 后松开手指，然后按 `%`：将当前 pane 左右平分成两个 pane。
3.  按下 **Ctrl + a** 后松开手指，然后按 `"`（注意是双引号）：将当前 pane 上下平分成两个 pane。
4.  `Ctrl + d`：关闭当前 pane；如果当前 window 的所有 pane 均已关闭，则自动关闭 window；如果当前 session 的所有 window 均已关闭，则自动关闭 session。
5.  鼠标点击可以选 pane。
6.  按下 **Ctrl + a** 后松开手指，然后按 **方向键**：选择相邻的 pane。
7.  鼠标拖动 pane 之间的分割线，可以调整分割线的位置。
8.  按住 **Ctrl + a** 的同时按 **方向键**，可以调整 pane 之间分割线的位置。
9.  按下 **Ctrl + a** 后松开手指，然后按 `z`：将当前 pane 全屏/取消全屏。
10.  按下 **Ctrl + a** 后松开手指，然后按 `d`：挂起当前 session。
11.  `tmux a`：打开之前挂起的 session。
12.  按下 **Ctrl + a** 后松开手指，然后按 `s`：选择其它 session。
     *   **方向键 - 上**：选择上一项 session/window/pane
     *   **方向键 - 下**：选择下一项 session/window/pane
     *   **方向键 - 右**：展开当前项 session/window
     *   **方向键 - 左**：闭合当前项 session/window
13.  按下 **Ctrl + a** 后松开手指，然后按 `c`：在当前 session 中创建一个新的 window。
14.  按下 **Ctrl + a** 后松开手指，然后按 `w`：选择其他 window，操作方法与 (12) 完全相同。
15.  按下 **Ctrl + a** 后松开手指，然后按 `PageUp`：翻阅当前 pane 内的内容。
16.  **鼠标滚轮**：翻阅当前 pane 内的内容。
17.  在 tmux 中选中文本时，需要按住 `shift` 键。（仅支持 Windows 和 Linux，不支持 Mac，不过该操作并不是必须的，因此影响不大）
18.  **tmux 中复制/粘贴文本的通用方式：**
     1.  按下 **Ctrl + a** 后松开手指，然后按 `[`
     2.  用鼠标选中文本，被选中的文本会被自动复制到 tmux 的剪贴板
     3.  按下 **Ctrl + a** 后松开手指，然后按 `]`，会将剪贴板中的内容粘贴到光标处

>这两个我用的比较多：
>
>`tmux new -s train`
>
>`tmux attach -t train`

## 3. vim

### 功能

*   命令行模式下的文本编辑器。
*   根据文件扩展名自动判别编程语言。支持代码缩进、代码高亮等功能。
*   **使用方式：** `vim filename`
    *   如果已有该文件，则打开它。
    *   如果没有该文件，则打开个一个新的文件，并命名为 `filename`

### 模式

1.  **一般命令模式**
    *   默认模式。命令输入方式：类似于打游戏放技能，按不同字符，即可进行不同操作。可以复制、粘贴、删除文本等。
2.  **编辑模式**
    *   在一般命令模式里按下 `i`，会进入编辑模式。
    *   按下 `ESC` 会退出编辑模式，返回到一般命令模式。
3.  **命令行模式**
    *   在一般命令模式里按下 `:`, `/`, `?` 三个字母中的任意一个，会进入命令行模式。命令行在最下面。
    *   可以查找、替换、保存、退出、配置编辑器等。

### 操作

1.  `i`：进入编辑模式
2.  `ESC`：进入一般命令模式
3.  `h` 或 **左箭头键**：光标向左移动一个字符
4.  `j` 或 **向下箭头**：光标向下移动一个字符
5.  `k` 或 **向上箭头**：光标向上移动一个字符
6.  `l` 或 **向右箭头**：光标向右移动一个字符
7.  `n<Space>`：`n` 表示数字，按下数字后再按空格，光标会向右移动这一行的 `n` 个字符
8.  `0` 或 功能键 `[Home]`：光标移动到本行开头
9.  `$` 或 功能键 `[End]`：光标移动到本行末尾
10.  `G`：光标移动到最后一行
11.  `:n` 或 `nG`：`n` 为数字，光标移动到第 `n` 行
12.  `gg`：光标移动到第一行，相当于 `1G`
13.  `n<Enter>`：`n` 为数字，光标向下移动 `n` 行
14.  `/word`：向光标之下寻找第一个值为 `word` 的字符串。
15.  `?word`：向光标之上寻找第一个值为 `word` 的字符串。
16.  `n`：重复前一个查找操作
17.  `N`：反向重复前一个查找操作
18.  `:n1,n2s/word1/word2/g`：`n1` 与 `n2` 为数字，在第 `n1` 行与 `n2` 行之间寻找 `word1` 这个字符串，并将该字符串替换为 `word2`
19.  `:%s/word1/word2/g` (或 `:1,$s/word1/word2/g`)：将全文的 `word1` 替换为 `word2`
20.  `:%s/word1/word2/gc` (或 `:1,$s/word1/word2/gc`)：将全文的 `word1` 替换为 `word2`，且在替换前要求用户确认。
21.  `v`：选中文本
22.  `d`：删除选中的文本
23.  `dd`: 删除当前行
24.  `y`：复制选中的文本
25.  `yy`: 复制当前行
26.  `p`: 将复制的数据在光标的下一行/下一个位置粘贴
27.  `u`：撤销
28.  `Ctrl + r`：取消撤销
29.  大于号 `>`：将选中的文本整体向右缩进一次
30.  小于号 `<`：将选中的文本整体向左缩进一次
31.  `:w` 保存
32.  `:w!` 强制保存
33.  `:q` 退出
34.  `:q!` 强制退出
35.  `:wq` 保存并退出
36.  `:set paste` 设置成粘贴模式，取消代码自动缩进
37.  `:set nopaste` 取消粘贴模式，开启代码自动缩进
38.  `:set nu` 显示行号
39.  `:set nonu` 隐藏行号
40.  `gg=G`：将全文代码格式化
41.  `:noh` 关闭查找关键词高亮
42.  `Ctrl + q`：当 vim 卡死时，可以取消当前正在执行的命令

### 异常处理

每次用 vim 编辑文件时，会自动创建一个 `.filename.swp` 的临时文件。
如果打开某个文件时，该文件的 `swp` 文件已存在，则会报错。此时解决办法有两种：

1.  找到正在打开该文件的程序，并退出
2.  直接删掉该 `swp` 文件即可

## 4. ssh

### 基本用法

**远程登录服务器：**

```bash
ssh user@hostname
```

*   `user`: 用户名
*   `hostname`: IP 地址或域名

第一次登录时会提示：

```
The authenticity of host '123.57.47.211 (123.57.47.211)' can't be established.
ECDSA key fingerprint is SHA256:iy237yysfCe013/l+kpDGfEG9xxHxm0dnxnAbJTPpG8.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

输入 `yes`，然后回车即可。这样会将该服务器的信息记录在 `~/.ssh/known_hosts` 文件中。然后输入密码即可登录到远程服务器中。

默认登录端口号为 `22`。如果想登录某一特定端口：

```bash
ssh user@hostname -p 22
```

### 配置文件

创建文件 `~/.ssh/config`。然后在文件中输入：

```config
Host myserver1
    HostName IP地址或域名
    User 用户名

Host myserver2
    HostName IP地址或域名
    User 用户名
```

之后再使用服务器时，可以直接使用别名 `myserver1`、`myserver2`。

### 密钥登录

**创建密钥：**

```bash
ssh-keygen
```

然后一直回车即可。

执行结束后，`~/.ssh/` 目录下会多两个文件：

*   `id_rsa`：私钥
*   `id_rsa.pub`：公钥

之后想免密码登录哪个服务器，就将公钥传给哪个服务器即可。

例如，想免密登录 `myserver` 服务器。则将公钥中的内容，复制到 `myserver` 中的 `~/.ssh/authorized_keys` 文件里即可。

也可以使用如下命令一键添加公钥：

```bash
ssh-copy-id myserver
```

### 执行命令

**命令格式：**

```bash
ssh user@hostname command
```

**例如：**

```bash
ssh user@hostname ls -a
```

或者（单引号中的 `$i` 可以求值）：

```bash
ssh myserver 'for ((i = 0; i < 10; i ++ )) do echo $i; done'
```

或者（双引号中的 `$i` 不可以求值）：

```bash
ssh myserver "for ((i = 0; i < 10; i ++ )) do echo $i; done"
```

## 5. scp

### 基本用法

**命令格式：**

```bash
scp source destination
```

将 `source` 路径下的文件复制到 `destination` 中

**一次复制多个文件：**

```bash
scp source1 source2 destination
```

**复制文件夹：**

1. 将本地家目录中的 `tmp` 文件夹复制到 `myserver` 服务器中的 `/home/acs/` 目录下。

    ```bash
    scp -r ~/tmp myserver:/home/acs/
    ```

2. 将本地家目录中的 `tmp` 文件夹复制到 `myserver` 服务器中的 `~/homework/` 目录下。

    ```bash
    scp -r ~/tmp myserver:homework/
    ```

3. 将 `myserver` 服务器中的 `~/homework/` 文件夹复制到本地的当前路径下。

    ```bash
    scp -r myserver:homework .
    ```

**指定服务器的端口号：**

```bash
scp -P 22 source1 source2 destination
```

> **注意：** `scp` 的 `-r` `-P` 等参数尽量加在 `source` 和 `destination` 之前。

### 使用 scp 配置其他服务器的 vim 和 tmux

```bash
scp ~/.vimrc ~/.tmux.conf myserver:
```

## 6. git

### git 基本概念

*   **工作区**：仓库的目录。工作区是独立于各个分支的。
*   **暂存区**：数据暂时存放的区域，类似于工作区写入版本库前的缓存区。暂存区是独立于各个分支的。
*   **版本库**：存放所有已经提交到本地仓库的代码版本
*   **版本结构**：树结构，树中每个节点代表一个代码版本。

### git 常用命令

1.  `git config --global user.name xxx`：设置全局用户名，信息记录在 `~/.gitconfig` 文件中
2.  `git config --global user.email xxx@xxx.com`：设置全局邮箱地址，信息记录在 `~/.gitconfig` 文件中
3.  `git init`：将当前目录配置成 git 仓库，信息记录在隐藏的 `.git` 文件夹中
4.  `git add XX`：将 `XX` 文件添加到暂存区
5.  `git add .`：将所有待加入暂存区的文件加入暂存区
6.  `git rm --cached XX`：将文件从仓库索引目录中删掉
7.  `git commit -m "给自己看的备注信息"`：将暂存区的内容提交到当前分支
8.  `git status`：查看仓库状态
9.  `git diff XX`：查看 `XX` 文件相对于暂存区修改了哪些内容
10.  `git log`：查看当前分支的所有版本
11.  `git reflog`：查看 `HEAD` 指针的移动历史（包括被回滚的版本）
12.  `git reset --hard HEAD^` 或 `git reset --hard HEAD~`：将代码库回滚到上一个版本
13.  `git reset --hard HEAD^^`：往上回滚两次，以此类推
14.  `git reset --hard HEAD~100`：往上回滚 100 个版本
15.  `git reset --hard 版本号`：回滚到某一特定版本
16.  `git checkout -- XX` 或 `git restore XX`：将 `XX` 文件尚未加入暂存区的修改全部撤销
17.  `git remote add origin git@git.acwing.com:xxx/XXX.git`：将本地仓库关联到远程仓库
18.  `git push -u` (第一次需要 `-u` 以后不需要)：将当前分支推送到远程仓库
19.  `git push origin branch_name`：将本地的某个分支推送到远程仓库
20.  `git clone git@git.acwing.com:xxx/XXX.git`：将远程仓库 `XXX` 下载到当前目录下
21.  `git checkout -b branch_name`：创建并切换到 `branch_name` 这个分支
22.  `git branch`：查看所有分支和当前所处分支
23.  `git checkout branch_name`：切换到 `branch_name` 这个分支
24.  `git merge branch_name`：将分支 `branch_name` 合并到当前分支上
25.  `git branch -d branch_name`：删除本地仓库的 `branch_name` 分支
26.  `git branch branch_name`：创建新分支
27.  `git push --set-upstream origin branch_name`：设置本地的 `branch_name` 分支对应远程仓库的 `branch_name` 分支
28.  `git push -d origin branch_name`：删除远程仓库的 `branch_name` 分支
29.  `git pull`：将远程仓库的当前分支与本地仓库的当前分支合并
30.  `git pull origin branch_name`：将远程仓库的 `branch_name` 分支与本地仓库的当前分支合并
31.  `git branch --set-upstream-to=origin/branch_name1 branch_name2`：将远程的 `branch_name1` 分支与本地的 `branch_name2` 分支对应
32.  `git checkout -t origin/branch_name`：将远程的 `branch_name` 分支拉取到本地
33.  `git stash`：将工作区和暂存区中尚未提交的修改存入栈中
34.  `git stash apply`：将栈顶存储的修改恢复到当前分支，但不删除栈顶元素
35.  `git stash drop`：删除栈顶存储的修改
36.  `git stash pop`：将栈顶存储的修改恢复到当前分支，同时删除栈顶元素
37.  `git stash list`：查看栈中所有元素

## 7. 性能监测

1. `free`: 查看总的内存占用，例如 `watch -n 1 free -g`
2. `top`: 查看各个进程的各种占用，或者 `htop`
3. `nvidia-smi -i`: 看GPU，或者安装 `gpustat`
