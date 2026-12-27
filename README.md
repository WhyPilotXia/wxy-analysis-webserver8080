# 8080 设备管理服务器与各标签页逻辑分析

## 1. 服务概况

| 项    | 值                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 监听   | `[::]:8080`（fd 11）、`[::]:18080`（fd 12）、`127.0.0.1:5982`（fd 10），同一进程 `activation` pid 266362                                                                                                                                                                                                                                                                                                                        |
| 启动   | `/xyapp/system/miner.plugin-activation.ipk/bin/activation /xyapp/system/miner.plugin-activation.ipk/conf/activation.conf`，父为 `activation_monitor`(266252)                                                                                                                                                                                                                                                          |
| 配置   | `activation.conf`：`listen_addr=0.0.0.0:8080`、`activated_report=1`、`data_report_url=http://isvip0xyajs.data.kuiniuca.com/o_app_log_info`、`mc_url=https://report-miner.onethingpcs.com/report/flume`、`tunnel_url=http://127.0.0.1:12334`、段 `[recruitment] refresh=10m report=6h syn=2m reinstall=72h timeout=96h`、`[business] bsy_max_count=200`、`[interactive] to_module=/v1/devices/network/syncconf interval=120` |
| 静态目录 | `/xyapp/system/miner.plugin-activation.ipk/html/`（index.html 8324 B）                                                                                                                                                                                                                                                                                                                                               |
| 日志   | `logs/activation.log`（14 MB）、`logs/activation_api.log`（117713 B，记录每条 HTTP 请求）                                                                                                                                                                                                                                                                                                                                      |
| 技术栈  | Umi + dva + Ant Design（React），入口 [`umi.33336036.js`](assets/umi.33336036.js)（963513 B）+ [`umi.dbee9bc0.css`](assets/umi.dbee9bc0.css)；业务页按需加载 [`p__Success__Success.e421ee4c.async.js`](assets/p__Success__Success.e421ee4c.async.js)（2189912 B）                                                                                                                                                                                                                                                                        |

[`activation_api.log`](assets/activation_api.log) 格式：`[时间] [INFO] [logger_middleware.go:93] <客户端IP> - [时间] [纳秒ID] <METHOD> <PATH> [map[参数]] [代理IP] <状态码> <耗时> <UA>`。

---

## 2. 前端架构与标签页机制

### 2.1 路由/页面

[`umi.33336036.js`](assets/umi.33336036.js) 是公共 bundle（含 67 个 `/v1.0/` API 定义、通用组件、错误码文案）；中文文案以 `\uXXXX` 转义存储（直接 grep 中文会 0 命中，需先解码，解码产物在 `assets/*.decoded`）。async chunk：

| chunk                             | 用途                                          |
| --------------------------------- | ------------------------------------------- |
| `p__Success__Success.*.async.js`  | **激活成功后的设备管理主页**（9 个标签页 + 全部业务逻辑，500 条中文文案） |
| `p__Activation.*.async.js`        | 设备激活页（激活码、验证码、定向激活码提示）                      |
| `p__Login__Login.*.async.js`      | 登录页                                         |
| `p__Migration.*.async.js`         | 已有设备迁移                                      |
| `layouts__BlankLayout.*.async.js` | 空布局                                         |
| `vendors.*.async.js`              | 第三方库                                        |

### 2.2 标签页切换

主页是 **state 驱动的标签切换**：`handleBtnClick(key)` / `switchTag(key)` 设置 tag，渲染时用 `"<key>"===t ? btnActive : ...` 决定高亮并挂载对应组件。从 `handleBtnClick("...")` 与其后紧跟的中文 label 提取出完整 **9 个标签**：

