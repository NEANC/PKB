# 配置 Git Bash 使用 Microsoft.OpenSSH.Preview 与 Bitwarden SSH-Agent

修复在使用 [Microsoft.OpenSSH.Preview](https://github.com/powershell/Win32-OpenSSH/) 与 Bitwarden SSH-Agent 时，Git MSYS OpenSSH 无法访问 Bitwarden SSH-Agent 映射，导致 Git 认证失败。

## 0. 前言

Windows 10 自带的 OpenSSH 有点老了，所以换成新的 Microsoft.OpenSSH.Preview 后，发现 Git 自带的 MSYS OpenSSH 无法访问 SSH-Agent。

Bitwarden SSH-Agent 支持公钥映射，能避免通过 SSH 链接服务器时的秘钥轮询超限。

  - 这个鬼问题在服务器设置：仅秘钥登陆 + Fail2ban 后很容易撞

```PowerShell
# 安装 Microsoft.OpenSSH.Preview
winget install Microsoft.OpenSSH.Preview
# 安装 Bitwarden
winget install Bitwarden.Bitwarden
# 安装 Git
winget install Git.Git
```

> [!NOTE]
> 从现在开始请在 Git Bash 中执行

## 1. 定位问题

在 PWSH 5.1/7  中执行 `ssh -T -p 443 git@ssh.github.com` 回调正常：`Hi <User>! You've successfully authenticated, but GitHub does not provide shell access.`

但是在 Git Bash 中执行 `ssh -T -p 443 git@ssh.github.com` 时报错，然后使用 `ssh-add -l` 检查 ssh-agent 状态，发现无法连接到 ssh-agent...  
`ssh -V` 检查发现 Git Bash 中的 `ssh` 命中的是 Git 自己的 OpenSSH，而不是 Microsoft.OpenSSH.Preview  
再使用 `type -a ssh` 确定 Microsoft.OpenSSH.Preview 是否在 PATH 中。

```bash
$ ssh -T -p 443 git@ssh.github.com
Load key "/c/Users/<User>/.ssh/github.pub": error in libcrypto: unsupported
git@ssh.github.com: Permission denied (publickey).

$ ssh-add -l
Could not open a connection to your authentication agent.

$ ssh -V
OpenSSH_10.3p1, OpenSSL 3.5.7 9 Jun 2026

$ which ssh
/usr/bin/ssh

$ type -a ssh
ssh is /usr/bin/ssh                      <- Git 自带的 OpenSSH
ssh is /bin/ssh                          <- Git 自带的 OpenSSH
ssh is /c/Program Files/OpenSSH/ssh      <- Microsoft.OpenSSH.Preview
ssh is /c/Windows/System32/OpenSSH/ssh   <- Windows 自带的 OpenSSH
ssh is /c/WINDOWS/System32/OpenSSH/ssh   <- Windows 自带的 OpenSSH
```

## 2. 修复问题

### 2.1 配置 Git

在 Git 中配置 `core.sshCommand`，指定为 Microsoft.OpenSSH.Preview

```bash
git config --global core.sshCommand '"C:/Program Files/OpenSSH/ssh.exe"'
```

> [!TIP]
> 不使用 Git Bash，可以无视

### 2.2 配置 .bash_profile

Git Bash 会以 `bash --login -i` 启动，登录 shell 读取 `/etc/profile` 后继续读取 `~/.bash_profile`，但不会读取 `~/.bashrc`。

```bash
# 创建并写入 ~/.bash_profile
cat > ~/.bash_profile <<'EOF'
# Git Bash 启动配置
export PATH="/c/Program Files/OpenSSH:$PATH"

# 如存在 ~/.bashrc 则一并加载
if [ -f ~/.bashrc ]; then
    . ~/.bashrc
fi
EOF

# 验证是否成功创建
cat ~/.bash_profile

# 立即生效
source ~/.bash_profile
```

## 3. 验证配置

> [!NOTE]
> 其实检查版本号就差不多了，为了避免出问题还是检查完吧

```bash
$ git config --global --get core.sshCommand
"C:/Program Files/OpenSSH/ssh.exe"

$ ssh -V
OpenSSH_for_Windows_10.0p2 Win32-OpenSSH-GitHub, LibreSSL 4.2.0

$ ssh-add -l
256 SHA256:***************************************** GITHUB (ED25519)

$ which ssh
/c/Program Files/OpenSSH/ssh

$ type -a ssh
ssh is /c/Program Files/OpenSSH/ssh
ssh is /usr/bin/ssh
ssh is /bin/ssh
ssh is /c/Program Files/OpenSSH/ssh
ssh is /c/Windows/System32/OpenSSH/ssh
ssh is /c/WINDOWS/System32/OpenSSH/ssh

$ ssh -T -p 443 git@ssh.github.com
Hi <User>! You've successfully authenticated, but GitHub does not provide shell access.

# 选择本地任意仓库进行测试，将 USER/REPO 换为仓库地址
$ git ls-remote git@github.com:USER/REPO.git HEAD
**************************************  HEAD
```

## 4. 回滚配置

```bash
# 回滚 git 的 ssh 客户端配置
git config --global --unset core.sshCommand

# 删除 ~/.bash_profile
rm ~/.bash_profile
# 或使用文本管理器删除 export PATH 一行
```
