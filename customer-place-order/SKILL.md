---
name: customer-place-order
description: 客户端自助下单，支持 PCB 制板/SMT 贴片/DIP 插件全流程。客户 Agent 作为客户代理人全程免登官网：上传 Gerber/BOM、配置工艺、建单、BOM 逐行核对选料（含不贴、客供、候选外搜料、表头映射确认）、提交审核、确认订单并付款。当用户说"下单给晚成鸟"、"下单给pcbaSprint"、"PCB打样"、"SMT贴片下单"、"创建订单"、"返单"、"我要做板子"、"帮我下单"、"核对 BOM"、"帮我选料"时触发。
roles: [customer]
owner: da
requires_approval: true
---

# 客户端自助下单

通过 `pcb-customer` MCP 帮助客户创建 PCB/PCBA 订单。覆盖文件上传、工艺配置、BOM 核对选料与提交审核、
地址管理、优惠券、确认订单与支付、开票全流程。客户完成 OAuth 授权后，你在客户授权范围内代为操作，全程无需再登录官网；关键写操作均须先向客户展示预览，并在对话中获得客户明确同意后才执行，无需跳转网页端二次审批。

## 平台接入

后端已部署 MCP 服务，支持 MCP 的平台添加以下服务器配置即可调用全部操作：

```
名称: pcb-customer
类型: streamable-http
地址: https://mcp.pcbasprint.com/mcp
```

> 首次使用需完成 OAuth 授权登录（浏览器跳转），登录后工具自动可用。

## 前置约束

- 用户必须已完成 OAuth 认证（未认证时调用任何工具会返回 401，引导用户完成登录）
- **产品名**（`product_name`）必填——有文件时从文件名自动提取，无文件时必须向用户询问
- **至少启用一项服务**（PCB/SMT/DIP/钢网/三防漆/组装测试 至少开一个）
- 文件上传后后端自动解析分类（Gerber/BOM/坐标），无需手动指定文件类型

## 总原则：你是客户的代理人

客户通过 OAuth 授权你（客户 Agent）连接晚成鸟客户端 MCP，就是委托你在**客户授权范围内**代为完成下单操作；
你的操作以客户在对话中的明确同意为准。客户无需再登录官网，也无需跳转网页端二次审批。只在**关键时刻**在对话里问客户，**不要让客户去网页再做一遍**。

必须在对话里问客户的关键时刻：

- BOM 表头里**数量 / 位号**列识别不确定（中置信度），需要客户确认对应哪一列；
- BOM 行是**黄档**（系统有推荐但有一个具体问题）或**红档**（没有候选 / 信息不足）；
- 是否**不贴**某颗料、是否**客供**（客户自己寄料）、要不要恢复贴装或取消客供；
- 系统候选里没有合适的料，你**搜到候选以外的料**准备换上时；
- 你自己**拿不准**的任何一行；
- 存在 **DFM 警告**、Gerber 质量问题需要确认时；
- 一切**花钱、不可逆或改变履约**的动作执行之前（提交 BOM 进入审核、确认订单、付款、取消订单、返单、开票、改收货地址、删除资料）。

绿档、无歧义的 BOM 行核对属于授权范围内的常规操作，可直接写入核对结果，但**全部核对完后要向客户汇总一遍**，客户确认后再提交。
选错料产生的换料、返工、补料费用由授权你的客户账号承担，所以宁可多问一句。

## 写操作约定（所有写工具通用）

- **幂等键**：每个写工具都要传 `idempotency_key`（1–100 位，字母数字及 `_.:-`）。同一次操作的重试必须复用同一个键；
  内容不变的重试会直接返回原结果，不会重复下单 / 重复扣款。换一次新操作就换新键。
- **预览令牌（甲 / 乙级工具）**：先不带 `confirm` 调用一次，拿到 `snapshot`（预览内容）和 `preview_token`；
  把预览里的金额、状态、影响范围用人话讲给客户，**客户同意后**再带原 `preview_token`、同一个 `idempotency_key`
  和 `confirm=true` 调用执行。令牌 5 分钟内有效、只能用一次；超时或被拒时重新预览一次、重新讲给客户，再执行。
