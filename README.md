# zh04 hosts

SwitchHosts 远程订阅用的内网 hosts。后续所有 hosts 映射都走这套：先改笔记事实源，再把同一份正文发布到本仓库。

订阅地址：

```text
https://raw.githubusercontent.com/izhaong/zh04-hosts/main/hosts
```

国内如果 GitHub raw 不稳定，可用：

```text
https://fastly.jsdelivr.net/gh/izhaong/zh04-hosts@main/hosts
```

SwitchHosts 里新增远程方案，填上面任一地址，刷新后启用。不要再维护本地方案，也不要手工改系统 `/etc/hosts`。

文件内容是纯 hosts：`#` 注释行，以及 `IP 域名` 映射。全部内网名字指向 Tailscale 地址。
