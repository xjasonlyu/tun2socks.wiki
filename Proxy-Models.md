## Supported proxy models

### Socks5

`-proxy socks5://<username>:<password>@server_host:port`

### Shadowsocks

`-proxy ss://method:password@server_host:port/<?obfs=http;obfs-host=xxx>`

or [SIP002](http://shadowsocks.org/en/wiki/SIP002-URI-Scheme.html)

`-proxy ss://base64_encode(method:password)@server_host:port/<?obfs=http;obfs-host=xxx>`

### Direct

`-proxy direct://`