| key              | 中文标签  | 主要数据/操作                                     |
| ---------------- | ----- | ------------------------------------------- |
| `recruit`        | 定向招募  | 业务目录、申请状态、AI 推荐、一键上机、验收/清退、报备下线             |
| `info`           | 设备信息  | 设备基础信息、CPU/内存/IO、**磁盘状态表格**、性能建议            |
| `setting`        | 外网设置  | 静态 IP / DHCP / 公网访问开关                       |
| `networkSetting` | 网络配置  | 多线路拨号配置（PPPoE/静态/DHCP、批量导入模板）               |
| `pppoeStatus`    | 网络状态  | 多线路拨号状态、线路错误码与排查建议                          |
| `conf`           | 带宽配置  | 带宽配置增删改、出口带宽                                |
| `format`         | 磁盘格式化 | `/v1.0/disk/info` + `/v1.0/disk/formatting` |
| `ikuai`          | 设备检测  | 网络/丢包/磁盘检测（`netdetect/*`）                   |
| `operation`      | 设备操作  | 重启/关机/息屏/报备上下线/退出计划                         |

dva model 的 effects（`type:"activation/xxx"`）与 API 一一对应，例如 `activation/deviceStatus`、`activation/getMultPPPOEStatus`、`activation/getDiskInfo`、`activation/getDeviceInfo`。

### 2.3 请求签名

前端里有 `sign` 生成逻辑（`...; n.push("key=".concat(t)); var a=n.join("&"); return (0,l.default)({},e,{sign:(0,b.default)(a)})`），且 [`activation_api.log`](assets/activation_api.log) 里出现过 `GET / expire=... sign...` 形式的带签名入口 —— 云端/运维侧通过签名 URL 代理访问 8080 页面。

---

## 3. 九个标签页的数据源映射

### 3.1 定向招募 `recruit`

前端状态枚举（从 `W.PendingApply / Checking / NotPass / ForceQuit / TestPass / WaitForQuit / RestAutoAudit / IsMaintenance / CanApply / NotMatch / BestMatch / Applied` 等提取）与中文文案对应：

```text
审核中 / 审核通过 / 正在运行 / 检测异常，请重试 / 业务部署超时，请联系客服
审核不通过 / 重新验收不通过 / 已清退 / 预清退 / 重新验收中 / 请重新验收 / 报备下线
可加入 / 不匹配 / 最佳匹配 / 已申请 / 当前区域招募 / 全国区域招募 / 全部
```

筛选器：`K=[{label:"当前区域招募",value:"current"},{label:"全国区域招募",value:"national"},{label:"全部",value:"all"}]`；列表列：`业务名 / 配置要求 / 招募区域 / 匹配情况 / 查看`，查询条件 `bizId`、`recruitStatus`。

核心流程文案：一键报名（AI 检测后自动加入最佳推荐业务、3-5 天缓存部署期）、取消一键加入、一键切换、AI 推荐（"经检测您当前没有可报名业务…"、"检测结果基于…的设备状态"、"重新检测"）、风险提醒（不匹配仍继续报名的 3 条风险）、退出计划（退出原因：收益低/硬件故障/带宽异常/想更换业务/其它）、资源检测中（"可在定向招募业务处查看结果"）。

| API                                         | 实测                         | 作用                                                                                                                                                                        |
| ------------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /v1.0/recruitment/get_applied_status` | 200，168 B                  | 当前申请状态：`result.bizInfoList=null`、`recommendInfo{is_auto:false,has_recommend:false,success_num:0,fail_num:0,ts:0}`、`ts`                                                    |
| `GET /v1.0/recruitment/result_info`         | 200，**87817 B**            | 业务目录/招募结果（`{code,message,result{...}}`，与之前解析的 86 个可申请业务一致）                                                                                                                |
| `GET /v1.0/recruitment/maintenance/info`    | 200，73 B                   | `is_maintain:false, is_perform:false`（报备下线状态）                                                                                                                             |
| `GET /v1.0/daily/actual/info`               | 200，仅 `timestamp`（耗时 3.0s） | 日实际信息（云端代理，本机几乎无内容）                                                                                                                                                       |
| 其它（bundle 中定义）                              | —                          | `recruitment/{apply,cancel,switch,info,result,reaudit,recommend_auto,recommend_auto_cancel,recommend_me,recommend_quit,close_alert,maintenance/apply,maintenance/cancel}` |

`activation.conf` 的 `[recruitment] refresh=10m / report=6h / syn=2m / reinstall=72h / timeout=96h` 与日志中 `get_applied_status`、`result_info` 各 87 次（约 10 分钟一轮）吻合。

### 3.2 网络状态 `pppoeStatus`（用户重点）

| API                                             | 实测         | 内容                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------------------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /v1.0/devices/multpppoe/status`            | 200，3216 B | 顶层 `platform:xykj, version:5.5.28, sn, forwarding:false, runmode:host, errcode:0, totalline:2, convergeline:2, connectedline:2, errmsg:ok, ipv6:off, recordtime, redialtime`；`multidial[]` 每条含 `tag/proto/nic/macaddr/ipaddr/netmask/gateway/ipaddr6/prefixlen6/gateway6/dns1/dns2/status/errcode/errmsg/upspeed/downspeed/sentbytes/recvbytes/logicnic/practicnic/lineid/magicid/mtu/modifiedtime` 等 |
| `POST /v1.0/devices/multpppoe/get_network_conf` | 200，977 B  | `result.line_info[]`（两条，`nic=eth1/eth2`、`proto=dhcp`、空账号密码等）+ `network_type:dhcp`                                                                                                                                                                                                                                                                                                                     |
| `GET /v1.0/devices/get_nic_info`                | 200，421 B  | `eth0/eth1/eth2` 的 `name/speed/mac/ip[]/status/link/default`                                                                                                                                                                                                                                                                                                                                          |

