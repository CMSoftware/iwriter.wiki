&emsp;&emsp;文件管理依赖于项目来进行。
1. 获取文件信息
    
    请求调用：`GET  /users/:userid/:path/:projectid/files[/:fileid | ?id=xxxx]`
    
    请求参数：`:userid`=用户标识符，`：path`=项目存储位置，`:projectid`=项目标识符，`:fileid | xxxx`=文件标识符
    
    访问限制：返回给定用户项目的文件列表或指定的文件；以项目的可访问性来验证用户对指定项目的可访问性。
    
    返回结果：项目列表
    
    ```
    Status: 200 OK
    ------------------------------------
    {"files": [{文件信息}, {文件信息}, ......]}
    ```
2. 新建文件（仅创建文件的信息）
    
    请求调用：`POST  /users/:userid/:path/:projectid/files`
    
    请求参数：`:userid`=用户标识符，`：path`=项目存储位置，`:projectid`=项目标识符；
    
    访问限制：访问时必须携带用户的身份信息，以项目的可访问性验证用户是否可新建文件，新建文件
    
    返回结果：新建的项目信息
    ```
    Status: 200 OK
    ------------------------------------
    {"project": {项目信息}}
    ```
3. 修改文件信息
    
    请求调用：
        
    ```
    PUT   /users/:userid/:path/:projectid/files[/:fileid | ?id=xxxx]
    或
    PATCH /users/:userid/:path/:projectid/files[/:fileid | ?id=xxxx]
    ```

    请求参数：`:userid`=用户标识符，`：path`=项目存储位置，`:projectid`=项目标识符，`:fileid | xxxx`=文件标识符；携带修改前后的文件信息
    
    访问限制：访问时必须携带用户的身份信息，以项目的可访问性验证用户是否可修改文件
    
    返回结果：修改后的项目信息
    ```
    Status: 200 OK
    ------------------------------------
    {"project": {项目信息}}
    ```    
4. 删除文件（包括文件的内容会被一并删除）
    
    请求调用：`DELETE /users/:userid/:path/:projectid/files[/:fileid | ?id=xxxx]`
    
    请求参数：`:userid`=用户标识符，`：path`=项目存储位置，`:projectid`=项目标识符，`:fileid | xxxx`=文件标识符
    
    访问限制：访问时必须携带用户的身份信息，只有属主可删除文件。
    
    返回结果：
    ```
    Status: 200 OK
    ------------------------------------
    {"message": "OK"}
    ```
2. 上传文件（文件已存在时，新文件会覆盖旧文件）
    
    请求调用：`POST  /users/:userid/:path/:projectid/upload`
    
    请求参数：`:userid`=用户标识符，`：path`=项目存储位置，`:projectid`=项目标识符；
    
    访问限制：访问时必须携带用户的身份信息，以项目的可访问性验证用户是否可上传文件
    
    返回结果：新建的项目信息
    ```
    Status: 200 OK
    ------------------------------------
    {"url": "文件访问地址"}
    ```
5. 下载文件
    
    请求调用：`GET /users/:userid/:path/:projectid/download[/:fileid | ?id=xxxx]`
    
    请求参数：`:userid`=用户标识符，`：path`=项目存储位置，`:projectid`=项目标识符，`:fileid | xxxx`=文件标识符
    
    访问限制：访问时必须携带用户的身份信息，以项目的可访问性验证用户是否可下载文件
    
    返回结果：文件