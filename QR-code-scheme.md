# 基本定义

采用 `base64` 且 [URL safe](https://zh.wikipedia.org/wiki/Base64#%E5%9C%A8URL%E4%B8%AD%E7%9A%84%E5%BA%94%E7%94%A8) 作为 scheme, 且不带 `padding` (没有末尾的等于号), 具体格式如下：

`
ssr://base64(host:port:protocol:method:obfs:base64pass/?obfsparam=base64param&protoparam=base64param&remarks=base64remarks&group=base64group&udpport=0&uot=0&ot_enable=0&ot_domain=base64domain&ot_path=base64path&dangerous_mode=false&client_id=52a12538-f1b8-4d4f-8497-780da88a148c)
`

其中, `base64pass` 及之前以 `:` 分隔的, 不可省略, 而 `/?` 及其后面的内容, 可按需要写上.

对 `over TLS` 的相关信息是 `ot_enable`, `ot_domain`, `ot_path`, `dangerous_mode`, `client_id`.

如果啓用 `dangerous_mode` 模式（ dangerous_mode 項存在且其值爲 `true`），則客戶端不再進行證書驗證，
這有可能遭到 中間人攻擊，但好處是免除了冗長的根證書文件的攜帶, 还能够编码成 QRcode 方便分享.

字段 `client_id` 是给 商业 overtls 服务端辨识 顾客用的，自建服务端不含这个， `client_id` 是一个 UUID 字符串。

字符串使用 `UTF8` 编码, 编码后必须以 `urlsafebase64` 编码，包括 密码、混淆参数、协议参数、备注、group、ot_domain、ot_path.

`udpport` 参数及 `uot` 目前没有使用, 也许永远不会使用了.

示例：
```
服务器IP： 127.0.0.1
端口： 1234
密码： aaabbb
加密： aes-128-cfb
协议： auth_aes128_md5
协议参数： （空）
混淆： tls1.2_ticket_auth
混淆参数： breakwa11.moe
备注： 测试中文
```
生成的带备注结果：
`
ssr://MTI3LjAuMC4xOjEyMzQ6YXV0aF9hZXMxMjhfbWQ1OmFlcy0xMjgtY2ZiOnRsczEuMl90aWNrZXRfYXV0aDpZV0ZoWW1KaS8_b2Jmc3BhcmFtPVluSmxZV3QzWVRFeExtMXZaUSZyZW1hcmtzPTVyV0w2Sy1WNUxpdDVwYUg
`

生成的不带备注的标准结果（结果唯一）：
`
ssr://MTI3LjAuMC4xOjEyMzQ6YXV0aF9hZXMxMjhfbWQ1OmFlcy0xMjgtY2ZiOnRsczEuMl90aWNrZXRfYXV0aDpZV0ZoWW1KaS8_b2Jmc3BhcmFtPVluSmxZV3QzWVRFeExtMXZaUQ
`

如果你生成的不带备注的结果结果与上面的不一致，那么请检查实现代码，否则可能导致部分环境下识别错误。

多链接组合
用于同时导入或导出多个链接使用

标准导出格式形如：
```
ssr://aaa
ssr://bbb
ssr://ccc
```
或者
```
ssr://aaa ssr://bbb ssr://ccc
```
即使用换行分隔或空格分隔，注意换行可能因平台不同而产生三种不同的换行格式

其它格式例如使用"|"作为分隔符，尽管多数客户端仍然能识别，但也不建议使用此格式，请不要以客户端能识别作为判断标准。
