1. 支持的项目属性
    
    |属性名称|类型|允许缺失|描述|
    |---|---|---|---|
    |id|string|否|项目标识符，用户范围内唯一|
    
1. 获取项目信息
    
    请求调用：`GET  /users/:userid/projects[/:projectid | ?id=xxxx]`
    
    请求参数：`:userid`=用户标识符；`:projectid | id`=项目标识符
    
    访问限制：没有携带身份认证信息时，返回给定用户的公开项目；携带身份认证信息时，返回给定用户的所有项目。
    
    返回结果：项目列表
    
    ```
    Status: 200 OK
    ------------------------------------
    [{项目信息}, {项目信息}, ......]
    ```
2. 新建项目
    
    请求调用：`POST  /users/:userid/projects`
    
    请求参数：`:userid`=用户标识符，携带新建的项目信息
    
    访问限制：访问时必须携带用户的身份信息
    
    返回结果：新建的项目信息
    
3. 修改项目信息
    
    请求调用：
        
    ```
    PUT   /users/:userid/projects[/:projectid | ?id=xxxx]
    或
    PATCH /users/:userid/projects[/:projectid | ?id=xxxx]
    ```

    请求参数
    
    访问限制
    
    返回结果
    
4. 删除项目
    
    请求调用：`DELETE /users/:userid/projects{/:projectid | ?id=xxxx}`
    
    请求参数
    
    访问限制
    
    返回结果
    