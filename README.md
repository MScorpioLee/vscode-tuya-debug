# 涂鸦联调助手

VS Code 本机扩展：智能生活扫码 → 家庭列表 → 选择设备 → DP 调试，并向 SSH 工作区中的 Codex 提供受限调用入口。

## 使用

1. 在 Mac 本机安装 VSIX，运行命令「涂鸦联调：打开调试面板」。远程 SSH 窗口也应把本插件安装在本机侧。
2. 点击扫码登录，用智能生活 App 扫码并在手机确认。
3. 选择家庭，再选择调试设备；插件读取该设备的 DP 定义和状态。
4. 使用 DP 行中的编辑器手动下发。只读 DP 没有下发入口。数值使用原始 DP 整数，界面同时显示 scale/unit；Raw 使用 HEX 字符串。
5. 在串口插件中选择「本机直连」或「SSH 映射」，然后在联调助手绑定对应通道。本机直连不需要 SSH；远端通道也可手动填写 NAS 日志绝对路径。
6. 需要远端 Codex 时，填写 SSH 配置中的主机别名并点击连接。只在连接期间维持一条 SSH，不做后台重连轮询。

账号会话存于 VS Code SecretStorage。工作区文件、日志和远端调用配置不包含云端账号 Cookie。

## NAS Codex 调用

连接后面板会显示实际命令，默认 CLI 路径是 `~/.local/share/tuya-debug/tuyactl.py`。

```bash
python3 ~/.local/share/tuya-debug/tuyactl.py status
python3 ~/.local/share/tuya-debug/tuyactl.py homes
python3 ~/.local/share/tuya-debug/tuyactl.py devices
python3 ~/.local/share/tuya-debug/tuyactl.py schema
python3 ~/.local/share/tuya-debug/tuyactl.py get
python3 ~/.local/share/tuya-debug/tuyactl.py events --follow --duration 60
python3 ~/.local/share/tuya-debug/tuyactl.py serial --follow --duration 60
```

下发示例（用实际 schema code 替换示例名，仅对界面当前选择的设备有效）：

```bash
python3 ~/.local/share/tuya-debug/tuyactl.py set --device '<当前设备ID>' --code '<DP code>' --value 'true'
```

控制请求只发送一次；超时后结果为未知，应先读设备反馈再决定是否重发。`accepted:true` 仅代表云端受理，不表示 MCU 或机构已执行。

完整步骤见 [使用说明](docs/使用说明.md)。

## 当前传输边界

- 本版通过新扫码会话调用 App 用户接口，未读取或复制现有 IDE 登录状态。
- DP 状态为每 3 秒云快照刷新；事件明确标记 `cloud_snapshot`，不是 MQTT 实时上报推送，也不能据此保证捕捉到所有短暂变化。
- App MQTT 客户端身份及开发者历史日志需要其他授权，本项目不包含厂商签名秘密或开发者登录凭据。
- 真实上报、固件处理及物理执行应结合串口日志与设备反馈判断。UART 仅打印日志时，插件不能凭空调用固件的 DP 上报函数。
- 账号区域可在 `tuyaDebug.region` 设置，默认中国。手机直连蓝牙等设备的可控制范围取决于 App/网关和云端能力。
- 使用的是本次核对的 IDE App 接口，不是官方已承诺稳定的第三方公共 API；服务变更后可能需要适配。独立扫码资格与全部产品功能不能仅凭接口存在作保证。

## 串口与断线

串口插件 0.9.0 提供共享 RX/TX 事件 API；联调助手只订阅数据，不重新打开设备。不提供共享 API 的已运行旧窗口，可通过现有 SSH 连接读取 NAS 日志文件。暂停 UI 跟随不停止串口。

远端入口仅通过 SSH 回环转发访问，凭据文件为当前用户私有，心跳过期或 SSH 断开即失效。关闭日志窗不停止串口通道；本插件停止远端入口也不停止独立的串口映射。

## 开发和验证

```bash
npm ci --ignore-scripts
npm test
npm run test:python
npm run package
```

模拟测试与无账号二维码测试不等同于真实账号、设备或烧录验收。实际验证结果见交付记录。