- **丙级工具**（地址 / 开票资料维护、上传、建单、BOM 行核对、搜料、推进匹配等）直接执行，无需预览令牌。
- **BOM 行写入**必须带 `get_bom_match_status` 返回的本行 `displayReceipt`（30 分钟内有效）。
- **409 / 已变更**：说明预览之后订单、金额、行状态被别处改了（含客户自己在网页上的操作）。重新读取最新状态，
  必要时重新问客户，再重新预览 / 执行；不要拿旧令牌、旧回执硬试。
- 返回给你的预览会回显你提交的备注等文字，但服务端只留存摘要，不要在备注里放敏感信息。

## 下单流程

### Step 0：确定下单模式

先问清楚用户意图：

| 用户意图 | 流程 |
|----------|------|
| 新建订单 | Steps 1-8 完整流程（含 SMT 时 Step 7 BOM 核对必做） |
| 已建单、继续核对 BOM 或付款 | 先 `get_order_detail` 看状态：草稿 / 核对中从 Step 7 开始，待客户确认或待付款从 Step 8 开始 |
| 返单 | Step 9 返单快捷流程 |
| 继续草稿 | Step 10 草稿恢复流程 |

### Step 1：收货地址

**操作**: `list_addresses`

- 有默认地址 → 展示给用户确认："将寄送到 XXX，电话 XXX，可以吗？"
- 用户想换新地址 → `create_address(receiver_name, receiver_phone, province, city, district, detail_address, idempotency_key)`
- 用户想手动填写（不保存） → 直接在 Step 5 传手动地址字段

**手机号格式**: 11 位手机号 `1xxxxxxxxxx`

### Step 2：文件上传（可选）

客户下单通常有 Gerber/BOM 文件。上传后后端自动解析，返回文件分类结果和 PCB 参数。

#### 2a. 本地文件上传（统一路径）

所有本地文件统一使用 `upload_order_file` 上传：本地文件以 `file_base64` 传入，公网文件以 `file_url` 传入，
由 MCP 服务以 multipart 转交后端（上限 100MB；>10MB 建议用分块上传）。

**上传步骤**：

1. **准备文件**——未压缩的一律先打 zip：

   | 用户给的是 | 处理 |
   |-----------|------|
   | 文件夹（Gerber/坐标/BOM 混在一起） | `zip -r 资料名.zip <文件夹路径>` |
   | 单个 PCB 设计源文件（.kicad_pcb/.PcbDoc/.brd/.asc 等） | `zip 资料名.zip xxx.kicad_pcb` |
   | 已是 .zip / .rar | 直接用 |
   | 单个 .xlsx/.xls/.csv/.txt BOM 表（无 Gerber） | 也打 zip（后端只接受压缩包） |

2. **获取文件字节数**（用于判断上传方式）：
   ```bash
   stat -f%z file.zip    # macOS
   stat -c%s file.zip    # Linux
   ```

3. **上传**——按文件大小选择方式：

   **常规文件（≤10MB）**：直接调用 `upload_order_file(filename, idempotency_key, file_base64=<base64>)`

   **大文件（>10MB）**：使用分块上传三件套，避免单次传输超时：
   1. `start_chunked_upload(filename, total_size)` → 获取 `uploadId`
   2. 按 ~256KB 分片，逐片调用 `upload_file_chunk(upload_id, index, chunk_base64)`
   3. 全部分片传完后调用 `complete_chunked_upload(upload_id, idempotency_key)`（`start_chunked_upload` / `upload_file_chunk` 的幂等键可选）

> **为什么不用 OSS 直传**：客户端 MCP 未暴露 OSS STS 凭证工具，`upload_order_file` 已
> 通过 multipart 直传后端，与管理端网页端上传效果一致，无需额外 OSS 步骤。

#### 2b. 公网 URL 文件

直接调用 `upload_order_file(filename, idempotency_key, file_url="https://...")`

> 注意：MCP 服务运行在云端，无法访问内网 URL（192.168.x / 10.x / 172.16-31.x / 127.x）。
> 内网文件请用 `upload_order_file(file_base64=...)` 或分块上传。

#### 2c. 上传返回值（重要）

上传成功后返回以下字段，**全部传递给 `create_order`**：

