#浏览某条消息
## 返回好友或未设置隐私用户的某条消息

###路径
>http://api.fanfou.com/statuses/show.[json|xml|rss]

###调用方法
>GET

###限制条件
>用户登录

###参数:

>id
>>作用: 指定需要浏览的消息id

>>格式: id=msg_id

>>字段说明: 必选

>format
>>作用: 当format=html时,返回消息中@提到的用户,网址等输出html链接

>>格式: format=html

>>字段说明: 可选

>callback
>>格式: callback=javascript函数名

>>作用: 当使用json格式时,生成的json对象将作为参数传给指定的javascript函数

>>字段说明: 可选

###返回结果

####成功

>HTTP Status Code

>>200 OK HTTP/1.1

>返回值

>>json格式
>>>json格式解释请见最下方示例

####失败

#####试图访问隐私用户的消息
>HTTP Status Code
>>403 Forbidden HTTP/1.1

>返回值

>>json格式

>>```javascript
{
"request":"/statuses/show.json?id=OkBUI7A90Ew",
"error":"中文."
}
```

>>```javascript
{
"request":"/statuses/show.json?id=OkBUI7A90Ew",
"error":"english."
}
```
