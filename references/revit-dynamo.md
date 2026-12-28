# Revit／Dynamo 执行与恢复

## 连接与路由

优先发现当前会话里的 Revit 和 Dynamo MCP 工具，并阅读实际 schema。不要从服务器名称推断“官方”、任意 Revit API 写入能力或当前在线状态。

以下为常见的 Dynamo 桥接操作示例。请以所装连接器提供的名称和参数为准。

- `dynamo_status`：连接、版本、当前 graph。
- `get_workspace`／`get_node`：查看节点、代码、警告与缓存输出。
- `open_graph`：打开图，默认或显式使用 Manual 模式。先检查当前 graph 是否有用户未保存工作。
- `run_graph`：执行并读取结果。外部 `.py` 改动可能不使 Python 节点变脏，支持时使用 `force: true`。不要仅因等待超时就再次启动同一写入。

Revit MCP 足够时直接使用；复杂几何需要 API 而现有工具不支持时，可通过已连接的 Dynamo Python 节点执行。两者均不可用时，再评估是否可通过界面操作。遵守当前环境的访问权限。

## 数据和写入分离

项目目录建议保留：源图索引、几何／钢筋输入 JSON、项目专用 operation 脚本、Manual `.dyn`、RVT、验证 JSON、中文说明和清单。命名适应项目，不要求固定文件结构。

输入中至少表达：

```json
{
  "project": "project-id",
  "units": "mm",
  "coordinate_system": {"origin": [0, 0, 0], "elevation_datum": "project-defined"},
  "components": [{
    "uid": "project-stage-role-001",
    "role": "bearing_plate",
    "source": {"file": "drawing.pdf", "page": 6, "drawing": "project-drawing", "revision": "A", "view": "plan"},
    "dimensions": {"length": 700, "width": 500},
    "assumptions": [],
    "geometry": {"kind": "plate", "points": [], "extrusion_vector": []}
  }]
}
```

这是字段示例，不是可直接导入的有效实体；生成阶段必须提供闭合多边形、挤出矢量等完整数据。

将毫米转 Revit 内部英尺，只在一个边界层转换（长度除以 304.8）。面积、体积分别转换；不要混用毫米点和英尺点。建立局部截面时先正交化参考方向并检查退化向量。

## 文档保护与事务

Python 节点可执行项目 operation 文件，但该文件入口必须先检查当前文档。参考保护代码：

```python
import os
import clr

clr.AddReference("RevitServices")
from RevitServices.Persistence import DocumentManager

doc = DocumentManager.Instance.CurrentDBDocument
expected_path = os.path.normcase(os.path.abspath(EXPECTED_RVT_PATH))
if doc is None or not doc.PathName:
    raise RuntimeError("Document missing or unsaved; prepare the intended model first")
if os.path.normcase(os.path.abspath(doc.PathName)) != expected_path:
    raise RuntimeError("Active Revit document does not match the target RVT")
if doc.IsReadOnly:
    raise RuntimeError("Target document is read-only")
```

`EXPECTED_RVT_PATH` 必须由本项目明确设置；新建文件先按用户范围创建并保存，再启用该保护。不要只核对标题。

在兼容当前 Dynamo／Revit 版本的事务方式下执行；不要未经检查嵌套 native Transaction 与 Dynamo TransactionManager。批次出错应回滚该批；记录此前已提交批次及异常，恢复时只补缺口。读写函数不要依赖某个旧脚本的隐式全局变量。

DirectShape 可用 ApplicationId 标识项目包、ApplicationDataId 标识稳定 UID；其他对象采用适用的参数或外部映射。为每个 UID 保存输入指纹与 native UniqueId。重跑时只更新本次拥有且输入变化的对象，防止重复创建。删除过时对象前核对精确白名单及宿主依赖；不能删除其他任务或用户新增对象。

## 几何策略

优先采用解析圆弧、挤出、放样、旋转和布尔运算；检查实体数与正体积。创建孔洞检查布尔结果，不吞掉失败。

确需三角网格时确保闭合、法线一致、无退化面，并要求 Revit 产出 Solid；记录弦高误差。设置 TessellatedShapeBuilder 时不要让失败静默退化为仅可显示的 Mesh。

首次执行只选代表性复杂对象预检，例如带孔板、斜接钢管、复杂锚固块、弯钩钢筋；通过后扩大批次。保留已验证几何函数，逐项目设置数据和构件策略。

## 运行结果与收尾

每次生成新的 run_id、输入指纹及开始时间，先写 started，成功后写 verified／completed，失败写 failed 和错误。验证报告应带目标路径、实际文档路径、创建／修改／跳过／删除数量、native IDs、假设及检查结果。

报告采用临时文件再原子替换。验证报告必须匹配本次 run_id／输入指纹；旧文件 status=verified 不能证明本次成功。

检查 MCP 的 node warnings/errors、脚本结果及实际模型三者。事务提交成功与 RVT 保存成功分别记录。失败或超时先通过状态和只读检查确认执行是否结束，避免重复写入。

建模完成后，可把操作入口换为只读的原生模型状态检查以防误运行。只读脚本若仅打开历史 JSON，应明确其为历史报告读取，不能充当实时 Revit 验证。