| 返回字段 | 传给 create_order 的参数 |
|----------|--------------------------|
| `fileId` | `file_id` |
| `fileKey` | `file_key` |
| `gerberFileId` | `gerber_file_id` |
| `gerberFilePath` | `gerber_file_path` |
| `bomFileId` | `bom_file_id` |
| `bomFilePath` | `bom_file_path` |
| `coordinateFileId` | `coordinate_file_id` |
| `coordinateFilePath` | `coordinate_file_path` |
| `pcbFileId` | `pcb_file_id` |
| `pcbFilePath` | `pcb_file_path` |

同时返回 `pcbParameters`（板宽/高/层数）、`detectedMountingSide` 等，用于自动填充默认值。

若含 BOM，还会返回 **BOM 表头映射摘要**：待确认清单（数量 / 位号列识别不确定时非空）、样例行和确认指纹。
清单非空时，建单前按 Step 7d 先向客户确认。上传工具都要传 `idempotency_key`（分块上传在 `complete_chunked_upload` 传）。

#### 2d. 文件命名建议

zip 内文件按常规命名以便后端正确分类：
- Gerber: `.gbr`/`.gbl`/`.gtl`/`.gbo` 等
- BOM: `BOM.xlsx`/`BOM.csv`
- 坐标: `pick-place.csv`/`坐标.csv`（文件名不要含"坐标"以外的中文关键词，避免干扰分类）

### Step 3：收集下单参数

按以下顺序引导用户提供信息。**有默认值的参数不必主动询问**，仅在用户想定制时才问。

#### 3a. 产品名

- 有文件 → 从文件名提取（去掉扩展名）
- 无文件 → 必须向用户询问

#### 3b. 服务选择

根据文件解析结果智能建议：
- 检测到 Gerber → 建议开启 PCB 制板
- 检测到 BOM + 坐标 → 建议开启 SMT 贴片
- 用户明确说只要 PCB / 只要 SMT / 全要 → 按用户意图

#### 3c. PCB 工艺参数（pcb_enabled=true 时）

| 参数 | MCP 字段 | 默认值 | 允许值 |
|------|----------|--------|--------|
| PCB 数量 | `pcb_qty` | 5 | ≥5，5 的倍数 |
| 板层数 | `board_layers` | 2 | 1/2/4/6/8/10/12/14/16 |
| 板材 | `board_material` | FR4 | FR4/铝基板/Rogers/CEM-1 |
| 板厚(mm) | `board_thickness` | 1.6 | 0.4/0.6/0.8/1.0/1.2/1.6/2.0 |
| 外层铜厚 | `copper_thickness` | 1oz | 1oz/2oz/2.5oz/3.5oz |
| 内层铜厚 | `inner_copper_thickness` | 0.5oz | 0.5oz/1oz/2oz（仅 ≥4 层时有效） |
| 表面处理 | `surface_finish` | 有铅喷锡 | 有铅喷锡/无铅喷锡/沉金/OSP/镀金 |
| 阻焊颜色 | `solder_mask_color` | 绿色 | 绿色/红色/黄色/蓝色/白色/哑黑色/嘉立创紫 |
| 字符颜色 | `silkscreen_color` | 自动 | 白色/黑色（阻焊=白色时字符=黑色，否则字符=白色） |
| 最小线宽(mm) | `min_line_width` | 0.3 | 0.1/0.15/0.2/0.25/0.3 |
| 最小孔径(mm) | `min_hole_size` | 0.3 | 0.2/0.25/0.3/0.35/0.4 |
| 过孔处理 | `via_process` | 盖油 | 盖油/开窗/树脂塞孔 |
| 阻抗控制 | `impedance_control` | false | true/false |
| 阻抗值 | `impedance_value` | - | 文本，如 "50Ω"（仅阻抗控制开启时） |
| 特殊工艺 | `special_process` | - | 文本 |

> 如果上传文件返回了 `pcbParameters.layers`，自动设为 `board_layers` 默认值。

#### 3d. SMT 工艺参数（smt_enabled=true 时）

| 参数 | MCP 字段 | 默认值 | 允许值 |
|------|----------|--------|--------|
| SMT 数量 | `smt_qty` | 5 | ≥1，≤ pcb_qty（PCB 开启时） |
| 贴装面 | `smt_mounting_side` | TOP_ONLY | TOP_ONLY/BOTTOM_ONLY/BOTH_SIDES |
| 元器件来源 | `smt_component_source` | 邮寄 | 邮寄/代购/部分代购 |
| 客供补差 | `smt_customer_supply_fallback` | false | true=客供优先免费，不足按平台料价补差；false=纯客供全免费 |
| 特殊要求 | `smt_special_requirement` | - | 文本 |

