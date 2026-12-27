# 8080 `/v1.0/*` API 清单（前端 bundle 提取 67 个 + 实测标注）

> 来源 `umi.33336036.js` 解码后的`assets/umi.decoded.js`；实测状态来自 `api_samples/api_responses.json`。

## 定向招募（16）

| API                                       | 本轮实测                |
| ----------------------------------------- | ------------------- |
| `/v1.0/recruitment/apply`                 | 未实测                 |
| `/v1.0/recruitment/cancel`                | 未实测                 |
| `/v1.0/recruitment/close_alert`           | 未实测                 |
| `/v1.0/recruitment/get_applied_status`    | POST 200 OK / 168B  |
| `/v1.0/recruitment/info`                  | 未实测                 |
| `/v1.0/recruitment/maintenance/apply`     | 未实测                 |
| `/v1.0/recruitment/maintenance/cancel`    | 未实测                 |
| `/v1.0/recruitment/maintenance/info`      | GET 200 OK / 73B    |
| `/v1.0/recruitment/reaudit`               | 未实测                 |
| `/v1.0/recruitment/recommend_auto`        | 未实测                 |
| `/v1.0/recruitment/recommend_auto_cancel` | 未实测                 |
| `/v1.0/recruitment/recommend_me`          | 未实测                 |
| `/v1.0/recruitment/recommend_quit`        | 未实测                 |
| `/v1.0/recruitment/result`                | 未实测                 |
| `/v1.0/recruitment/result_info`           | GET 200 OK / 87504B |
| `/v1.0/recruitment/switch`                | 未实测                 |

## 设备检测（6）

| API                                 | 本轮实测             |
| ----------------------------------- | ---------------- |
| `/v1.0/netdetect/diskCheck/apply`   | 未实测              |
| `/v1.0/netdetect/diskCheck/result`  | GET 200 OK / 64B |
| `/v1.0/netdetect/ikuai/apply`       | 未实测              |
| `/v1.0/netdetect/ikuai/result`      | GET 200 OK / 77B |
| `/v1.0/netdetect/packetloss/apply`  | 未实测              |
| `/v1.0/netdetect/packetloss/result` | GET 200 OK / 77B |

## 设备/网络/带宽（25）

| API                                    | 本轮实测                    |
| -------------------------------------- | ----------------------- |
| `/v1.0/devices/active`                 | 未实测                     |
| `/v1.0/devices/bandwidth_conf`         | 未实测                     |
| `/v1.0/devices/bind`                   | 未实测                     |
| `/v1.0/devices/del_bandwidth_conf`     | 未实测                     |
| `/v1.0/devices/dhcp`                   | 未实测                     |
| `/v1.0/devices/export_bandwidth/get`   | GET 404 Not Found / 18B |
| `/v1.0/devices/export_bandwidth/set`   | 未实测                     |
| `/v1.0/devices/get_allow_pubip_access` | GET 200 OK / 43B        |
| `/v1.0/devices/get_bandwidth`          | GET 200 OK / 75B        |
| `/v1.0/devices/get_info`               | GET 200 OK / 278B       |
| `/v1.0/devices/get_ip_info`            | GET 200 OK / 150B       |
| `/v1.0/devices/get_nic_info`           | GET 200 OK / 421B       |
| `/v1.0/devices/is_activate`            | GET 200 OK / 26B        |
| `/v1.0/devices/migrate`                | 未实测                     |
| `/v1.0/devices/multpppoe/info`         | 未实测                     |
| `/v1.0/devices/multpppoe/line_restart` | 未实测                     |
| `/v1.0/devices/multpppoe/setconf`      | 未实测                     |
| `/v1.0/devices/multpppoe/start`        | 未实测                     |
| `/v1.0/devices/multpppoe/status`       | GET 200 OK / 3216B      |
| `/v1.0/devices/multpppoe/stop`         | 未实测                     |
| `/v1.0/devices/sellcheck`              | 未实测                     |
| `/v1.0/devices/set_allow_pubip_access` | 未实测                     |
| `/v1.0/devices/set_static_ip`          | 未实测                     |
| `/v1.0/devices/status`                 | GET 200 OK / 1626B      |
| `/v1.0/devices/verify_migration`       | 未实测                     |

## 磁盘（2）

| API                     | 本轮实测              |
| ----------------------- | ----------------- |
| `/v1.0/disk/formatting` | 未实测               |
| `/v1.0/disk/info`       | GET 200 OK / 225B |

## 设备操作（5）

| API                              | 本轮实测 |
| -------------------------------- | ---- |
| `/v1.0/device_op/laptop_config`  | 未实测  |
| `/v1.0/device_op/reboot`         | 未实测  |
| `/v1.0/device_op/set_awake`      | 未实测  |
| `/v1.0/device_op/set_screen_off` | 未实测  |
| `/v1.0/device_op/shutdown`       | 未实测  |

