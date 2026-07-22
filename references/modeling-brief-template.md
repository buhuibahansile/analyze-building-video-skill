# 建筑视频到建模简报合同

本合同既可用于直接分析，也可改写成发送给其他视频理解模型的自包含提示词。标题与说明跟随用户语言，但机器字段名和证据标签保持不变。

## 目录

1. 输入与默认值
2. 证据词汇
3. 尺度与坐标
4. 必需的简报章节
5. 构件与材质记录
6. 应用适配
7. 补拍规格
8. JSON 合同
9. 可复用提示词框架

## 1. 输入与默认值

优先使用用户已提供的信息：

- 目标应用：Blender、3ds Max、Maya、SketchUp、Revit、CAD/BIM、游戏引擎（game engine）或其他工具；
- 用途：视觉匹配、实时资产、影视/VFX、示意 BIM、测绘复刻或 3D 打印；
- 精度：白模（blockout）、中等、主镜头/近景（hero/close-up）或实测/竣工（measured/as-built）；
- 已知尺度锚点，以及这些尺寸的测量方法；
- 相机、镜头、防抖、帧率、分辨率和拍摄元数据；
- 所需语言，以及是否需要 JSON。

不影响继续工作的默认值为：应用中立、用途 `visual-match`、精度 `medium`、无公制尺度、立面标签 A/B/C/D、Z 轴向上、输出人类可读文本、不输出 JSON。

如果用户要求实测/竣工（measured/as-built）、结构设计、加工制造或 BIM 级精度，但没有经过验证的尺度锚点或足够的影像覆盖，应明确说明当前素材无法支持该精度；同时仍可提供归一化、参数化且便于补拍后修订的信息。

## 2. 证据词汇

只能使用以下证据状态：

| 状态 | 含义 |
|---|---|
| `OBSERVED` | 在引用的视频片段或画面中直接可见 |
| `INFERRED` | 由多个可见线索、重复规律或跨视角几何关系支持 |
| `UNKNOWN` | 证据不足，不能作为已知事实进行建模 |

置信度描述的是证据支持强度，而不是客观真相：

- `high`：在多个视角中清晰可见，或与经过验证的测量相关联；
- `medium`：只清晰出现过一次，或推断一致但仍有一定歧义；
- `low`：证据较弱、受到遮挡或畸变影响，或依赖假设。

每条重要记录都必须包含 `evidence_status`、`confidence`、`evidence_refs`、`source_basis` 和 `basis`。使用 `source_basis` 区分直接检查媒体与用户提供的镜头清单或文字描述。只有模型直接检查过视频像素或画面时，视觉结论才能标为 `OBSERVED`。只看到文件名、镜头清单或文字描述时，其中可用的转述至多标为 `INFERRED`，其余保持 `UNKNOWN`，并明确写出对应的 `source_basis`。近似时间码写成 `~00:01:23`；没有时间戳时使用帧 ID。

如果用户明确要求合理补全，单独建立 **设计假设（非视频证据）** 章节。每项提案都应标记为可选，并且不得混入观察尺寸、统计总数或证据派生的 JSON 数组。

## 3. 尺度与坐标

给出尺寸前，先确定尺度模式。

### 已验证公制模式

只有在至少一个已知尺寸与可见像素或几何位置明确对应时才能使用。记录锚点数值、单位、来源、证据引用和不确定性；条件允许时，用另一个视角交叉验证。

### 归一化模式

没有已验证锚点时：

- 将证据支持最充分的建筑可见跨度设为 `supported_visible_span = 100 units`；完整宽度没有全部入镜时，完整宽度保持 `UNKNOWN`；
- 用比例或归一化单位表达高度、进深、开口、偏移和模块间距；
- 当透视或遮挡不允许给出单一估计时，提供范围；
- 公制字段保持 `null`。

可辨认的人物、普通门、车辆、砖块、车位、法规最小值或典型层高，可以支持一个单独标记的经验范围，但绝不能因此把结果提升为已验证公制模式。