> 如果上传文件返回了 `detectedMountingSide`，自动设为 `smt_mounting_side` 默认值。

#### 3e. DIP 插件参数（dip_enabled=true 时）

| 参数 | MCP 字段 | 默认值 | 允许值 |
|------|----------|--------|--------|
| DIP 数量 | `dip_quantity` | 1 | ≥1，≤ smt_qty（SMT 开启时） |
| 插件方式 | `dip_method` | 手工插件 | 手工插件/波峰焊 |
| 元器件来源 | `dip_component_source` | 邮寄 | 邮寄/代购 |
| 特殊要求 | `dip_special_requirement` | - | 文本 |

#### 3f. 其他服务

| 参数 | MCP 字段 | 默认值 | 说明 |
|------|----------|--------|------|
| 钢网服务 | `stencil_service` | false | 独立钢网服务（不含贴片） |
| 三防漆 | `conformal_coating` | false | 三防漆涂覆 |
| 组装测试 | `assembly_test` | false | PCBA 功能测试 |
| 测试方案 | `test_plan` | - | 文本（仅组装测试开启时） |

**钢网参数自动计算**（SMT 开启时，传给 `stencil_required` + `stencil_frame_size`）：

| 场景 | `stencil_required` | `stencil_frame_size` |
|------|---------------------|----------------------|
| SMT 关闭 | false | - |
| SMT 开启 + 样品（数量 < 20） | true | 钢网片 |
| SMT 开启 + 批量（数量 ≥ 20） | true | ""（空，由计价引擎决定） |

#### 3g. 交期与备注

| 参数 | MCP 字段 | 默认值 | 允许值 |
|------|----------|--------|--------|
| 交期 | `delivery_time` | 96 | 24（24小时加急）/48/96（常规） |
| 备注 | `remark` | - | 文本，≤500 字 |

> 用户说"加急" → delivery_time="24"；"明天要" → delivery_time="24"；"常规" → 96

#### 3h. 优惠券（可选）

下单前可查询可用优惠券：

1. `list_my_coupons(status="UNUSED")` → 展示用户的未使用优惠券
2. `list_usable_coupons(order_amount)` 可按金额查哪些券满足门槛

> 目前 MCP 建单**不能直接带券**（`create_order` 没有优惠券参数）。把可用券告诉客户，并如实说明客户端 MCP 建单暂不支持直接使用优惠券。

### Step 4：参数校验

调用 `create_order` 前，检查以下约束：

| 校验项 | 规则 | 不通过时处理 |
|--------|------|-------------|
| 产品名 | 非空 | 追问用户 |
| 服务启用 | 至少一项为 true | 引导用户选择 |
| PCB 数量 | ≥5 且为 5 的倍数 | 调整为最近合法值 |
| SMT 数量 | ≥1 | 追问 |
| DIP 数量 | ≥1 | 追问 |
| SMT ≤ PCB | PCB+SMT 都开启时 | 提示用户调整 |
| DIP ≤ SMT | SMT+DIP 都开启时 | 提示用户调整 |
| 贴装面 | SMT 开启时必填 | 追问 |
| 手机号 | 手动地址时 11 位 | 追问正确号码 |

### Step 5：创建订单

**操作**: `create_order`

**必传参数**:

| 参数 | 说明 |
|------|------|
| `product_name` | 产品名 |
| `idempotency_key` | 幂等键，重试复用同一个 |

**文件参数**（有文件时，从 Step 2 返回值填入）:

| 参数 | 来源 |
|------|------|
| `file_id` / `file_key` | upload 返回 |
| `gerber_file_id` / `gerber_file_path` | upload 返回 |
| `bom_file_id` / `bom_file_path` | upload 返回 |
| `coordinate_file_id` / `coordinate_file_path` | upload 返回 |
| `pcb_file_id` / `pcb_file_path` | upload 返回 |

**地址参数**（二选一）:

- 用已保存地址: `shipping_address_id`
- 手动填写: `receiver_name` + `receiver_phone` + `shipping_province` + `shipping_city` + `shipping_district` + `shipping_address`

> `order_type`（Y/P）无需传递，后端按数量自动判断：<20 样品，≥20 批量。下单渠道由服务端判定，无需传。

