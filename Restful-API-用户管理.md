1. 支持的用户属性
   
   1. 基本属性集
   
   |属性|类型|允许缺失|描述|
   | --- | --- | --- | --- |
   |id|string|否|用户ID，自动生成、一次设值的属性|
   |username|string|否|登录名称，全局唯一|
   |name|string|否|姓名|
   |email|string|否|电子邮箱，只允许绑定一个用户|
   |pic|string|是|头像文件名称|
   |QQ|string|是|QQ号，只允许绑定一个用户|
   |wechat|string|是|微信号，只允许绑定一个用户|
   |phone|string|是|手机号码，只允许绑定一个用户|
   |state|string|否|用户状态：注册/激活（正常）/锁定/注销|
   |works|int|否|作品数量，默认值为0|
   |fans|int|否|粉丝数量，默认值为0|
   |focus|int|否|关注数量，默认值为0|
   |token|string|是|授权token，不允许用户设值的属性|
   |timeout|datetime|是|授权超时时间，不允许用户设值的属性|
   
   2. 扩展属性集
   
   |属性|类型|可缺失|描述|
   |---|---|---|---|
   |学号|string|否|学生的学号|
   |就读院校信息|string|否|院校信息，JSON对象，中英文|
   |本科毕业论文|string|是|毕业论文题目等信息，JSON对象，中英文|
   |硕士毕业论文|string|是|毕业论文题目等信息，JSON对象，中英文|
   |博士毕业论文|string|是|毕业论文题目等信息，JSON对象，中英文|
   |文献库|string|是|文档，JSON对象|
1. 获取用户信息
   
   请求调用： `GET /users/:argv` 或 `GET /users?KEY=VALUE`
   
   请求参数：KEY = id|username|QQ|wechat|eMail|phone，:argv | VALUE = the value of key。请求参数对大小写敏感。
   
   访问限制：访问时必须附带身份认证信息。
   
   返回结果：
   ```
    Status: 200 Ok
   ------------------------------------
    {
      "id":"", username:"", "name","", ...
    }
   ```
   
1. 新建用户
   
1. 修改用户信息
   
1. 注销用户
   