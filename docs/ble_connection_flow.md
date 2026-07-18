# BLE 连接流程与算法详解

本文档总结 `midea-ble-go` 中的蓝牙连接流程，覆盖 BLE 链路、三层帧结构、握手时序、密钥派生和加密算法。文中引用的代码实现主要位于：

- `internal/ble/ble.go`
- `internal/ac/discovery.go`
- `internal/ac/session.go`
- `internal/proto/frame.go`
- `internal/proto/handshake.go`
- `internal/proto/crypto.go`

## 1. 连接流程概览

1. 扫描设备：`ac.Scan` -> `ble.Scan`
2. 定位目标：`ac.Open` -> `ble.Locate`
3. 建立 BLE 物理连接：`ble.Dial`
4. 初始化会话：`ac.NewSession`
5. 握手阶段：`Session.Handshake`
6. 进入业务阶段：`biz` 业务帧收发
7. 保活与重连：`Session.startKeepalive`、`Session.ensureConnected`

## 2. BLE 层

### 2.1 Service / Characteristics

- Primary Service UUID: `0000FFA0-0000-1000-8000-00805F9B34FB`
- Write Characteristic: 包含 `FFA1` 的 UUID
- Notify Characteristic: 包含 `FFA2` 的 UUID

### 2.2 `locate` 与 `Dial`

`ble.Locate`:
- 先尝试缓存 `scanCache`
- 否则调用 `adapter.Scan`，查找目标 `UUID`
- 选取最长 `0x06A8` 广播 payload，确保含 MAC
- 调用 `buildAdvertisData(payload)` 重建 `AdvertisData`

`ble.Dial`
- 复用 `locate` 缓存地址
- 连接设备并发现服务
- 寻找 `FFA1` 和 `FFA2` 特征
- 启用通知 `notify.EnableNotifications(c.deliver)`
- 返回 `*ble.Conn` 作为 `Transport`

## 3. 三层帧结构

### 3.1 连接层 conn

```
AA 55 LEN SEQ TYPE BODY CHK
```

- `0xAA 0x55`：帧头
- `LEN = body.len + 4`
- `SEQ`：8-bit 序列号，初始随机 1..255，发送后自增
- `TYPE`: `T1=0x01`, `T2=0x02`, `T3=0x03`
- `CHK = checksumNeg(bytes[2:])`

实现：`EncodeConn` / `DecodeConn`。

### 3.2 安全层 security

```
CMD SEQ LEN BODY
```

- `CMD`: `C1=0x01`, `C2=0x02`, `C3=0x03`, `C4=0x04`
- `SEQ`：8-bit 序列号，单独自增
- `LEN`：body 长度

实现：`EncodeSecurity` / `DecodeSecurity`。

### 3.3 业务层 biz

```
TYPE LEN 00 BODY CHK
```

- `TYPE`：业务类型，此处 `BizTypeAC=32`
- `LEN = body.len + 4`
- `CHK = checksumNeg(bytes[0:len-1])`

实现：`EncodeBiz` / `DecodeBiz`。

## 4. 密钥与加密算法

### 4.1 rootKey 派生

```
rootKey = HKDF-SHA256(ikm=advertisData, salt=nil, info="midea_bleapp", len=16)
```

- `advertisData`：`0xAC || SN8 || MAC6(倒序)`
- `salt`：空
- `info`：字符串 `midea_bleapp`
- 输出 16 字节

实现：`DeriveRootKey`。

### 4.2 P-256 ECDH 与 sessionKey

```
myPri, myPub64 = CreateKeypair()
peerFull = 0x04 || peerPub64
sharedX = ECDH(myPri, peerFull)
sessionKey = SHA256(sharedX)[0:16]
```

- 曲线：P-256
- 公钥格式：64 字节 X||Y
- 输出 sessionKey 16 字节

实现：`CreateKeypair` / `DeriveSessionKey`。

### 4.3 AES-128-CCM 加密

```
nonce = random 8 bytes
ciphertext_tag = AES-128-CCM(key, nonce, plaintext, aad=nil, taglen=8)
output = nonce || ciphertext || tag
```

解密：分离 `nonce=blob[:8]`，`ctTag=blob[8:]`，使用同一 key 解开。

实现：`CipherMsg` / `DecipherMsg`。

## 5. 握手阶段