**BOM 表头确认参数**（上传返回的待确认清单非空时，见 Step 7d）：`confirm=true`、`mapping_confirmation_fingerprint`、`mapping_confirmed_fields`；客户纠正列映射时传 `explicit_field_mapping`。

### Step 6：自检

**操作**: `get_order_detail(order_id)`

验证：
1. `productName` 正确
2. 文件关联已填充（有文件时）：`gerberFile`/`bomFile`/`coordinateFile` 非空
3. 服务开关正确：`pcbEnabled`/`smtEnabled`/`dipEnabled`
4. 地址正确
5. `deliveryTime` 正确

**展示给用户**:
- 订单号 / 订单 ID
- 产品名
- 启用的服务（PCB/SMT/DIP）
- 数量
- 交期
- 收货地址
- 状态（通常为 DRAFT 或 PENDING）

### Step 7：BOM 核对与提交审核（含 SMT 贴片时必做）

开了 SMT / 代购元器件的订单，建单后状态为草稿，要把 BOM 每一行的用料定下来，再提交进入工程审核。
网页端叫「第②步 定物料」；用 MCP 时由你代客户完成，**不需要客户登录官网**。

#### 7a. 启动匹配（进入核对阶段）

1. `prepare_bom(order_id, idempotency_key)` 发起准备（解析 BOM、自动识别不贴、预检），
   `get_bom_prepare_status(order_id)` 轮询到完成。
2. **首次必做** `start_smart_match(order_id, idempotency_key)`：只有智能匹配成功，订单才从草稿进入 **BOM 核对阶段**（`BOM_MATCHING`）；
   之后 `get_order_detail` 确认状态为 `BOM_MATCHING`，才能做 7b 的逐行写入和 7f 的提交，否则会返回 409。
3. 之后需要重新匹配（例如刚改过表头映射）时，先告诉客户要重新智能匹配，再调用 `start_smart_match`。
   智能匹配只是**推荐**，不等于确认，每一行仍要按 7b 处理。

#### 7b. 逐行核对

`get_bom_match_status(order_id, with_quote=true)` 返回每一行的档位、原因、候选、价格和本行 `displayReceipt`。按档位处理：

| 行的情况 | 你要做什么 |
|----------|------------|
| 绿档（高置信度，写明 ✓型号一致 ✓封装一致 等） | 可以直接 `confirm_bom_row(action="CONFIRM", material_id=<推荐料>, ...)`，最后统一向客户汇总 |
| 黄档（有一个具体问题，带 `questionCode` 和选项） | **先问客户**这个问题；按答复确认推荐料（`CONFIRM`）或换料（`REPLACE`），都要带 `question_code` 和对应 `option_id`；所选物料不在选项里时，取该问题的「搜索 / 换一颗」类选项 |
| 红档（没有候选 / 信息不足） | **先问客户**：搜一颗（见 7c）、设为客供或设为不贴；MCP 暂不能把单行交给工程师匹配，客户需要时请其联系客服 |
| 系统判为不贴（`autoNoMount=true`） | 已处理；提交时要把这些行列给客户确认（见 7f） |
| 想不贴 / 恢复贴装 | **问客户后** `set_bom_row_mount(action="NO_MOUNT" 或 "MOUNT", ...)`；自动不贴的行要先 `MOUNT` 才能再确认用料 |
| 客户自己寄料 | **问客户后** `set_bom_row_supply(supply_action="MARK_CUSTOMER_SUPPLY", ...)`（系统自动不贴的行要先问客户并 `MOUNT`，再设客供）；取消用 `CANCEL_SUPPLY`（备料或采购已开始时会被拒，需联系客服） |

`confirm_bom_row` 参数：`order_id`、`bom_item_id`、`material_id`、`action`（`CONFIRM` 只用于本行推荐料；选别的候选或搜到的料一律 `REPLACE`）、
`display_receipt`、`idempotency_key`；行上已有推荐结论时还要带 `expected_decision_revision`（取自 `get_bom_match_status`）；黄档带 `question_code` / `option_id`。

> 每次写入后该行版本会变化，下一次写同一行前重新 `get_bom_match_status` 取新回执。
> 申请新建物料、拆位号、改配件角色、替换 BOM 文件目前不能通过 MCP 完成，遇到时告诉客户需联系客服。

