# 项目管理起步

让项目有记录，让 AI 接得上。

为项目建立本地 Git 版本管理与 AI 项目记忆，让你和 AI 知道项目是什么、做到哪里、下一步做什么。不要求 GitHub 账号，已有项目优先整合，需要时再连接远端。

详细了解：[结构化介绍](INTRODUCTION.md) · [技能指令](SKILL.md)

## 复制给智能体安装

国内用户可优先使用 [Gitee 镜像](https://gitee.com/cikezj/project-memory-init)，[GitHub 主仓库](https://github.com/coldstorm56/project-memory-init) 保留作为另一入口。

### 国内安装话术

```text
请从 https://gitee.com/cikezj/project-memory-init 安装 project-memory-init 技能。
先通过 Git 克隆 https://gitee.com/cikezj/project-memory-init.git 到临时目录；如果不能使用 Git，再尝试下载 https://gitee.com/cikezj/project-memory-init/repository/archive/main.zip 。不要使用只支持 GitHub 地址的安装器直接解析 Gitee 地址。
读取 SKILL.md，将技能文件完整放到你支持的用户级技能目录中的 project-memory-init 文件夹，确保 SKILL.md 在根目录，保留 references、INTRODUCTION.md 和 LICENSE，不复制 .git。已有同名技能时先比较并保留自定义内容，不直接覆盖。
检查引用文件完整性，确认是否需要新会话或重启才能发现技能。生效后使用 project-memory-init 开始管理当前项目；目录不明确时先询问。默认本地初始化，不自动提交或上传代码。
下载或安装受阻时如实说明原因；不支持技能机制或本地文件操作时，不要声称安装成功。
```

### GitHub 安装话术

```text
请从 https://github.com/coldstorm56/project-memory-init 安装 project-memory-init 技能到你的用户级技能目录。
先读取仓库中的 SKILL.md 及其引用文件，确认它适用于你的技能机制。若你是 Codex，优先使用内置 skill-installer，仓库为 coldstorm56/project-memory-init，技能路径为 .，安装名为 project-memory-init；若没有安装器，则将仓库中的技能文件完整放入用户技能目录下的 project-memory-init 文件夹，确保 SKILL.md 位于该文件夹根目录。
如已安装，先比较版本，保留本地自定义，不直接覆盖。检查引用文件是否完整，并验证技能可被发现。安装过程中不要执行技能中的项目初始化、提交或推送动作。
安装完成后说明生效方式；如需要新会话或重启，请明确告诉我。技能可用后，先检查当前项目目录，再按技能默认的本地优先流程开始管理当前项目；若当前目录不明确，只询问项目位置。不要自动上传代码。
如果当前工具不支持技能安装或无本地文件权限，请如实说明具体限制，不要声称已安装成功。
```

安装成功取决于智能体是否支持技能与本地文件操作，无法用一句话保证所有平台均可安装。

## Codex 安装器参数

通过内置 skill-installer 调用其安装脚本：

```text
--repo coldstorm56/project-memory-init --path . --name project-memory-init
```

不要省略安装名：技能位于仓库根目录。安装器的完整路径由使用者本机环境决定，不要照搬其他机器的绝对路径。

## 开始使用

在目标项目目录中说：

> 使用 $project-memory-init，帮我把这个项目管理起来。

自然语言也可以用“开始管理这个项目”或“给这个项目建立记忆”，是否自动触发取决于宿主。初始化默认不提交或推送。需要记录版本时说“记录当前版本”，需要远端同步时再提供目标地址。

## 文件结构

```text
SKILL.md                    技能执行入口
INTRODUCTION.md             面向使用者的结构化介绍
references/structure.md     项目记忆文件职责
references/interactions.md  新手与远端用户的引导示例
```

## 许可证

本项目采用 [MIT 许可证](LICENSE)。版权署名：2026 coldstorm56。

允许使用、修改、分发和商用；分发时须保留版权与许可声明。完整授权条件及免责声明以 LICENSE 中的英文原文为准。