前端把 `errcode` 映射成大量中文排查文案（在 [`umi.33336036.js`](assets/umi.33336036.js) 解码后可见）：拨号失败、获取 IP 失败、账号/密码错误、认证失败、网卡异常、`ping 公网失败，请确认该线路网络环境未禁用ping功能！`、线路自动修复中（15 分钟）、MAC 地址冲突/非单播、VLAN 与交换机配置、虚拟机需开启 MAC 地址欺骗等；并给出"确认以上都 OK 请稍等 15 分钟/1 小时再查看"的阶梯建议。`设置成功，请在【网络状态】中查看` 是 `setStaticConf`/`accountSubmit`/`setDhcpConf` 成功后的跳转提示。

### 3.3 磁盘状态（在 `info` 设备信息标签内）

**用户给的那组数据（测速时间 00:05:00、/dev/sdb hdd 6431/1620、300G/243G/81.0%、正常、序列号 `<16位SN>sdb`…）在前端对应 `T=[{title:E("名称"),dataIndex:"name",render: 磁盘序列号：t.sn}, … {title:E("状态"),dataIndex:"disk_status", 0→"正常" 否则"异常"}]` 这张表格，其数据来自 `GET /v1.0/devices/status` 的 `result.disk.disk_info[]`（`activation/deviceStatus`）。**

实测 `/v1.0/devices/status`（200，1626 B，耗时 3.01s）结构：

```json
{"nowtime":..., "cpu":[{modelname,mhz,cores,load1,load5,load15,usage,iowait} ×2],
 "mem":[{total,free,available} ×2],
 "disk":{"disk_info":[
   {"name":"/dev/sda","type":"hdd","raw_type":"","rand_read_iops":0,"rand_write_iops":0,
    "system_disk":true,"disk_status":0,"rand_read_bw":0,"rand_write_bw":0,
    "total":214748364800,"used":4323465216,"sn":"<16位SN>sda","err_msg":""},
   {"name":"/dev/sdb","type":"ssd","raw_type":"ssd","rand_read_iops":6431,"rand_write_iops":1620,
    "system_disk":false,"disk_status":0,"rand_read_bw":25,"rand_write_bw":6,
    "total":322118352896,"used":273810456576,"sn":"<16位SN>sdb","err_msg":""}],
  "timestamp":1798214700},
 "io":[{"sda":{device,rkbs,wkbs,r_await,w_await,svctm,util,sn},"sdb":{...}} ×2]}
```

前端列映射：`名称(name)` + `磁盘序列号(sn)` tooltip、`类型(type/raw_type)`、`4k读/写iops(rand_read_iops/rand_write_iops)`、`总空间(total)`、`已使用(used)`、`使用率(used/total)`、`状态(disk_status 0→正常)`、`等级`、性能建议（`iowait>=20%` → "磁盘负载过高，建议更换性能更好的硬盘，且机械盘不要和固态盘混用"）。