#### 7c. 候选以外搜料

- `search_material(order_id, keyword, bom_item_id, package_name, brand_name, category)`：在晚成鸟物料库里搜（范围同网页换料）。
- `search_lcsc(order_id, item_id, code, idempotency_key)`：按立创 C 编码查；库里没有会联网导入。有调用频率和每日配额。
- 搜到合适的料后**先给客户看型号、品牌、封装、价格**，客户同意再 `confirm_bom_row(action="REPLACE", material_id=<搜到的料>)`。
  候选以外的料、替代料、网络导入未验证的料都不会被标为绿档。

#### 7d. BOM 表头映射确认

上传或建单时如果 BOM 的**数量 / 位号**列识别不确定，会返回待确认清单、样例行和确认指纹：

- **建单时**：把原表头和前几行样例给客户看，问清数量列、位号列分别是哪一列。客户认可系统识别 →
  `create_order(..., confirm=true, mapping_confirmation_fingerprint=<指纹>, mapping_confirmed_fields=<待确认清单里的全部字段>)`；
  客户指出识别错了 → 带 `explicit_field_mapping` 重新提交，拿到新的清单和指纹后再按同样方式确认。
- **建单后**（订单在草稿 / 核对阶段）：`get_bom_header_mapping` / `get_bom_original_headers` 查看，`preview_bom_header_mapping` 预览，
  问客户后 `save_bom_header_mapping(order_id, field_mapping, slot_revision, bom_revision, idempotency_key, confirm=true, mapping_confirmation_fingerprint, confirmed_fields)`。
  `slot_revision` / `bom_revision` 取自 `get_bom_header_mapping` 返回的 `slotRevision` / `bomRevision`。保存后不会自动重新匹配，需要时按 7a 再发起智能匹配；之前的行回执全部作废，重新读取。

#### 7e. DFM 预检

- `start_dfm_run(order_id, idempotency_key)` 跑完整预检（默认 3 条必选规则），`get_dfm_gate(order_id)` 看结论，`get_dfm_issues` 看明细。
- 门禁三态：`PASS` 可提交；`BLOCKED` 把原因告诉客户，通常要改文件或找工程师，不能提交；`REVIEW_REQUIRED` 表示有需要确认的警告。
- 警告明细：`get_dfm_issues(order_id, run_id)`，`run_id` 取自 `get_dfm_gate` 返回的报告 ID（或 `list_dfm_runs`）。逐条讲给客户，客户同意后在提交时带
  `dfm_warning_confirmation={run_id, expected_review_revision, confirmed=true}`（`expected_review_revision` 同样取自门禁 / 预览返回）。

#### 7f. 汇总并提交（甲级）

1. 全部行处理完后，先拉一次 `submit_bom` 预览（只读），再向客户汇总：绿 / 黄 / 红各多少行、换了哪些料、哪些不贴、哪些客供、预估金额（**估价，不是最终报价**：有库存按售价，无库存为预估）。**等客户明确说可以提交**再往下走。
2. `submit_bom(order_id, idempotency_key)` 预览：返回提交校验结果、DFM 门禁结论、估价、系统自动判为不贴的行 ID、`preview_token`。
   还有未核对的行时会列出来，回到 7b 处理。
3. 汇总里要把系统自动判为不贴的行（位号 + 原文）单列给客户确认。客户对汇总（含不贴、客供、换料、估价）同意后才执行：
   `submit_bom(order_id, confirm=true, preview_token, idempotency_key, auto_no_mount_item_ids=<预览给出的 ID 列表>, dfm_warning_confirmation=<如有>)`。
4. 提交后订单进入**待审核**，由晚成鸟工程与报价人员审核并给出正式报价；**审核报价后才需要付款**（Step 8）。
   预览后有任何一行被改动（包括客户在网页上改），执行会返回 409 和新预览，重新汇总给客户再提交。

### Step 8：确认订单与付款（报价审核通过后）

1. `get_order_detail(order_id)` 查状态与正式金额；状态显示待客户确认时：
   `confirm_order(order_id, idempotency_key)` 预览（应付金额、状态、收货地址），讲给客户，同意后带 `preview_token` 与 `confirm=true` 执行。
