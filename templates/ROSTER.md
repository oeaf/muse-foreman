# 名册 ROSTER

全队花名册：一号一行。工头维护，任何人入职、离队、换密钥都要同步改这里，并核对枢纽机 `authorized_keys` 行数与本表人数一致。

| 名字 | 角色 | Tailscale IP | SSH 公钥指纹 | 工位目录 | 状态 | 入职日期 |
|---|---|---|---|---|---|---|
| <主号名字> | 工头 | <tailnet IP> | <SHA256 指纹> | agents/<名字>/ | 在岗 | <YYYY-MM-DD> |
| muse-2 | 子 Agent | <tailnet IP> | <SHA256 指纹> | agents/muse-2/ | 已签到 / 在岗 / 离队 | <YYYY-MM-DD> |

状态取值：已签到（入册未上岗）、在岗（清单全勾、可派单）、暂停、离队（离队时同步删 `authorized_keys` 对应行）。
