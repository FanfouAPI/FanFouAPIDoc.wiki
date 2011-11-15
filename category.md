#API Resources



##search

search related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td><a href="../users.show">GET /search/public_timeline</a>
</td>
<td>搜索全站消息(未设置隐私用户的消息)
</td>
</tr>

</table>


##blocks

blocks related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>GET /blocks/ids
</td>
<td>获取用户黑名单id列表
</td>
</tr>

<tr>
<td>GET:/blocks/blocking
</td>
<td>获取用户黑名单列表
</td>
</tr>

<tr>
<td>POST /blocks/create
</td>
<td>把指定id用户加入黑名单
</td>
</tr>

<tr>
<td>GET /blocks/exists
</td>
<td>检查用户是否被加入了黑名单
</td>
</tr>

<tr>
<td>POST /blocks/destroy
</td>
<td>将指定id用户解除黑名单
</td>
</tr>

</table>


##users

users related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>GET: /users/show
</td>
<td>返回好友或未设置隐私用户的信息
</td>
</tr>

</table>


##account

account related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>GET/POST: /account/verify_credentials
</td>
<td>检查用户名密码是否正确
</td>
</tr>

<tr>
<td>POST: /account/find_friends
</td>
<td>通过手机通讯录查找好友
</td>
</tr>

<tr>
<td>POST account/update_location
</td>
<td>更新用户地理位置
</td>
</tr>

<tr>
<td>POST: /account/update_profile_colors
</td>
<td>通过 API 更新用户自定义颜色
</td>
</tr>

<tr>
<td>GET: /account/update_profile_image
</td>
<td>通过 API 更新用户头像
</td>
</tr>

<tr>
<td>POST: /account/update_profile_background_image
</td>
<td>通过 API 更新用户自定义背景图片
</td>
</tr>

<tr>
<td>GET: /account/rate_limit_status
</td>
<td>获取 API 限制
</td>
</tr>

<tr>
<td>POST: /account/update_profile
</td>
<td>通过 API 更新用户资料
</td>
</tr>

</table>


##saved-searches

saved-searches related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>POST /saved_searches/create
</td>
<td>收藏搜索关键字
</td>
</tr>

<tr>
<td>POST: /saved_searches/destroy
</td>
<td>删除收藏的搜索关键字
</td>
</tr>

<tr>
<td>GET: /saved_searches/show
</td>
<td>返回搜索关键字的详细信息
</td>
</tr>

<tr>
<td>GET /saved_searches/list
</td>
<td>列出登录用户保存的搜索关键字
</td>
</tr>

</table>


##photos

photos related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>GET /photos/user_timeline
</td>
<td>浏览指定用户的图片
</td>
</tr>

<tr>
<td>POST /photos/upload
</td>
<td>上传图片
</td>
</tr>

</table>


##trends

trends related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>GET /trends/list
</td>
<td>列出饭否热门话题
</td>
</tr>

</table>


##followers

followers related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>GET: /followers/ids
</td>
<td>返回用户关注者的id列表
</td>
</tr>

</table>


##favorites

favorites related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>POST /favorites/destroy
</td>
<td>取消收藏指定消息(当前用户的收藏)
</td>
</tr>

<tr>
<td>POST /favorites/create
</td>
<td>收藏消息(当前用户关注者和未设置隐私用户发出的消息)
</td>
</tr>

<tr>
<td>GET /favorites/list
</td>
<td>浏览指定用户收藏消息(未设置隐私用户或登录用户好友)
</td>
</tr>

</table>


##friendships

friendships related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>POST:/friendships/create
</td>
<td>添加用户为好友
</td>
</tr>

<tr>
<td>POST /friendships/destroy
</td>
<td>取消关注好友
</td>
</tr>

<tr>
<td>GET:/friendships/exists
</td>
<td>查询两个用户之间是否有follow关系 如果user_a关注user_b则返回 true, 否则返回false.
</td>
</tr>

<tr>
<td>GET:/friendships/show
</td>
<td>返回两个用户之间follow关系的详细信息
</td>
</tr>

</table>


##friends

friends related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>GET: /friends/ids
</td>
<td>返回用户好友的id列表
</td>
</tr>

</table>


##statuses

statuses related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>POST: /statuses/destroy
</td>
<td>##路径
</td>
</tr>

<tr>
<td>GET /statuses/friends_timeline
</td>
<td>显示指定用户好友的20条消息(未设置隐私用户和登录用户好友的消息)
</td>
</tr>

<tr>
<td>GET /statuses/public_timeline
</td>
<td>显示20条随便看看的消息(未设置隐私用户的消息)
</td>
</tr>

<tr>
<td>GET /statuses/replies
</td>
<td>显示回复/提到指定用户的20条消息(未设置隐私用户和登录用户好友的消息)
</td>
</tr>

<tr>
<td>GET: /statuses/followers
</td>
<td>返回用户的前100个关注者
</td>
</tr>

<tr>
<td>POST /statuses/update
</td>
<td>发送消息
</td>
</tr>

<tr>
<td>GET /statuses/user_timeline
</td>
<td>浏览指定用户已发送消息
</td>
</tr>

<tr>
<td>GET: /statuses/friends
</td>
<td>返回用户的前100个好友
</td>
</tr>

<tr>
<td>GET /statuses/context_timeline
</td>
<td>按照时间先后顺序显示消息上下文(好友和未设置隐私用户的消息)
</td>
</tr>

<tr>
<td>GET /statuses/replies
</td>
<td>参见[[Status Replies]](/status/replies)
</td>
</tr>

<tr>
<td>GET: /statuses/show
</td>
<td>返回好友或未设置隐私用户的某条消息
</td>
</tr>

</table>


##direct-messages

direct-messages related apis.

<table>
<tr>
<td>
</td>
<td>
</td>
</tr>

<tr>
<td>POST: /direct_messages/destroy
</td>
<td>删除某条私信
</td>
</tr>

<tr>
<td>POST /direct_messages/new
</td>
<td>发送私信
</td>
</tr>

<tr>
<td>GET /direct_messages/inbox
</td>
<td>显示20条收件箱中的私信
</td>
</tr>

<tr>
<td>GET /direct_messages/sent
</td>
<td>显示20条发件箱中的私信
</td>
</tr>

</table>