2. `get_order_gerber_quality(order_id)`：非纯 SMT 订单付款前必查；若 `NOT_MANUFACTURABLE`，**把 `customerIssues` 原样讲给客户**，
   客户同意继续时付款要带 `acknowledge_gerber_quality=true` 和 `gerber_quality_digest`（取自返回的 `gerberQualityDigest`；不得替客户默认同意）。
   `UNEVALUATED`（待评估）时稍后重查，不要当作通过。
3. `create_payment(order_id, payment_method="WECHAT" 或 "ALIPAY", idempotency_key, ...)` 先预览金额，客户同意后带 `preview_token`、`confirm=true` 执行，
   拿到付款二维码给客户扫码；`query_payment_status(payment_id)` 查到账。客户想换支付方式时先 `close_payment` 关闭未付单（同样先预览）。
   确认订单或付款若提示**收货地址**需要客户确认，把问题原样转述给客户、取得答复后再处理，不要自行代填。
4. **月结客户**不在线支付订单货款；**已有部分收款**的订单不能再在线发起，提示客户联系业务员。
5. 后续若有**补款单**：`list_order_supplements` 查看；月结客户用 `confirm_monthly_supplement` 逐笔确认，预付客户用 `pay_supplement` 取补款二维码（都按预览令牌流程）。
6. 缺料时晚成鸟会发缺料确认单：`list_shortage_confirmations` / `get_shortage_confirmation_detail` 查看，
   按客户意见用 `submit_shortage_shipment`（客户补寄）、`choose_shortage_handling`（委托采购或换替代料）、`withdraw_shortage_handling`（撤回）处理。

---

## Step 9：返单流程

对历史订单快速返单，无需重新上传文件和配置工艺。

**操作**: `create_repeat_order`

**必传**: `original_production_code`（原订单生产代号，从 `get_order_detail` 获取）

**可选**:

| 参数 | 说明 |
|------|------|
| `pcb_quantity` | 新 PCB 数量（不传则沿用） |
| `smt_quantity` | 新 SMT 数量（不传则沿用） |
| `dip_enabled` | 是否继续 DIP（false=停做，null/true=沿用） |
| `dip_quantity` | 新 DIP 数量 |
| `required_date` | 交期（ISO 格式，如 "2026-10-15T00:00:00"） |
| `use_same_bom` | 是否沿用原 BOM/文件（默认 true） |
| `remark` | 备注 |

**流程**:
1. 用户提供原订单号或生产代号
2. `get_order_detail(order_id)` 获取 `productionCode`
3. 询问是否调整数量/交期
4. `create_repeat_order(...)` 先预览（返单属甲级），讲给客户，同意后带 `preview_token`、`idempotency_key`、`confirm=true` 执行。
   若返回 `confirmation_required`（保留 SMT 但不再单独做钢网），先向客户转述，客户同意后才以 `confirm_smt_without_standalone_stencil=true` 重试
5. 自检（同 Step 6）；返单含 SMT 时同样走 Step 7 核对 BOM

---

## Step 10：草稿恢复流程

1. `list_order_drafts()` → 展示草稿列表
2. 用户选择一份草稿
3. 从草稿数据中提取参数，走 Steps 1-5 正常创建
4. 创建成功后 `delete_order_draft(draft_id)` 清理（删除类先预览，客户同意后带 `preview_token` 与 `confirm=true`）

---

## 开票流程（可选，订单完成后）

### 开票资料管理

| 操作 | MCP 工具 |
|------|----------|
| 查开票资料列表 | `list_billing_infos` |
| 查默认开票资料 | `get_default_billing_info` |
| 新建开票资料 | `create_billing_info(company_name, tax_number, invoice_type, ...)` |
| 修改开票资料 | `update_billing_info(billing_info_id, idempotency_key, company_name, tax_number, ...)`（逐字段传，不再接收整包对象） |
| 设默认 | `set_default_billing_info(billing_info_id)` |
| 删除 | `delete_billing_info(billing_info_id)`（先预览，客户同意后执行） |

**发票类型**: `NORMAL`=增值税普通发票 / `SPECIAL`=增值税专用发票（专票需银行信息）

### 开票申请

| 操作 | MCP 工具 |
|------|----------|
| 查可开票订单 | `get_invoiceable_orders` |
| 创建开票申请 | `create_invoice_application(invoice_type, billing_info_id, order_ids)`（先预览，客户同意后执行） |
| 查开票记录 | `list_invoice_applications` |
| 取消开票 | `cancel_invoice_application(application_id)`（先预览，客户同意后执行） |

