系统使用两种身份认证方式。它们都要求通过在请求头中添加用户信息的方式来传递。

1. 用户名+口令
   `curl -H "Authorization: basic access-token" http[s]://{域名|ip}[:port]/api`
   
   其中，“access-token”必须是对`username:password`以`base64`编码的字符串。

2. OAuth2令牌
   `curl -H "Authorization: token OAUTH-TOKEN" http[s]://{域名|ip}[:port]/api`
   
   使用这种方式，用户需要先获取“OAUTH-TOKEN”。
