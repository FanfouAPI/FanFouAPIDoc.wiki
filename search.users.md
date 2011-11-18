#GET /search/users

搜索全站用户(未设置隐私用户)

##路径

    http://api.fanfou.com/search/users.[json|xml]

##调用方法

    GET 

##参数：

###q

- 作用: 搜索关键词

- 格式: `q=query_word`

- 字段说明: 必选

###count

- 作用: 指定返回用户的数量, 默认为20

- 格式: `count=user_count`

- 字段说明: 可选, count 取值范围1至20

###page

- 作用: page用于指定返回结果的页码

- 格式: `page=page_id`

- 字段说明: 可选

###mode

- 作用: 当`mode=default`(默认)时,返回消息中用户信息包含用户自定义profile.`mode=lite`, profile不会包含在返回信息中

- 格式: `mode=[default|lite]`

- 字段说明: 可选

###format

- 作用: 当`format=html`时,返回消息中@提到的用户,网址等输出html链接

- 格式: `format=html`

- 字段说明: 可选

###callback

- 格式: `callback=javascript`函数名

- 作用: 当使用json格式时,生成的json对象将作为参数传给指定的javascript函数

- 字段说明: 可选

##返回结果

###成功

- HTTP Status Code

    `200 OK HTTP/1.1`

- 返回值

    * json格式

        返回一个由`user object`组成的数组，`user object`的格式参见[[users.show]]

            {
                user_0,
                user_1,
                user_2,
                user_3,
                user_4,
                ...
            }