坐标定义只能到证据可以支持的程度。推荐的中立约定为：Z 轴向上，立面 A 朝局部 -Y，原点位于立面 A 可见的地面转角。必须说明这只是建模约定，不是恢复出的真实世界朝向。没有标定时，不要声称获得了精确相机位姿或焦距，只提供定性判断或估计范围。

## 4. 必需的简报章节

### A. 建模摘要

- 目标应用、用途、精度和所选输出类型；
- 是否能够直接分析，以及媒体限制；
- 仅在证据支持时说明建筑类型或风格；
- 尺度模式和锚点状态；
- 主要体块，以及最多十项有证据支持、视觉影响较大的特征；证据不足时不得凑足数量；
- 可行性结论：证据充分、有缺口但可用，或证据不足。

### B. 覆盖范围与关键帧

为每个有用片段或画面列出：

`evidence_ref | visible_area | view_type | quality | distortion_or_occlusion | modeling_use | evidence_status | confidence | evidence_refs | source_basis | basis`

其中 `evidence_ref` 是当前片段或画面的主标识，`evidence_refs` 是支持该条结论的全部引用集合；只有一个来源时，集合中仍保留该主标识。

说明哪些立面、屋顶区域、建筑与地面的接触位置以及细部可见。除非外部资料已知朝向，否则使用 A/B/C/D 立面。标出同一构件的重复出现，以便跨视角核对。

### C. 尺度、坐标与相机证据

- 已验证的锚点或归一化参考；
- 坐标轴、原点、单位和约定的适用边界；
- 透视、滚动快门（rolling shutter）、防抖、运动模糊和镜头畸变问题；
- 用范围而非虚假精度给出候选对照相机；
- 不同视角之间的矛盾，以及最终采用的解释。

### D. 总体体块

把建筑描述成由简单体块组成的层级。包含平面轮廓证据、层数、相对层高、退台、凸出、凹入、基座、女儿墙/檐口、屋顶证据、楼梯/坡道和紧邻场地的关系。只有在能帮助理解关系时才使用简洁的 ASCII 图。不可见的平面轮廓或屋顶区域保持 `UNKNOWN`。

### E. 立面、开口与可复用模块

对每个可见立面说明：

- 有证据支持的整体宽高比；
- 横向与纵向分区；
- 墙体进深变化；
- 门、窗、阳台、柱、雨棚、栏杆和饰条的排列；
- 模块 ID、数量、首个位置、间距、对称性、例外情况和适合的实例化方法；
- 明确列出不可见或受遮挡的区域。

使用下文的构件记录格式。优先采用比例和归一化坐标，不使用缺乏依据的米制数值。

### F. 材质与表面状态

将可能的材质身份与光照造成的外观分开记录。包含近似基础色（base color）或范围、粗糙度/反射率（roughness/reflectance）、金属度/透射（metallic/transmission）表现、纹理尺度、接缝、风化、污渍、褪色、裂缝，以及建议的 PBR 贴图。分析时要考虑曝光、白平衡、阴影、反射、压缩和潮湿。除非经过标定，不要把精确 PBR 数值表述成测量结果。

### G. 建模计划

按视觉影响安排工作顺序：

1. 设置坐标与尺度；
2. 建立主要体块和平面轮廓；
3. 建立楼层和立面分区；
4. 制作开口与可复用模块；
5. 制作有证据支持的屋顶和凸出部分；
6. 添加次要几何和建筑与场地的接触部分；
7. 制作 UV、材质、贴花（decals）和风化效果；
8. 设置对照相机，检查轮廓和比例；
9. 获得新证据后，按不确定性优先级修订。

只有在有帮助时才指出具体应用中的方法，例如阵列/实例（arrays/instances）、镜像（mirrors）、参数化族（parametric families）、布尔（booleans）、曲线（curves）、修改器（modifiers）或程序化系统（procedural systems）。区分会影响轮廓/视差的几何，以及适合使用纹理或法线贴图（normal maps）表达的细节。

