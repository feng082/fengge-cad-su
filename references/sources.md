# 来源、归属与验证边界

本包由枫哥的本地 cad-order-review、制图通用要点、cad-drawing 与 su-modeling 工作流整合为单入口技能。客户项目文件、具体报价、配置凭据与私有地址未收录。

外部依赖：
- id0o0bi/autocad-mcp：https://github.com/id0o0bi/autocad-mcp 。CAD MCP及可选Core Console后端。
- 2ez4gcx/sketchup-mcp：https://github.com/2ez4gcx/sketchup-mcp 。SU MCP及Ruby Bridge。

这两项是第三方 MCP 项目，不称为枫哥独立开发。本包vendor目录包含这两个项目的完整源码快照及原始MIT许可证，保留原作者版权。SU另包含官方发布的1.7.0版mcpb与rbz。具体commit见各目录UPSTREAM-SNAPSHOT.json，发布信息见RELEASE-SNAPSHOT.json。也不捆绑专有软件、字体或注册机。

本包的工作流是说明性技能，不是可执行的一键安装程序。SKILL结构校验通过不表示任何读者机器的环境安装成功，亦不等同CAD/SU实际生成或交付验收成功。每台机器必须执行setup.md中的检查与样例验证。

CAD 出图字体、图框和排版规则移植改编自 luomufanye-cloud/draftseal，固定提交 c437e64998855f68a844ab6b0b24c85188cd4ebb；涉及 learning_samples.py、annotations.py、text-and-dimensions.md。上游 MIT 版权及许可保留于 licenses/draftseal-MIT.txt，不附带系统字体。