## 日信息（2）

| API                         | 本轮实测             |
| --------------------------- | ---------------- |
| `/v1.0/daily/actual/info`   | GET 200 OK / 24B |
| `/v1.0/daily/complete/info` | 未实测              |

## 验证码/登录（3）

| API                          | 本轮实测 |
| ---------------------------- | ---- |
| `/v1.0/captcha/acquire`      | 未实测  |
| `/v1.0/captcha/verify`       | 未实测  |
| `/v1.0/login/validate_token` | 未实测  |

## PPPoE（3）

| API                 | 本轮实测             |
| ------------------- | ---------------- |
| `/v1.0/pppoe/start` | 未实测              |
| `/v1.0/pppoe/state` | GET 200 OK / 37B |
| `/v1.0/pppoe/stop`  | 未实测              |

## 节点组（4）

| API                               | 本轮实测 |
| --------------------------------- | ---- |
| `/v1.0/node_group/get_info`       | 未实测  |
| `/v1.0/node_group/get_nic_info`   | 未实测  |
| `/v1.0/node_group/get_oob_mgt_ip` | 未实测  |
| `/v1.0/node_group/set_info`       | 未实测  |

## 二维码（1）

| API               | 本轮实测              |
| ----------------- | ----------------- |
| `/v1.0/om/qrcode` | GET 200 OK / 176B |

## 全部路径

- `/v1.0/captcha/acquire`
- `/v1.0/captcha/verify`
- `/v1.0/daily/actual/info`
- `/v1.0/daily/complete/info`
- `/v1.0/device_op/laptop_config`
- `/v1.0/device_op/reboot`
- `/v1.0/device_op/set_awake`
- `/v1.0/device_op/set_screen_off`
- `/v1.0/device_op/shutdown`
- `/v1.0/devices/active`
- `/v1.0/devices/bandwidth_conf`
- `/v1.0/devices/bind`
- `/v1.0/devices/del_bandwidth_conf`
- `/v1.0/devices/dhcp`
- `/v1.0/devices/export_bandwidth/get`
- `/v1.0/devices/export_bandwidth/set`
- `/v1.0/devices/get_allow_pubip_access`
- `/v1.0/devices/get_bandwidth`
- `/v1.0/devices/get_info`
- `/v1.0/devices/get_ip_info`
- `/v1.0/devices/get_nic_info`
- `/v1.0/devices/is_activate`
- `/v1.0/devices/migrate`
- `/v1.0/devices/multpppoe/info`
- `/v1.0/devices/multpppoe/line_restart`
- `/v1.0/devices/multpppoe/setconf`
- `/v1.0/devices/multpppoe/start`
- `/v1.0/devices/multpppoe/status`
- `/v1.0/devices/multpppoe/stop`
- `/v1.0/devices/sellcheck`
- `/v1.0/devices/set_allow_pubip_access`
- `/v1.0/devices/set_static_ip`
- `/v1.0/devices/status`
- `/v1.0/devices/verify_migration`
- `/v1.0/disk/formatting`
- `/v1.0/disk/info`
- `/v1.0/login/validate_token`
- `/v1.0/netdetect/diskCheck/apply`
- `/v1.0/netdetect/diskCheck/result`
- `/v1.0/netdetect/ikuai/apply`
- `/v1.0/netdetect/ikuai/result`
- `/v1.0/netdetect/packetloss/apply`
- `/v1.0/netdetect/packetloss/result`
- `/v1.0/node_group/get_info`
- `/v1.0/node_group/get_nic_info`
- `/v1.0/node_group/get_oob_mgt_ip`
- `/v1.0/node_group/set_info`
- `/v1.0/om/qrcode`
- `/v1.0/pppoe/start`
- `/v1.0/pppoe/state`
- `/v1.0/pppoe/stop`
- `/v1.0/recruitment/apply`
- `/v1.0/recruitment/cancel`
- `/v1.0/recruitment/close_alert`
- `/v1.0/recruitment/get_applied_status`
- `/v1.0/recruitment/info`
- `/v1.0/recruitment/maintenance/apply`
- `/v1.0/recruitment/maintenance/cancel`
- `/v1.0/recruitment/maintenance/info`
- `/v1.0/recruitment/reaudit`
- `/v1.0/recruitment/recommend_auto`
- `/v1.0/recruitment/recommend_auto_cancel`
- `/v1.0/recruitment/recommend_me`
- `/v1.0/recruitment/recommend_quit`
- `/v1.0/recruitment/result`
- `/v1.0/recruitment/result_info`
- `/v1.0/recruitment/switch`
