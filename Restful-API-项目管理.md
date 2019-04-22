系统以项目来组织文档的存储结构，一个项目事实上是存储系统中的一个文件夹，通常会放置于用户的主目录中。如果有分类，则以多层文件夹的形式来表示用户文档的类型，项目则存储于具体类型的文件夹中。因此，项目管理主要是针对文件夹的操作。
1. 支持的项目属性
    
    |属性名称|类型|允许缺失|描述|
    |---|---|---|---|
    |ID|string|否|项目标识符，用户范围内唯一，由系统怎么产生|
    |Type|string|否|项目类型，以全路径来表示|
    |Name|string|否|项目名称，用户的所有项目，名称不能相同|
    |home|string|否|项目所在文件夹名称，以用户主目录的相对位置来表示|
    |CreatedTime|Datetime|否|项目创建日期（时间）|
    |LastAccessed|Datetime|否|最新访问日期（时间），新创建的项目，该属性值与CreatedTime相同|
    |LastModified|Datetime|否|最近修改日期|
    |logo|string|是|项目图标文件名称，缺省时使用默认的项目图标，（尝试可设置大、中、小三种方法）|
    |ver|string|是|版本，备用属性|
    |description|text|是|注释，项目描述信息|
    |Label|string|是|标签，通常是项目所属的类型|
    |items|list|是|内容列表，可能包含文件和目录，参见文件管理部分|
1. 获取项目信息
    
    请求调用：`GET  /users/:userid/projects[/:projectid | ?id=xxxx]`
    
    请求参数：`:userid`=用户标识符；`:projectid | id`=项目标识符
    
    访问限制：没有携带身份认证信息时，返回给定用户的公开项目；携带身份认证信息时，返回给定用户的所有项目。
    
    返回结果：项目列表
    
    ```
    Status: 200 OK
    ------------------------------------
    {"projects": [{项目信息}, {项目信息}, ......]}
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
    