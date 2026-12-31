<div align="center">

<p align="right">
  <b>README 语言:</b>
  <a href="README.md">🇬🇧 English</a> |
  <a href="README_CN.md"><b>🇨🇳 简体中文</b></a>
  <br/>
  <b>📖 在线完整说明书 (ansv.net):</b>
  <a href="https://ansv.net/manuals/coil-architect-pro/zh">简体中文</a> |
  <a href="https://ansv.net/manuals/coil-architect-pro/zh-tw">繁體中文</a> |
  <a href="https://ansv.net/manuals/coil-architect-pro/en">English</a> |
  <a href="https://ansv.net/manuals/coil-architect-pro/ja">日本語</a> |
  <a href="https://ansv.net/manuals/coil-architect-pro/ko">한국어</a> |
  <a href="https://ansv.net/manuals/coil-architect-pro/de">Deutsch</a>
</p>

<img src="docs/images/ansv_logo.png" alt="ANSV Official Logo" width="128" />

# ⚡ ANSV Coil-Architect Pro | 官方使用说明书
### 微型执行器、潜望马达 (VCM)、触觉振动 (LRA) 与精密电磁阀专用线圈设计与电热仿真工作站 (2027)

[![Release](https://img.shields.io/badge/Release-2027-0284C7?style=flat-square&logo=github)](https://github.com/tonychen5577-tech/coil-architect/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0284C7?style=flat-square&logo=windows)](https://github.com/tonychen5577-tech/coil-architect)
[![License](https://img.shields.io/badge/License-Commercial%20%2F%207--Day%20Free%20Trial-059669?style=flat-square)](https://ansv.net)
[![Core](https://img.shields.io/badge/Core-Native%20Compiled-334155?style=flat-square)](https://ansv.net)
[![Official Site](https://img.shields.io/badge/Official%20Site-ansv.net-38BDF8?style=flat-square&logo=safari)](https://ansv.net)

<p align="center">
  <a href="https://apps.microsoft.com/detail/9NQHBW0QN2SV?hl=zh-cn&gl=CN"><img src="https://get.microsoft.com/images/zh-cn%20dark.svg" height="46" alt="从 Microsoft Store 获取" /></a>
</p>

<p align="center">
  <b>不做通用重型有限元，只做微型线圈专业解算：输入装配腔体限值与工艺参数，毫秒级反推最优排线方案与电热温升，提前拦截 DFM 干涉隐患。</b>
</p>

</div>

---

## 1. 软件定位与快速上手

### 1.1 解决什么工程痛点
在手机潜望式长焦镜头、自动对焦马达（VCM）、线性振动马达（LRA）、微型电磁阀与精密声学音圈研发中，线圈设计通常受限于**固定外壳腔体**、**驱动芯片电压/电流上限**以及**漆包线连续工作温升**。传统手工查表或 Excel 估算往往忽略了绕线张力拉伸减径、自粘胶层膨胀与非共面跳线壁厚，而通用三维有限元软件建模与改参耗时动辄数十分钟。

**ANSV Coil-Architect Pro** 采用解析几何拓扑与电-热耦合等效模型，实现**毫秒级闭式解算**：滑动参数即可实时刷新绕线截面、外廓尺寸、冷热态电阻、空心电感、温升及 DFM 制造公差判定。

<p align="center">
  <img src="docs/images/main_ui_v11_preview.png" alt="Coil-Architect Pro 主界面全景" width="95%" />
  <br>
  <em>图 1：ANSV Coil-Architect Pro 工作站界面 —— 参数输入、2D/3D 视图与 16 宫格工程指标同屏联动</em>
</p>

### 1.2 系统要求与安装运行
- **操作系统**：Windows 10 / Windows 11（64 位）
- **硬件配置**：Intel Core i3 及以上 / 4 GB 内存 / 300 MB 可用磁盘空间
- **屏幕适配**：支持 1080p 与 2K/4K 高分屏（125% / 150% / 200% DPI 缩放自适应）
- **获取方式**：
  1. **Microsoft Store（微软应用商店）**：搜索 `ANSV Coil-Architect Pro` 一键安装与自动更新；
  2. **绿色便携版**：从 [GitHub Releases](https://github.com/tonychen5577-tech/coil-architect/releases) 或 [ansv.net](https://ansv.net) 下载压缩包，解压后双击 `Coil-Architect-Pro.exe` 即可运行（无需安装 Python）。
- **创建桌面快捷方式**：首次打开后，点击右上角【ℹ️ 关于】→【创建桌面快捷方式】，可在桌面生成专属应用图标。

### 1.3 顶部全局工具栏与基础设置
顶部工具栏集成日常高频操作与全局偏好设置（所有偏好自动保存至本地，下次启动自动继承）：
- **项目名称录入**：输入工程代号（默认 `Coil-Architect`），将自动注入 `.ansvcoil` 工程文件、方案对比表及导出的 Excel 报表抬头。
- **官方示例算例库（Sample Library）**：内置典型 VCM、LRA 与微型电磁阀标准算例，新手可直接加载快速体验参数联动效果。
- **6 国语言即时切换**：支持 **简体中文、繁體中文、English、日本語、한국어、Deutsch** 6 种语言无缝切换，无需重启软件，主界面、所有弹窗、2D/3D 画布注释及导出的 Excel 报表均同步切换，且**100% 保留当前输入参数**。
- **深色 / 浅色双主题切换**：支持黑曜石深色工业主题与高对比浅色主题一键切换，适配实验室暗光调试与白天办公审图场景。

---

## 2. 线圈拓扑与几何参数输入

### 2.1 四大工业微型线圈形态
软件针对微特执行器最常见的 4 种线圈结构提供专用几何解析模型：

<p align="center">
  <img src="docs/images/coil_topologies_overview.png" alt="四大微型线圈拓扑全景" width="95%" />
  <br>
  <em>图 2：原生支持的 4 大主流微型电磁线圈工业形态</em>
</p>

| 线圈形态 | 典型应用场景 | 解决的关键工程问题 |
| :--- | :--- | :--- |
| **八角形线圈 (Octagonal)** | 旗舰潜望变焦马达 (VCM)、滚珠/悬丝 AF/OIS、潜望棱镜双向偏转机构 | 精确计算平边跨距 (`ID1/OD1`) 与 45° 对角跨距 (`ID2/OD2`)，防止八角拐角膨胀撞击磁钢。 |
| **跑道形线圈 (Racetrack)** | Sensor-Shift OIS、X 轴线性振动马达 (LRA)、超薄微缝扬声器音圈 | 校验大长宽比线圈固化后的长边外廓与大行程往复运动下的端部动态避让。 |
| **圆环形线圈 (Circular)** | 微型精密电磁比例阀/先导阀、汽车电子继电器、TWS 高保真动圈单元 | 精确核算自粘漆包线微观胶层累加外径 (`OD`) 与长时通电热平衡结温。 |
| **任意周长线圈 (Arbitrary / Rect)** | 折转棱镜俯仰防抖、折叠屏铰链微电机、微型可变光圈致动器 | 突破规则几何限制，直接输入 CAD 测得的内周长 (`C_in`) 与参考外包络推演成型壁厚。 |

### 2.2 自由参数模式 vs DFM 限高卡控模式
- **DFM 限高卡控模式（默认开启）**：在【工艺限制与 DFM】面板中设定腔体允许的外廓长宽上限（`Max_X` / `Max_Y`）、Z 轴限高（`Max_Z`）、驱动端电压上限及漆包线耐温等级，系统实时给出超限红绿灯判定。
- **自由参数设计模式（DFM Limits Off）**：当项目前期尚未确定结构边界、需要优先反推极限匝数或最低电阻时，可关闭 DFM 限制，在画布顶部直观显示当前处于「自由仿真模式」，方便快速探索参数极限。

### 2.3 工业级参数覆盖范围与高精度微调
- **绕线参数**：轴向匝数 **1 ~ 3000 匝**；径向层数 **0.5 ~ 300 层**（支持半层进出线）；支持 **正六方密排（HCP）** 与 **等数直交网格** 两种排线模式。
- **几何尺度**：内长 **0.2 ~ 500 mm**、内宽 **0.1 ~ 300 mm**；公称裸线径 **0.0100 ~ 3.5000 mm**（4 位小数 / 0.1 µm 精度）。
- **电热驱动**：测试驱动电流 **0 ~ 20,000 mA (20 A)**、电压限值 **0.1 ~ 120 V**；出厂米阻显示精度达 **5 位小数（0.00001 Ω/m）**。

---

## 3. 线材选型、异形线标准与来料验收

### 3.1 ANSV 工业级标准线材库
点击主界面线材选型按钮即可打开 **ANSV 工业级线材出厂标准库**，支持关键字模糊搜索，一键锁定公称裸径、最大外径、20℃ 千米电阻与线密度比（KM/KG）：
1. **纯铜标准系列**（69 档 · ANSV 实测出厂经验基准）；
2. **无氧纯铜系列 (OFC)**（69 档 · 高纯退火态无氧铜，电导率 101.7% IACS，直流电阻更低，与标准模具外径 100% 兼容）；
3. **15% 铜包铝轻量化系列 (CCAW)**（79 档 · 移动质量大幅降低约 59%，适合高谐振频响音圈/LRA）。

选用 ANSV 铜线后，主界面【导体电导率等级】下拉框仍可一键切换，用于瞬时比对普通纯铜与无氧纯铜（OFC）的阻值及温升差异；同时软件会自动拦截铜线与铝线规格之间的非法混切。

### 3.2 1UEW 标准线 vs 1UEW-SB 自粘线与称重双基准模型
软件默认启用复合自粘胶层计算，同时支持根据工艺在下拉框自由切换（`Std Self-Bonding`、`Thin/Heavy Self-Bonding`、`Grade 0/1/2/3 Non-SB` 或手动外径）：

| 对比维度 | 1UEW 标准非自粘线 | 1UEW-SB 复合自粘线（默认） |
| :--- | :--- | :--- |
| **结构与工艺** | 单层纯聚氨酯绝缘漆，必须依赖注塑骨架（Bobbin）绕制。 | 内层 UEW 绝缘底漆 + 外层 SB 热熔/醇溶胶，支持无骨架脱模空心绕线。 |
| **空间与重量** | 外径增量小（约 +0.003 mm），漆膜约占总重 1%。 | 单线截面积更大，需重点校验窄气隙 DFM；漆胶占比通常达 3%~5%（超微细线 >10%）。 |
| **热可靠性** | 取决于漆膜耐温等级（155°C / 180°C 等）。 | 需同步卡控外层自粘胶的**二次软化温度（130~170°C）**，防止高温散线。 |

- **称重双基准解耦模型**：原始规格表的 KM/KG 仅对应裸铜净重；软件将**裸铜质量**与**烘焙固化后的绝缘漆/自粘胶层质量**（内置 UEW/PEW/EIW/AIW/PIW/SB 实测固化密度）分别独立积分并累加。鼠标悬停在【线圈重量】指标卡上即可查看裸铜重、漆胶重、占比与成品含漆胶千米数。

### 3.3 异形扁线与方线（Flat Wire & Square Wire）工业标准
针对潜望 VCM、大推力音圈与超薄马达的高槽满率需求：
- **正交矩阵密排（`N = i × j`）**：按径向层数 `i` 与轴向匝数 `j` 严格正交排列，支持 **裸铜芯径 + 带漆外径双输入**；圆线切换至方线时自动继承尺寸以便直接对比占空比与电阻。
- **自动分级 R 角与尖角缩漆（`< 0.020 mm`）耐压预警**：
  - 大宽厚比超薄扁线（`W/H ≥ 2.5`）窄边自动判定为全圆边（`R = H/2`）；常规扁线与方线自动匹配流平圆角。
  - 当圆角 `R < 0.020 mm` 时，表面张力会导致四角缩漆变薄与电场集中，引擎按折减公式自动触发【尖角缩漆预警】：

```math
\mathrm{BDV}_{\mathrm{eff}} = \mathrm{BDV}_{\mathrm{nom}} \times \max\left(0.40,\ \left(\frac{R}{0.020}\right)^{0.6}\right)
```

<p align="center">
  <img src="docs/images/flat_wire_huaye_standards_preview.png" alt="ANSV 工业标准线材库" width="95%" />
  <br>
  <em>图 3：ANSV 工业标准线材库 — 纯铜、OFC 与 CCAW 选型及模糊检索</em>
</p>

### 3.4 多厂商自定义线材库与国标双向推导
- **四大厂商预设 + 个人自定义**：内置恒亚电工（Hengya）、益利素勒（Elektrisola）、ANSV 标准、中山精微（Jingwei）预设，并支持新建、克隆、编辑与批量导入/导出个人专属线规。
- **铜导率与米阻双向推导**：统一采用国标（GB）量纲（`mm` / `m` / `kg` / `Ω/m`）；输入出厂 20℃ 米阻可自动反推真实退火电导率（`% IACS`），反之输入电导率亦可自动计算理论米阻，方便互校。

<p align="center">
  <img src="docs/images/custom_wire_catalog_dialog.png" alt="多厂商自定义线材库管理器" width="95%" />
  <br>
  <em>图 4：多厂商自定义线材库管理器（支持拼音索引、4 位小数尺寸与 5 位小数米阻）</em>
</p>

<p align="center">
  <img src="docs/images/custom_wire_editor_dialog.png" alt="自定义线材规格编辑器" width="60%" />
  <br>
  <em>图 5：自定义线材规格编辑器 —— 铜导率与出厂米阻双向智能推导</em>
</p>

### 3.5 来料线材检验与实测反推工具
通过顶部工具栏打开【来料检验工具】，可针对供应商来料样本输入实测带漆外径、千分尺裸铜径、实测米阻或称重数据，快速反推出厂真实漆膜厚度与实际铜导率，判断来料是否符合设计批次要求，防止“标称合格但绕制爆框”的隐患。

---

## 4. 2D/3D 孪生视图、DFM 判定与电热解算

### 4.1 三视图可视化孪生画布
画布区提供三个实时联动的工程视图页签：
1. **2D 跑道外轮廓 (X-Y)**：直观展示线圈内/外轮廓、参考腔体边界与单边装配留隙。
2. **2D 截面与限高 (DFM)**：
   - 绘制符合 **ISO 129 规范** 的剖面尺寸线、基准特征符号与参考限高线（`Max_Z`）；
   - 支持 **非共面多层交错绕线与实际微观分层截面渲染**（可直观观察密排六方 HCP 交错、半层跳线落差与单边壁厚 `E`）；
   - 当选择 **八角形线圈** 时，支持在画布右上角一键切换 **平边截面（Flat Sec）** 与 **45° 对角截面（Diag Sec）**，分别校核 `OD1` 与更易超标的 `OD2`。
3. **3D 空间斜视 (Y-Space)**：以三维等轴测投影展示线圈实体与 `Max_X / Max_Y / Max_Z` 虚线装配笼，直观呈现 Y 向空间裕量（`ΔY` 及单边留隙）与 Z 向余量（`ΔZ`）。

<p align="center">
  <img src="docs/images/verify_iso_section_view.png" alt="ISO 129 标准截面图" width="90%" />
  <br>
  <em>图 6：符合 ISO 129 规范的 2D 截面与 DFM 装配限高判定视图</em>
</p>

<p align="center">
  <img src="docs/images/non_coplanar_winding_cross_section_zh.png" alt="实际微观分层截面图" width="95%" />
  <br>
  <em>图 7：非共面多层交错绕线计算模型与实际微观分层截面图</em>
</p>

### 4.2 16 宫格仿真指标与张力/电热物理模型
- **核心输出指标**：外廓长/宽/厚（`OL` / `OW` / `F`）、单边壁厚 `E`、总有效匝数 `N_tot`、平均单匝周长 `MLT`、总用线长 `L_tot`、20℃ 冷态电阻 `R20`、环境冷阻 `R_init`、电热耦合稳态热阻 `DCR_hot`、Wheeler 空心电感 `L`、安匝数 `AT`、所需端电压 `V_req`、稳态焦耳热功耗 `P`、线圈有效质量 `W`、漆包线占空比与纯铜填充率、稳态温升 `ΔT` 与最终结温 `T_final`。
- **物理细节**：
  - 引入 **张力拉伸减径修正系数（`η`）**，消除高速恒张力绕线导致的线径缩水与阻值偏大误差；
  - 将鼠标悬停在任意指标卡片或输入标签上，均可弹出对应物理公式与工程含义提示。
- **DFM 三态主动报警**：针对外廓尺寸、Z 轴限高、驱动端电压与漆包线耐温上限，系统实时给出绿色通过或红色超限预警。

---

## 5. 方案对比、工程文件与多语种报表导出

### 5.1 专有 `.ansvcoil` 算例工程文件
- **一键保存与 100% 复现**：点击【💾 保存算例】可将项目名称、拓扑选型、几何尺寸、线材参数、工况温度电流及 DFM 限值完整打包为仅数 KB 的 `.ansvcoil` 文件（同时兼容历史 `.ansv` 与 `.json`）。
- **双击极速唤醒**：软件在 Windows 中为 `.ansvcoil` 注册了专属图标，双击任意 `.ansvcoil` 文件即可直接启动工作站并还原完整算例，适合结构、电磁与绕线车间之间零误差协同。

<p align="center">
  <img src="docs/images/verify_project_name_and_status.png" alt="项目名称录入与算例保存载入" width="85%" />
  <br>
  <em>图 8：顶部项目名称录入与 .ansvcoil 算例工程文件保存/载入</em>
</p>

### 5.2 多方案横向对比矩阵
在调参过程中随时点击【📌 固化当前方案】，即可将候选方案写入底部对比矩阵：
- **双模窗口**：支持在主界面底部抽屉折叠查看，也可点击【⛶ 弹出大窗】分离为独立全屏评审大窗，从容对比 8~10 套方案；
- **基准偏差高亮（`Δ`）与一键还原**：可指定任意方案为基准（Baseline），其余方案自动高亮差值；双击或点击还原按钮即可瞬间将历史方案参数重新装回主界面；
- **方案持久化与分享**：支持将对比矩阵整体保存/读取为 `.ansvschemes` 文件，也支持一键复制制表符格式数据（直接粘贴到 Excel / Word）。

<p align="center">
  <img src="docs/images/comparison_matrix_window.png" alt="多方案横向比对与工程评审矩阵窗口" width="98%" />
  <br>
  <em>图 9：多方案横向比对与工程评审矩阵（独立大窗模式）</em>
</p>

### 5.3 6 国语言工程级 Excel 报表导出
点击【📊 导出仿真报告】或对比栏中的导出按钮，可输出结构规范的 **Excel 工程评审报告（`.xlsx`）**（同时支持 `.csv` / `.html`）：
- **全语言跟随**：导出的 Excel 工作簿会自动按照软件当前界面语言（简体中文 / 繁體中文 / English / 日本語 / 한국어 / Deutsch）生成完整本地化的工作表标题、5 大分节标题、全部参数名称、技术备注及 DFM 判定结论；
- **自动排版**：内置工程级表头样式、奇偶行着色、DFM 绿/红状态高亮及中英文字符自适应列宽，打开即可直接用于客户评审与归档。

---

## 6. 云端备份、在线更新与授权服务

### 6.1 免费云端静默防灾备份（自定义线材库）
- **实时静默同步**：在自定义线材库中新增、编辑、克隆或删除线规时，系统在保存本地的同时，自动在后台异步加密同步至云端；每次软件启动时自动核验拉齐。
- **本地容灾快照 + 租户隔离**：断网时自动保存本地加密快照 `cloud_wire_backup.snapshot`，恢复联网后自动补传；云端严格按机器码 / 授权指纹隔离存储，支持在【云端同步面板】中一键跨机恢复。

<p align="center">
  <img src="docs/images/cloud_wire_sync_dialog.png" alt="云端防丢失同步与本地镜像双保险面板" width="60%" />
  <br>
  <em>图 10：自定义线材库云端防灾备份与本地镜像双保险控制台</em>
</p>

### 6.2 OTA 在线检查更新与商业授权激活
- **OTA 在线更新**：点击【检查更新】即可检测服务端最新版本与增量/全量升级包，查看更新日志并一键下载升级。
- **7 天免费全功能试用**：首次安装自动开启 7 天免密全功能评估体验。
- **正式商业授权与资费**：
  - **个人与研发工程师（Microsoft Store 在线订阅）**：通过 [Microsoft Store](https://apps.microsoft.com/detail/9NQHBW0QN2SV?hl=zh-cn&gl=CN) 直接订阅，支持随时取消、同一 Microsoft 账户多台个人电脑同步：**月度专业版 `$9.99 / 月`**、**年度专业版 `$89.99 / 年`**（相当于 7.5 折，均含 7 天全功能免费试用）。
  - **企业多工位 / 涉密内网离线环境**：支持一机一码与专属离线授权方案，点击右上角【🛡️ 商业授权】或【ℹ️ 关于】复制硬件机器码（如 `COIL-XXXX-XXXX-XXXX-XXXX`），联系官方工程师（`support@ansv.net`）获取激活码粘贴即可秒级激活。

---

## 7. 技术支持与专属联系通道 (Contact Us)

如果您在使用 **Coil-Architect Pro** 过程中有任何技术疑问、定制开发需求、商业授权采购或微型执行器联合仿真/打样合作，欢迎联系 ANSV 工程团队：

<div align="center">

| 1. 📢 官方微信公众号 | 2. 💬 工程师专属微信咨询 | 3. 🌐 WhatsApp (International) |
| :---: | :---: | :---: |
| <img src="docs/images/qr_official_account.jpg" width="160" alt="官方公众号" /> | <img src="docs/images/qr_wechat_personal.png" width="160" alt="工程师微信" /> | <img src="docs/images/qr_whatsapp.png" width="160" alt="WhatsApp" /> |
| **公众号**：`ANSV微型执行器` | **微信号**：`ansv-net` | **WhatsApp**：`ansv_net` |
| 硬核电磁与多物理场一线实战复盘 | 一对一技术支持、商务授权与工程合作 | Global direct technical support for overseas & APAC partners |

</div>

- **官方网站**：[https://ansv.net](https://ansv.net)
- **GitHub 官方仓库**：[tonychen5577-tech/coil-architect](https://github.com/tonychen5577-tech/coil-architect)
- **技术支持与商务合作邮箱**：[support@ansv.net](mailto:support@ansv.net)

---

<div align="center">
  <sub>Copyright © 2027 ANSV Transmissions & Micro-Actuators Lab & ansv.net. All rights reserved. | 工业测控 · 仿真验证 · 追求卓越</sub>
</div>