**当前实测 `raw_type` 已是 `ssd`**（用户 00:05 看到的是 `hdd`）：`/etc/xyapp/disk_info.json` 现为 `type:ssd, raw_type:ssd`，`allDiskInfos.json` 中 sdb 的 `raw_type:ssd`（`disk_type` 仍 `hdd`），`node.json` 的 `disks[0].raw_type` 也已 ssd —— 说明此前 `test_disk_push.py` 的 hdd→ssd 改动已生效并被 8080 接口读出。

相关但**不同**的接口，别混淆：

| API                                    | 标签             | 作用                                                                                                                             |
| -------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `GET /v1.0/disk/info`                  | 磁盘格式化 `format` | 返回 `{code,message,result:[{name,disk_type:"disk",size:"200G"/"300G",can_formatting:false,mount_path:""}]}`，**不含 iops/使用率/序列号** |
| `GET /v1.0/netdetect/diskCheck/result` | 设备检测 `ikuai`   | `{status:0,code:0,message:"success",timestamp:1798214700}`（测速时间）                                                               |
| `POST /v1.0/netdetect/diskCheck/apply` | 设备检测           | 触发"检测更新"（前端：检测 10~15 分钟、结束后到设备信息处查看磁盘数据；定向业务运行中禁止检测）                                                                           |
| `POST /v1.0/disk/formatting`           | 磁盘格式化          | 格式化                                                                                                                            |

---

## 4. 完整数据链与"云端为什么拉得到"

```text
本机文件
  /etc/xyapp/allDiskInfos.json   (disk_infos[]: disk_sn=SN+sda/sdb, disk_type/raw_type,
                                  total/used/free, rand_*_iops)
  /etc/xyapp/disk_info.json      (disk_info[]: type/raw_type/iops/disk_size/sn)
  /etc/xyapp/disk_iostat.json    (sda/sdb + dm-0..13 的 iostat)
  /xyapp/system/miner.plugin-sysprobe.ipk/data/node.json (base/nics/disks/lines/lines_v6)
        │
        ├─ activation 聚合 ──> GET /v1.0/devices/status (3.0s) ──> info 标签磁盘/CPU/内存/IO 表格
        ├─ activation ───────> GET /v1.0/devices/multpppoe/status ──> 网络状态标签
        ├─ activation ───────> GET /v1.0/recruitment/result_info ──> 定向招募业务目录
        └─ netprobe/agent ───> tunnel/syspress 等 ──> 云端其它通道
```

[`activation_api.log`](assets/activation_api.log) 里除本机 `192.168.64.1` 外，还有大量**外部/云端 IP** 直接访问 8080：

| IP                | 请求数 | 典型路径                                                                                                        |
| ----------------- | --- | ----------------------------------------------------------------------------------------------------------- |
| `123.183.235.187` | 63  | `GET / expire=… sign…`、`/v1.0/recruitment/get_applied_status`、`/v1.0/daily/actual/info`、`/v1.0/data_report` |
| `111.63.212.39`   | 53  | `/v1.0/devices/is_activate`、`/v1.0/recruitment/result_info`、`/v1.0/recruitment/get_applied_status`          |
| `116.132.218.156` | 49  | 静态资源 + 页面                                                                                                   |
| `10.140.0.153`    | 22  | `/v1.0/devices/get_info`、`/v1.0/devices/status`、`/v1.0/om/qrcode`                                           |
| `10.140.4.216`    | 13  | `/v1.0/recruitment/result_info`、`/v1.0/recruitment/get_applied_status`、`/v1.0/recruitment/maintenance/info` |
| `127.0.0.1`       | 19  | 本机 curl 探测                                                                                                  |

即**云端/运维侧通过带签名的代理入口主动调用 8080 的 `/v1.0/*` 接口取数**（`10.140.0.153` 明确拉过 `/v1.0/devices/status`）。这为之前"云端今日磁盘状态/网络状态/在线情况面板"提供了更直接的解释：云端可以直接从 8080 API 拉取聚合结果；`activation.conf` 的 `data_report_url`、`mc_url`、`[interactive] to_module=/v1/devices/network/syncconf` 也构成多条独立通路。

---


## 5. 标签页 → API 总表

