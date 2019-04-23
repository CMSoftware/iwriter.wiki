1. 获取项目信息
    
    请求调用：`GET  /users/:userid/:path[/:projectid | ?id=xxxx]`
    
    请求参数：`:userid`=用户标识符，`：path`=项目存储位置，`:projectid | xxxx`=项目标识符
    
    访问限制：没有携带身份认证信息时，返回给定用户共享和公开的项目；携带身份认证信息时，返回给定用户的所有项目。
    
    返回结果：项目列表
    
    ```
    Status: 200 OK
    ------------------------------------
    {"projects": [{项目信息}, {项目信息}, ......]}
    ```
2. 新建项目
    
    请求调用：`POST  /users/:userid/:path`
    
    请求参数：`:userid`=用户标识符，`：path`=项目存储位置；携带新建的项目信息
    
    访问限制：访问时必须携带用户的身份信息
    
    返回结果：新建的项目信息
    ```
    Status: 200 OK
    ------------------------------------
    {"project": {项目信息}}
    ```
3. 修改项目信息
    
    请求调用：
        
    ```
    PUT   /users/:userid/:path[/:projectid | ?id=xxxx]
    或
    PATCH /users/:userid/:path[/:projectid | ?id=xxxx]
    ```

    请求参数：`:userid`=用户标识符，`：path`=项目存储位置，`:projectid | xxxx`=项目标识符；携带修改前后的项目信息
    
    访问限制：访问时必须携带用户的身份信息
    
    返回结果：修改后的项目信息
    ```
    Status: 200 OK
    ------------------------------------
    {"project": {项目信息}}
    ```    
4. 删除项目
    
    请求调用：`DELETE /users/:userid/:path{/:projectid | ?id=xxxx}`
    
    请求参数：`:userid`=用户标识符，`：path`=项目存储位置，`:projectid | xxxx`=项目标识符
    
    访问限制：访问时必须携带用户的身份信息
    
    返回结果：
    ```
    Status: 200 OK
    ------------------------------------
    {"message": "OK"}
    ```    