### H. 未知项、矛盾与补拍

列出每个缺失或相互矛盾的事实、它对建模的影响，以及解决它所需的具体证据。优先级只能为 `must`、`should` 或 `optional`。不要把未知项藏在看似完整的叙述中。

### I. 最终参数摘要

提供一份简明的交接表，包含尺度模式、主要尺寸或比例、楼层、立面模块 ID、材质 ID、优先级、尚未解决的阻碍和建议的下一步行动。如果用户需要 JSON，必须保证 JSON 的值与正文表格一致。

## 5. 构件与材质记录

构件记录至少使用以下字段：

`id | category | facade_or_zone | count | evidence_status | confidence | evidence_refs | source_basis | normalized_size_xyz | metric_size_xyz | location_or_offset | estimated_range | basis | uncertainty`

规则：

- 未知值使用 `null`，绝不能使用 `0`；
- 说明尺寸是洞口净尺寸、外框尺寸还是包围盒（bounding-box）尺寸；
- 坐标必须使用已声明的局部约定；
- 重复模块与模块的各个放置实例应分开记录；
- 不能只凭外观判断结构功能。

材质记录至少使用以下字段：

`id | visible_region | likely_material | base_color_range | roughness_or_reflectance | metallic_or_transmission | texture_scale | surface_condition | evidence_status | confidence | evidence_refs | source_basis | basis | uncertainty`

## 6. 应用适配

- **Blender / 3ds Max / Maya / 游戏引擎：** 强调轮廓、实例化、修改器/程序化方法、LOD、UV 与纹理策略和相机匹配（camera matching）。
- **SketchUp：** 强调组/组件（groups/components）、标签（tags）、可复用开口、整洁的平面尺寸和场景相机。
- **Revit / BIM / CAD：** 强调标高（levels）、轴网（grids）、参数化类型/族（types/families）、示意状态与测绘状态的区别，以及尺寸来源。未经验证的结果绝不能称为竣工实测（as-built）。
- **影视/VFX：** 强调摄影机反求（match-move）的限制、投影参考、视差关键几何、场景延伸（set extensions）和镜头特定细节。
- **Photogrammetry / NeRF / Gaussian Splatting：** 说明本简报用于辅助重建，不能替代覆盖范围、重叠度、标定、遮罩（masks）或尺度控制。

## 7. 补拍规格

每个需要补拍的镜头都应说明：

`priority | target | camera position | direction | distance_or_framing | motion | required_reference | problem_solved`

优先选择缓慢、稳定且有重叠的覆盖；保持对焦和曝光锁定或稳定；拍摄正面立面、两个斜向转角、建筑与地面接触处，以及在合法且安全的情况下拍摄屋顶线；补拍重复模块与材质的近景；至少加入一个固定在建筑平面上且经过实测的参照物。避免擅闯、危险机位、私人室内和受限制场所。

## 8. JSON 合同

只有在用户要求或下游数据管线需要时才添加 JSON。使用以下结构；仅当用户要求精简结果时，才省略可选数组：