| 标签                    | 读接口                                                                                                                                           | 写接口（bundle 中）                                                                                                                                                                      |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 定向招募 `recruit`        | `recruitment/get_applied_status`、`recruitment/result_info`、`recruitment/maintenance/info`、`daily/actual/info`、`devices/get_info`              | `recruitment/{apply,cancel,switch,result,reaudit,recommend_auto,recommend_auto_cancel,recommend_me,recommend_quit,close_alert,maintenance/apply,maintenance/cancel}`、`data_report` |
| 设备信息 `info`           | `devices/get_info`、`devices/status`、`devices/get_ip_info`、`devices/get_bandwidth`、`devices/export_bandwidth/get`、`netdetect/diskCheck/result` | `netdetect/diskCheck/apply`、`devices/set_allow_pubip_access`                                                                                                                       |
| 外网设置 `setting`        | `devices/get_ip_info`、`devices/get_allow_pubip_access`                                                                                        | `devices/set_static_ip`、`devices/dhcp`、`devices/set_allow_pubip_access`                                                                                                            |
| 网络配置 `networkSetting` | `devices/get_nic_info`、`devices/multpppoe/get_network_conf`                                                                                   | `devices/multpppoe/setconf`、`start/stop/line_restart`、`set_static_ip`                                                                                                              |
| 网络状态 `pppoeStatus`    | `devices/multpppoe/status`、`devices/get_nic_info`                                                                                             | `pppoe/start`、`pppoe/stop`                                                                                                                                                         |
| 带宽配置 `conf`           | `devices/bandwidth_conf`、`devices/get_bandwidth`、`devices/export_bandwidth/get`                                                               | `devices/bandwidth_conf`、`devices/del_bandwidth_conf`、`devices/export_bandwidth/set`                                                                                               |
| 磁盘格式化 `format`        | `disk/info`                                                                                                                                   | `disk/formatting`                                                                                                                                                                  |
| 设备检测 `ikuai`          | `netdetect/{diskCheck,ikuai,packetloss}/result`                                                                                               | `netdetect/{diskCheck,ikuai,packetloss}/apply`                                                                                                                                     |
| 设备操作 `operation`      | `recruitment/maintenance/info`、`device_op/laptop_config`                                                                                      | `device_op/{reboot,shutdown,set_awake,set_screen_off}`、`recruitment/maintenance/{apply,cancel}`                                                                                    |

67 个 API 见 [`api清单.md`](api%E6%B8%85%E5%8D%95.md)。

---

## 6. 验证方法与复现

```bash
# 本机（或 8080 可达处）
curl -s -m 12 http://127.0.0.1:8080/v1.0/disk/info
curl -s -m 12 http://127.0.0.1:8080/v1.0/devices/status
curl -s -m 12 http://127.0.0.1:8080/v1.0/devices/multpppoe/status
curl -s -m 12 -X POST -H 'Content-Type: application/json' --data-binary '{}' \
     http://127.0.0.1:8080/v1.0/recruitment/get_applied_status
```

本轮已对 20 个只读接口完成实测（18 GET + 2 POST），原始响应在 [`api_samples/`](api_samples/)（[`api_responses.json`](api_samples/api_responses.json) 汇总 + 每接口独立 `.txt`）。

---

## 7. 证据索引

| 文件                                                                                     | 内容                           |
| -------------------------------------------------------------------------------------- | ---------------------------- |
| [`assets/index.html`](assets/index.html)                                                                    | 8080 入口页                     |
| [`assets/umi.33336036.js`](assets/umi.33336036.js) / `.decoded`                                                  | 公共 bundle（67 个 API、错误码、通用文案） |
| [`assets/p__Success__Success.e421ee4c.async.js`](assets/p__Success__Success.e421ee4c.async.js) / `.decoded`                            | 设备管理主页（9 标签、500 条中文文案、表格列定义） |
| `assets/p__Activation.*`、`p__Login__Login.*`、`p__Migration.*`、`layouts__BlankLayout.*` | 其它页面 chunk                   |
| [`assets/vendors.deeb7290.async.js`](assets/vendors.deeb7290.async.js)、`*.css`                                             | 依赖与样式                        |
| [`assets/activation_api.log`](assets/activation_api.log)                                                            | 8080 请求日志（外部 IP、路径、状态码、耗时）   |
| [`api_samples/api_responses.json`](api_samples/api_responses.json) + `*.txt`                                             | 20 个只读接口的实测响应                |
| [`api清单.md`](api%E6%B8%85%E5%8D%95.md)                                                                             | 67 个 API 分组与实测摘要             |
| [`screenshots/`](screenshots/)                                                                         | 三个重点标签页的界面截图（见 §8）           |

