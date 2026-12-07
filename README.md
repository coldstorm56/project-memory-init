# 项目管理起步

让项目有记录，让 AI 接得上。

为项目建立本地 Git 版本管理与 AI 项目记忆，让你和 AI 知道项目是什么、做到哪里、下一步做什么。不要求 GitHub 账号，已有项目优先整合，需要时再连接远端。

详细了解：[结构化介绍](INTRODUCTION.md) · [技能指令](SKILL.md)

## 适用的智能体

本技能面向不同智能体，包括 WorkBuddy、千问办公等，不限定某一家工具。支持技能机制时按平台规范安装；不支持安装但能读取文件时，可读取 SKILL.md 及引用文档后按指引执行；无法操作本地文件时，由智能体提供步骤、用户配合完成。具体安装位置、调用语法与生效方式以所用平台为准。

## 复制给智能体安装

国内用户可优先使用 [Gitee 镜像](https://gitee.com/cikezj/project-memory-init)，[GitHub 主仓库](https://github.com/coldstorm56/project-memory-init) 保留作为另一入口。

### 国内安装话术

```text
请从 https://gitee.com/cikezj/project-memory-init 安装 project-memory-init 技能。
先通过 Git 克隆 https://gitee.com/cikezj/project-memory-init.git 到临时目录；如果不能使用 Git，再尝试下载 https://gitee.com/cikezj/project-memory-init/repository/archive/main.zip 。不要使用只支持 GitHub 地址的安装器直接解析 Gitee 地址。
读取 SKILL.md 及引用文档，按你所在平台的规范安装，保留完整引用文件和 LICENSE，不复制 .git。没有技能安装机制但能读文件时，直接按技能指引执行，并明确说明这不等于已注册安装。已有同名技能时先比较并保留自定义内容，不直接覆盖。ZIP 只包含技能文件，不会安装 Git 软件。
检查引用文件完整性，确认是否需要新会话或重启才能发现技能。生效后使用 project-memory-init 开始管理当前项目；目录不明确时先询问。默认本地初始化，不自动提交或上传代码。
下载或安装受阻时如实说明原因；不支持技能机制或本地文件操作时，不要声称安装成功。
```

### GitHub 安装话术

```text
请从 https://github.com/coldstorm56/project-memory-init 获取 project-memory-init 技能。
先读取 SKILL.md 及引用文档，按你所在智能体平台的规范安装，保留完整引用文件和 LICENSE，不复制 .git。没有技能安装机制但能读取文件时，直接按指引执行，并明确说明这不等于已注册安装。安装目录与生效方式以当前平台为准。
如已安装，先比较版本，保留本地自定义，不直接覆盖。检查引用文件是否完整，并验证技能可被发现。安装过程中不要执行技能中的项目初始化、提交或推送动作。
安装完成后说明生效方式；如需要新会话或重启，请明确告诉我。技能可用后，先检查当前项目目录，再按技能默认的本地优先流程开始管理当前项目；若当前目录不明确，只询问项目位置。不要自动上传代码。
如果当前工具不支持技能安装或无本地文件权限，请如实说明具体限制，不要声称已安装成功。
```

安装成功取决于智能体是否支持技能与本地文件操作，无法用一句话保证所有平台均可安装。

## 安装结构

技能入口 SKILL.md 位于仓库根目录。使用平台安装器时选择仓库根目录，并按平台要求指定名称 project-memory-init。手动安装时保留完整文件结构，不照搬其他平台的安装路径。

## 开始使用

在目标项目目录中说：

> 请读取并使用 project-memory-init，帮我把这个项目管理起来。

支持 `$技能名` 调用的平台也可使用 `$project-memory-init`；其他平台使用其原生调用方式。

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
