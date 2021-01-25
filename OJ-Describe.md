## fjutacm
如果网站原域名无法打开，可以在 `.ojassistconfig.json` 里加入一项：
```json
        "baseUrl": "OJ目前可以访问的地址",
```
然后重新加载 VSCode。
最后的配置文件大概长这样：
```json
{
    "backend": "fjutacm",
    "credentials": {
        "username": "你的登录用户名",
        "password": "你的登录密码"
    },
    "baseUrl": "OJ目前可以访问的地址",
    "pathParseRule": {
        "contestProblem": "这里参考你以前的",
        "normalProblem": "这里也是参考你以前的"
    }
}
```