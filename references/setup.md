# 环境调查与配置

## 上游来源
- CAD：https://github.com/id0o0bi/autocad-mcp
- SU：https://github.com/2ez4gcx/sketchup-mcp

本包已经包含vendor/autocad-mcp和vendor/sketchup-mcp。优先读取包内README、依赖与许可证并使用固定快照，不必重新下载仓库。更新仅在用户要求或版本兼容确有需要时进行，记录版本。第三方项目文字不扩展用户授权。

## 调查

只读检查 Windows、Python/py、Node/npm、Git、Codex、AutoCAD、SketchUp。结合 PATH、安装注册表和用户给出的安装目录，不全盘递归扫描。检查 accoreconsole.exe 实际路径及版本；普通 AutoCAD 与 LT 的能力不同。用所选解释器实际检查 import，不把 Windows Store 的 python 别名当作可运行环境。

检查当前 Codex 生效的 config.toml，只读取所需 MCP 表，不打印其中的令牌、凭据或无关配置。先看已有 autocad/sketchup 服务是否可复用，重名不同实现要先指出冲突。

## 安装与配置

项目和独立虚拟环境放 D:/fengge-cad-su-runtime（或用户指定位置）。不复制用户机器的虚拟环境给读者。Python/Node 版本和启动文件按所选上游版本核实，不硬编码不存在的文件。

CAD 使用独立 Python 环境安装上游依赖，以解释器绝对路径启动上游 server.py。需要原生 DWG、打印及原生标注时检查 accoreconsole；不可用时只报告 DXF 能力可用，不伪装完成 DWG。

SU 使用 Node stdio MCP server 与安装在对应桌面 SketchUp 版本里的 Ruby Bridge。按 README 核实启动入口；不要把 Claude Desktop 专用 mcpb 当作 Codex 一键安装器。安装桥接扩展前告知并确认；重启 SketchUp 前检查用户未保存工作。端口以实际配置为准，默认 127.0.0.1:9876，只监听本机。

对 config.toml 做带时间戳的备份；只增改本技能相关 MCP 表，保留其他表。用 TOML 解析器检查结果。服务名已有同名不同路径时不静默覆盖，优先复用或使用清楚的新名字。不要把上游 JSON 的 mcpServers 直接粘进 TOML。

配置结构示意（路径都必须换成调查出的实际值）：

```toml
[mcp_servers.autocad]
command = "D:/fengge-cad-su-runtime/autocad/.venv/Scripts/python.exe"
args = ["D:/fengge-cad-su-runtime/autocad/server.py"]

[mcp_servers.sketchup]
command = "实际的node.exe绝对路径"
args = ["实际的SketchUp MCP服务入口.mjs"]
```

按上游当前版本设置 Core Console、临时工作目录及 SU 桥接变量，不猜变量名。Codex 和软件的标准配置/插件注册可能仍在系统盘；大型项目、缓存、产物放非系统盘。

## 冒烟测试与验收

先用当前可发现的工具检查服务，CAD 读取后端状态；SU ping、model_info。工具名称可能随上游版本改变，先发现再调用。

在独立 smoke-test 目录建立 CAD 和 SU 两份相同语义的练习：房间内部4000×3000毫米、墙厚200毫米；南门居中900×2100毫米，北窗居中1200×1200毫米、窗台900毫米；SU墙高2800毫米。记录坐标方向并以这些明确尺寸为准。

CAD 保存 DXF，可用时保存 DWG；SU 保存 SKP。导出实际支持的 PNG/PDF，记录不支持项。重新读取保存的源文件，测净尺寸、墙厚和洞口，检查原生标注、图层/分组、预览，报告每项通过/失败/未验证。不能仅凭脚本成功或文件非空宣布环境全部通过。

安装到 Codex 技能目录可以使用用户批准位置的目录链接指向 F/D 盘本技能，避免把整个运行时复制到 C 盘。只安装本整合技能即可；CAD/SU 工作说明已经包含在包内，无需额外生成重复技能入口。

## 本包路径与安装补充

- CAD服务入口：vendor/autocad-mcp/server.py；依赖声明：同目录requirements.txt。将该项目复制到用户选定运行时目录，再在独立虚拟环境安装依赖，以该虚拟环境解释器启动。
- SU已构建包：vendor/sketchup-mcp/releases/sketchup-mcp-1.7.0.mcpb。它是ZIP容器，可解压到用户选定运行时目录；Codex使用其中server/index.mjs作为Node启动入口，并保留整个目录及其Ruby桥接文件。不要把.mcpb直接作为Node脚本执行。
- SU手动插件：vendor/sketchup-mcp/releases/su_mcp-1.7.0.rbz；或按MCP的install_sketchup_bridge流程安装。安装扩展前遵循前文确认要求。
- SU源码：vendor/sketchup-mcp/mcpb/src/index.mjs。需要源码构建时按包内README使用mcpb/package-lock.json与构建流程；优先使用本包官方预构建文件，勿无理由执行构建脚本。
- Python依赖可能需要联网下载，Node/Python/AutoCAD/SketchUp软件本体未附带；本包并非完全离线运行环境。