---

## 8. 标签页截图

三张界面截图放在 [`screenshots/`](screenshots/)，左侧都能看到完整的 **9 个标签按钮**（定向招募 / 设备信息 / 外网设置 / 网络配置 / 网络状态 / 带宽配置 / 磁盘格式化 / 设备检测 / 设备操作），与 §2.2 从 `handleBtnClick(key)` 提取的 key 一一对应；红色 Hot 角标挂在「定向招募」上，与前端 `p__Success__Success` chunk 里的 hot 图标一致。

### 8.1 设备信息（含磁盘状态）

![设备信息-磁盘状态](screenshots/01_设备信息_磁盘状态.png)

- 右侧自上而下是「CPU / 内存 / 磁盘」三块，对应 `GET /v1.0/devices/status` 的 `cpu[]`、`mem[]`、`disk.disk_info[]`（§3.3）。
- CPU：`类型 / load1 / load5 / load15 / 使用率(%) / iowait(%)`，两行分别是「当前值」与「晚高峰」；晚高峰 `iowait=24.52` 被标红，对应前端 `iowait>=20` 的"磁盘负载过高"建议。
- 内存：总内存 11.2GB，`剩余内存 / 使用率(%)` 当前值与晚高峰对比。
- 磁盘：测速时间 `2026-12-26 00:05:00`（即 `disk.timestamp=1798214700` / `netdetect/diskCheck/result` 的时间），列为 `名称 / 类型 / 4k读/写iops / 总空间(G) / 已使用(G) / 使用率(%) / 状态 / 等级`：`/dev/sdb` **ssd** `6431/1620` `300/255/85.0` 正常·较差；`/dev/sda` hdd `0/0` `200/4/2.0` 正常·极差。这里的 `/dev/sdb` 已显示为 **ssd**，与 §3.3 实测的 `raw_type:ssd` 一致；"较差"等级也和 `result_info` 里"随机读 iops 不满足要求，当前最低 6431，要求不低于 20000"的检测结论吻合。
- 名称列的 `?` tooltip 即前端 `磁盘序列号：t.sn`。

### 8.2 网络状态

![网络状态](screenshots/02_网络状态.png)

- 对应 `GET /v1.0/devices/multpppoe/status`（§3.2）：顶部「多拨设置教程」「账号数2个，拨号成功2条」即 `totalline=2 / convergeline=2 / connectedline=2`，刷新按钮带时间戳。
- 表格列 `IPv4 / 状态 / IPv6 / 下行速率 / 上行速率` 对应 `multidial[]` 的 `ipaddr / status("connected"→已连接) / ipaddr6 / downspeed / upspeed`；两条线路与实测 `line0/line1` 一致。

### 8.3 定向招募

![定向招募](screenshots/03_定向招募.png)

- 对应 §3.1：顶部「当前业务：智能调度业务」+ 刷新时间，下面是 `选择业务` / `选择招募状态` / `查询` / `重置` 筛选器（即 `bizId`、`recruitStatus` 与 `K=[当前区域招募/全国区域招募/全部]`）。
- 列表列 `业务名 / 配置要求 / 招募区域 / 匹配情况`，当前「暂无数据」，底部「立即加入」按钮 —— 与实测 `recruitment/get_applied_status` 的 `bizInfoList=null`、`recommendInfo.has_recommend=false` 一致。
- 左侧 9 个标签与 Hot 角标再次完整可见。

---

## 9. License

本仓库的分析文档、整理结论与采集样本采用 [GNU General Public License v3.0](LICENSE)（GPL-3.0）发布。

> 注：[`assets/`](assets/) 下的前端 bundle、CSS、[`activation_api.log`](assets/activation_api.log) 与 [`screenshots/`](screenshots/) 界面截图为分析所引用的上游原始材料，版权归原权利人所有，仅作研究与说明用途，不因本仓库的 GPL 授权而改变其权属。