```json
{
  "schema_version": "1.0",
  "source": {
    "media_available": true,
    "evidence_basis": "direct_media",
    "evidence_refs": [],
    "coverage": [],
    "limitations": []
  },
  "project": {
    "target_application": null,
    "purpose": "visual-match",
    "fidelity": "medium"
  },
  "scale": {
    "mode": "normalized",
    "verified_anchor": null,
    "normalized_reference": {
      "name": "supported_visible_span",
      "value": 100,
      "units": "normalized-units"
    }
  },
  "coordinate_system": {
    "units": "normalized-units",
    "origin": null,
    "axes": {"x": "right", "y": "depth", "z": "up"},
    "is_modeling_convention": true
  },
  "volumes": [],
  "levels": [],
  "facades": [],
  "modules": [],
  "elements": [
    {
      "id": "element-001",
      "category": null,
      "facade_or_zone": null,
      "count": null,
      "evidence_status": "UNKNOWN",
      "confidence": "low",
      "evidence_refs": [],
      "source_basis": null,
      "normalized_size_xyz": {"x": null, "y": null, "z": null},
      "metric_size_xyz": {"x": null, "y": null, "z": null, "units": "m"},
      "location_or_offset": null,
      "estimated_range": null,
      "basis": null,
      "uncertainty": null
    }
  ],
  "materials": [
    {
      "id": "material-001",
      "visible_region": null,
      "likely_material": null,
      "base_color_range": null,
      "roughness_or_reflectance": null,
      "metallic_or_transmission": null,
      "texture_scale": null,
      "surface_condition": null,
      "evidence_status": "UNKNOWN",
      "confidence": "low",
      "evidence_refs": [],
      "source_basis": null,
      "basis": null,
      "uncertainty": null
    }
  ],
  "reference_cameras": [],
  "unknowns": [],
  "contradictions": [],
  "reshoot_requests": [],
  "design_assumptions": []
}
```

上面的示例表示模型已经直接检查媒体，因此使用 `media_available: true` 和 `evidence_basis: "direct_media"`。如果模型无法访问视频像素或画面，即使收到了文件名、镜头清单或文字描述，也必须把 `media_available` 改为 `false`，并把 `evidence_basis` 改为 `user_supplied_shot_log`、`user_description` 或 `no_media`；各记录的 `source_basis` 必须同步，且不得把转述的视觉信息标为 `OBSERVED`。

示例使用归一化尺度。`scale.mode` 只允许 `metric` 和 `normalized`。只有存在经过验证的尺度锚点时才能设为 `metric`；此时把坐标单位设为 `m`，并提供锚点来源。其他情况下，公制尺寸必须保持 `null`。明确要求的创意补全只能放入 `design_assumptions`。

`volumes`、`levels`、`facades`、`modules`、`elements`、`materials` 和 `reference_cameras` 中的每个证据派生项，都必须包含 `id`、`evidence_status`、`confidence`、`evidence_refs`、`source_basis`、`basis` 和 `uncertainty`，并按需要添加几何、位置和数量字段。`unknowns`、`contradictions` 和 `reshoot_requests` 中的每一项都必须包含 ID、受影响对象、建模影响、所需证据和优先级。

## 9. 可复用提示词框架

用户需要提示词而非直接分析时，生成一个自包含版本，并按需要用第 4 至第 8 节扩展输出要求：

```text
你是一名建筑证据分析师和 3D 建模技术指导。

请分析附带的建筑视频或画面，为 [TARGET APPLICATION] 和 [PURPOSE] 提供 [FIDELITY] 精度的建模资料。已验证的尺度锚点：[ANCHOR OR NONE]。输出语言：[LANGUAGE]。

把媒体当作证据。每条重要结论都标记为 OBSERVED、INFERRED 或 UNKNOWN，并附上置信度与时间码/帧 ID。不得虚构不可见的几何。熟悉的物体或典型尺寸不能作为已验证的尺度锚点。若无已验证锚点，把有充分证据支持的建筑可见跨度设为 100 个归一化单位；完整宽度未全部入镜时保持 UNKNOWN。其他尺寸使用比例或范围，并将公制字段保留为 null。如果用户明确要求创意补全，应单独放在“设计假设（非视频证据）”中。

输出内容包括：覆盖范围/关键帧；尺度与坐标约定；总体体块；逐立面几何；开口与可复用模块；材质/PBR 观察；针对目标应用的建模顺序；未知项/矛盾；按优先级排序的补拍要求；简洁的参数交接表。只有在用户要求时才添加 JSON，并保证它与正文一致。
```

根据用户上下文替换占位符。如果目标模型无法访问视频，要求它明确说明，而不是假装已经检查过视频。
