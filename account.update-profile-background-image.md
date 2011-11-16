#POST /account/update_profile_background_image

通过 API 更新用户自定义背景图片

##路径
    http://api.fanfou.com/account/update_profile_background_image.[json|xml]

##调用方法
    POST

##条件限制
    用户登录

##参数： 

###mode

- 作用: 当`mode=default`(默认)时,返回消息中用户信息包含用户自定义profile

- 格式: `mode=mode_str`

- 字段说明: 可选

###callback

- 格式: callback=javascript函数名

- 作用: 当使用json格式时,生成的json对象将作为参数传给指定的javascript函数

- 字段说明: 可选

###image 

- 作用：指定上传背景图片
- 格式：
- 字段说明：必选

###tile

- 作用：指定是否平平铺
- 格式： `tile=true`
- 字段说明： 可选

##返回值：

###成功

返回用户信息

    - HTTP Status Code
        `200 OK HTTP/1.1`

    - 返回值

        * json格式
       
        返回 user json 格式参见 [[users.show]]
            

###失败

    - HTTP Status Code
        `401 Unauthorized HTTP/1.1`