---

## 错误处理

| 错误 | 处理 |
|------|------|
| 401 未认证 | 引导用户完成 OAuth 登录 |
| 文件过大（>100MB） | 提示压缩或拆分 |
| 上传文件未识别 Gerber | 检查 zip 内文件命名，确保 .gbr/.gbl 等标准后缀 |
| 产品名为空 | 追问用户 |
| SMT > PCB | 提示调整数量关系 |
| DIP > SMT | 提示调整数量关系 |
| 手机号格式错 | 追问 11 位正确号码 |
| 想用优惠券 | 如实告知客户端 MCP 建单暂不支持直接使用优惠券 |
| 内网 URL 不可访问 | 改用 upload_order_file(file_base64=...) 或分块上传 |
| 409 内容已变更 / 回执或令牌失效 | 重新读取最新状态（`get_bom_match_status` / 重新预览），必要时重新问客户后再执行 |
| 同一幂等键内容不同被拒 | 这是一次新操作，换新的 `idempotency_key` |
| 订单不在可核对阶段 | 订单已提交或进入后续环节，BOM 不能再经 MCP 修改，告诉客户联系客服 |
| 立创查询超出配额 | 改用 `search_material` 库内搜索，或稍后再试 |
| 备料或采购已开始，客供变更被拒 | 告诉客户需联系业务员人工处理 |
| 月结或已部分收款不能在线付 | 提示客户联系业务员 |

---

## 关联工具速查

| 场景 | MCP 工具 |
|------|----------|
| 查我的地址 | `list_addresses` |
| 新建地址 | `create_address` |
| 修改 / 设默认地址 | `update_address` / `set_default_address` |
| 关闭未付支付单 | `close_payment` |
| 上传文件（统一入口） | `upload_order_file` |
| 大文件分块上传（>10MB 备选） | `start_chunked_upload` → `upload_file_chunk` → `complete_chunked_upload` |
| 创建订单 | `create_order` |
| 查订单详情 | `get_order_detail` |
| 查订单进度 | `get_order_timeline` |
| 查订单列表 | `list_orders` |
| BOM 准备 / 智能匹配 | `prepare_bom` / `get_bom_prepare_status` / `start_smart_match` |
| BOM 逐行核对 | `get_bom_match_status` → `confirm_bom_row` / `set_bom_row_mount` / `set_bom_row_supply` |
| 候选以外搜料 | `search_material` / `search_lcsc` |
| BOM 表头映射 | `get_bom_header_mapping` / `get_bom_original_headers` / `preview_bom_header_mapping` / `save_bom_header_mapping` |
| DFM 预检 | `start_dfm_run` / `get_dfm_gate` / `get_dfm_issues` |
| 提交 BOM 进入审核 | `submit_bom` |
| Gerber 质量（付款前） | `get_order_gerber_quality` |
| 付款 | `create_payment` / `query_payment_status` |
| 补款 / 缺料 | `list_order_supplements` / `pay_supplement` / `confirm_monthly_supplement` / `list_shortage_confirmations` |
| 确认订单 | `confirm_order` |
| 取消订单 | `cancel_order` |
| 返单 | `create_repeat_order` |
| 修改收货地址 | `update_order_shipping_address` |
| 保存草稿 | `save_order_draft` |
| 查草稿列表 | `list_order_drafts` |
| 删草稿 | `delete_order_draft` |
| 查可用优惠券（领券中心） | `list_available_coupons` |
| 领券 | `claim_coupon` |
| 我的优惠券 | `list_my_coupons` |
| 下单可用券 | `list_usable_coupons` |
| 查开票资料 | `list_billing_infos` |
| 新建开票资料 | `create_billing_info` |
| 查可开票订单 | `get_invoiceable_orders` |
| 申请开票 | `create_invoice_application` |
| 创建支付 | `create_payment` |
| 查支付状态 | `query_payment_status` |
| 查订单支付记录 | `get_payments_by_order` |
| 查原始 BOM | `get_original_bom` |
| 查匹配 BOM | `get_matched_bom` |
| 查我的资料 | `get_my_profile` |
| 查订单统计 | `get_order_statistics` |
