#POST /account/update_profile_colors

通过 API 更新用户自定义颜色

##路径
	http://api.fanfou.com/account/update_profile_colors.[json|xml]

##调用方法
	POST


##条件限制
	需要登陆

##参数： 

###mode

- 作用: 当`mode=default`(默认)时,返回消息中用户信息包含用户自定义profile

- 格式: `mode=mode_str`

- 字段说明: 可选

###callback

- 格式: callback=javascript函数名

- 作用: 当使用json格式时,生成的json对象将作为参数传给指定的javascript函数

- 字段说明: 可选

###profile_background_color

- 作用：用户自定义背景颜色
- 格式：#FFFFFF;
- 字段说明：可选

###profile_text_color 

- 作用：用户自定义文字颜色 
- 格式：#FFFFFF;
- 字段说明：可选

###profile_link_color

- 作用：用户自定义链接颜色 
- 格式：#FFFFFF;
- 字段说明：可选

###profile_sidebar_fill_color

- 作用：用户自定义侧栏颜色 
- 格式：#FFFFFF;
- 字段说明：可选

###profile_sidebar_border_color 

- 作用：用户自定义侧栏边框颜色 
- 格式：#FFFFFF;
- 字段说明：可选

##返回值：

###成功
    #
返回用户信息

    - HTTP Status Code
        `200 OK HTTP/1.1`

    - 返回值

        * json格式
       
        返回 user json 格式参见 [[users/show]]
            

###失败

    - HTTP Status Code
        `401 Unauthorized HTTP/1.1`