握手由 `Session.connect` 发起，并由 `Session.handleFrame` 响应。阶段顺序：`c1 -> c2 -> c3 -> biz`。

### 5.1 `c1`

- 发送内容：`openID6`（6 字节随机）
- 结构：`conn(t2, CipherMsg(rootKey, EncodeSecurity(C1, openID6, secSeq)))`
- 重发策略：`pumpC1` 每 `C1Interval=1500ms` 发送新帧，最多 15 次
- 设备正常返回 `c1 result=0` 表示继续握手

### 5.2 `c2`

- 发送内容：空 body
- 结构：`conn(t2, CipherMsg(rootKey, EncodeSecurity(C2, nil, secSeq)))`
- 设备返回 `peerPub64`（64 字节）
- 关键点：收到 `c2` 后生成本地 ECDH，并立即进入 `c3`
- 重发策略：同一帧 `pumpStep` 每 `StepInterval=1200ms` 发送，最多 8 次

### 5.3 `c3`

- 发送内容：`myPub64 || CipherMsg(sessionKey, advertisData)`
- 结构：`conn(t2, CipherMsg(rootKey, EncodeSecurity(C3, body, secSeq)))`
- 设备返回 `c3 result=1` 成功或 `0` 失败
- 失败原因：`sessionKey` 或 `advertisData` 校验不通过

### 5.4 进入业务阶段 `biz`

- 握手完成后，`s.phase = "biz"`
- 启动保活 `Session.startKeepalive`
- 自动发送初始查询 `BuildQueryFrame(1,0)`，填充状态缓存

## 6. `Session` 中的具体时序实现

### 6.1 `Session.connect`

- 调用 `s.dial(ctx)` 建立 BLE 链路
- 构造 `HandshakeState`
- 设定阶段 `s.phase = "c1"`
- 注册通知回调 `t.SetNotify(s.onRaw)`
- 休眠 `300ms` 后启动 `pumpC1`
- 等待 `s.hsResult` 或 `OpTimeout`

### 6.2 `Session.handleFrame`

- 解析 conn 层、security 层
- 根据 `Kind` 处理：
  - `c1` -> result=1 直接成功，否则进入 `c2`
  - `c2` -> 计算 sessionKey、构造 c3
  - `c3` -> 1 成功，0 失败
  - `biz` -> 解析状态帧并广播

### 6.3 `doBiz` 业务发送

- 业务帧通过 `hs.BuildBiz(BizTypeAC, applianceBiz)` 构造
- 发送后：
  - 第 1 次等待 `BizInterval=150ms`
  - 后续等待 `BizReplyWait=900ms`
- 最多重发 6 次，直到收到状态回包
- 该阶段每次重发都会产生新 `security.seq`

## 7. 业务命令与查询

### 7.1 query

- 发送 `BuildQueryFrame(order, 0)`
- 业务层 `type=32`，`body` 为空调查询帧

### 7.2 control

- `Session.Control` 先读取本地 `ACState` 缓存
- 对目标字段修改后构造控制帧 `BuildControlFrame`
- 发送完整控制帧
- 控制帧常见字段：开机、模式、温度、风速、扫风、ECO、强劲、蜂鸣

## 8. 重要算法字面量总结

- conn type：`T1=0x01`, `T2=0x02`, `T3=0x03`
- security cmd：`C1=0x01`, `C2=0x02`, `C3=0x03`, `C4=0x04`
- biz type：`BizTypeAC = 32`
- rootKey HKDF info：`"midea_bleapp"`
- AES-CCM nonce 长度：8
- AES-CCM tag 长度：8
- ECDH 曲线：P-256
- handshake 重发次数：`c1` 最多 15 次、`c2/c3` 最多 8 次、`biz` 最多 6 次
- 默认超时：`OpTimeout=30s`
- 默认保活：`Keepalive=8s`

## 9. 代码路径对应

- `internal/ble/ble.go`：BLE 扫描、定位、连接、特征发现、通知回调
- `internal/ac/discovery.go`：`Scan` / `Open` / `Probe`
- `internal/ac/session.go`：握手引擎、重发泵、业务收发、保活、重连
- `internal/proto/frame.go`：三层帧编码/解码
- `internal/proto/handshake.go`：握手状态机、c1/c2/c3/c4 构造、接收解析
- `internal/proto/crypto.go`：HKDF rootKey、ECDH sessionKey、AES-CCM 加解密
