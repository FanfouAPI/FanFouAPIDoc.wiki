
#API Resources



##search

search 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/search.public-timeline">GET /search/public_timeline
</a></td>
<td>搜索全站消息(未设置隐私用户的消息)
</td>
</tr>

</table>


##blocks

blocks 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/blocks.ids">GET /blocks/ids
</a></td>
<td>获取用户黑名单id列表
</td>
</tr>

<tr>
<td><a href="wiki/blocks.blocking">GET /blocks/blocking
</a></td>
<td>获取用户黑名单列表
</td>
</tr>

<tr>
<td><a href="wiki/blocks.create">POST /blocks/create
</a></td>
<td>把指定id用户加入黑名单
</td>
</tr>

<tr>
<td><a href="wiki/blocks.exists">GET /blocks/exists
</a></td>
<td>检查用户是否被加入了黑名单
</td>
</tr>

<tr>
<td><a href="wiki/blocks.destroy">POST /blocks/destroy
</a></td>
<td>将指定id用户解除黑名单
</td>
</tr>

</table>


##users

users 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/users.show">GET /users/show
</a></td>
<td>返回好友或未设置隐私用户的信息
</td>
</tr>

</table>


##account

account 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/account.verify-credentials">GET/POST /account/verify_credentials
</a></td>
<td>检查用户名密码是否正确
</td>
</tr>

<tr>
<td><a href="wiki/account.update-location">POST /account/update_location
</a></td>
<td>通过 API 更新用户地理位置
</td>
</tr>

<tr>
<td><a href="wiki/account.update-profile-colors">POST /account/update_profile_colors
</a></td>
<td>通过 API 更新用户自定义颜色
</td>
</tr>

<tr>
<td><a href="wiki/account.update-profile-image">GET /account/update_profile_image
</a></td>
<td>通过 API 更新用户头像
</td>
</tr>

<tr>
<td><a href="wiki/account.update-profile-background-image">POST /account/update_profile_background_image
</a></td>
<td>通过 API 更新用户自定义背景图片
</td>
</tr>

<tr>
<td><a href="wiki/account.rate-limit-status">GET /account/rate_limit_status
</a></td>
<td>获取 API 限制
</td>
</tr>

<tr>
<td><a href="wiki/account.update-profile">POST /account/update_profile
</a></td>
<td>通过 API 更新用户资料
</td>
</tr>

<tr>
<td><a href="wiki/account.notification">GET /account/notification
</a></td>
<td>返回未读的mentsions, direct message 以及关注请求数量
</td>
</tr>

</table>


##saved-searches

saved-searches 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/saved-searches.create">POST /saved_searches/create
</a></td>
<td>收藏搜索关键字
</td>
</tr>

<tr>
<td><a href="wiki/saved-searches.destroy">POST /saved_searches/destroy
</a></td>
<td>删除收藏的搜索关键字
</td>
</tr>

<tr>
<td><a href="wiki/saved-searches.show">GET /saved_searches/show
</a></td>
<td>返回搜索关键字的详细信息
</td>
</tr>

<tr>
<td><a href="wiki/saved-searches.list">GET /saved_searches/list
</a></td>
<td>列出登录用户保存的搜索关键字
</td>
</tr>

</table>


##photos

photos 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/photos.user-timeline">GET /photos/user_timeline
</a></td>
<td>浏览指定用户的图片
</td>
</tr>

<tr>
<td><a href="wiki/photos.upload">POST /photos/upload
</a></td>
<td>上传图片
</td>
</tr>

</table>


##trends

trends 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/trends.list">GET /trends/list
</a></td>
<td>列出饭否热门话题
</td>
</tr>

</table>


##followers

followers 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/followers.ids">GET /followers/ids
</a></td>
<td>返回用户关注者的id列表
</td>
</tr>

</table>


##favorites

favorites 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/favorites.destroy">POST /favorites/destroy
</a></td>
<td>取消收藏指定消息(当前用户的收藏)
</td>
</tr>

<tr>
<td><a href="wiki/favorites.create">POST /favorites/create
</a></td>
<td>收藏消息(当前用户关注者和未设置隐私用户发出的消息)
</td>
</tr>

<tr>
<td><a href="wiki/favorites.list">GET /favorites/list
</a></td>
<td>浏览指定用户收藏消息(未设置隐私用户或登录用户好友)
</td>
</tr>

</table>


##friendships

friendships 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/friendships.create">POST /friendships/create
</a></td>
<td>添加用户为好友
</td>
</tr>

<tr>
<td><a href="wiki/friendships.destroy">POST /friendships/destroy
</a></td>
<td>取消关注好友
</td>
</tr>

<tr>
<td><a href="wiki/friendships.exists">GET /friendships/exists
</a></td>
<td>查询两个用户之间是否有follow关系 如果user_a关注user_b则返回 true, 否则返回false.
</td>
</tr>

<tr>
<td><a href="wiki/friendships.show">GET /friendships/show
</a></td>
<td>返回两个用户之间follow关系的详细信息
</td>
</tr>

</table>


##friends

friends 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/friends.ids">GET /friends/ids
</a></td>
<td>返回用户好友的id列表
</td>
</tr>

</table>


##statuses

statuses 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/statuses.destroy">POST /statuses/destroy
</a></td>
<td>删除制定的消息
</td>
</tr>

<tr>
<td><a href="wiki/statuses.friends-timeline">GET /statuses/friends_timeline
</a></td>
<td>显示指定用户好友的20条消息(未设置隐私用户和登录用户好友的消息)
</td>
</tr>

<tr>
<td><a href="wiki/statuses.public-timeline">GET /statuses/public_timeline
</a></td>
<td>显示20条随便看看的消息(未设置隐私用户的消息)
</td>
</tr>

<tr>
<td><a href="wiki/statuses.replies">GET /statuses/replies
</a></td>
<td>显示回复/提到指定用户的20条消息(未设置隐私用户和登录用户好友的消息)
</td>
</tr>

<tr>
<td><a href="wiki/statuses.followers">GET /statuses/followers
</a></td>
<td>返回用户的前100个关注者
</td>
</tr>

<tr>
<td><a href="wiki/statuses.update">POST /statuses/update
</a></td>
<td>发送消息
</td>
</tr>

<tr>
<td><a href="wiki/statuses.user-timeline">GET /statuses/user_timeline
</a></td>
<td>浏览指定用户已发送消息
</td>
</tr>

<tr>
<td><a href="wiki/statuses.friends">GET /statuses/friends
</a></td>
<td>返回用户的前100个好友
</td>
</tr>

<tr>
<td><a href="wiki/statuses.context-timeline">GET /statuses/context_timeline
</a></td>
<td>按照时间先后顺序显示消息上下文(好友和未设置隐私用户的消息)
</td>
</tr>

<tr>
<td><a href="wiki/statuses.show">GET /statuses/show
</a></td>
<td>返回好友或未设置隐私用户的某条消息
</td>
</tr>

</table>


##direct-messages

direct-messages 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="wiki/direct-messages.destroy">POST /direct_messages/destroy
</a></td>
<td>删除某条私信
</td>
</tr>

<tr>
<td><a href="wiki/direct-messages.new">POST /direct_messages/new
</a></td>
<td>发送私信
</td>
</tr>

<tr>
<td><a href="wiki/direct-messages.inbox">GET /direct_messages/inbox
</a></td>
<td>显示20条收件箱中的私信
</td>
</tr>

<tr>
<td><a href="wiki/direct-messages.sent">GET /direct_messages/sent
</a></td>
<td>显示20条发件箱中的私信
</td>
</tr>

</table>

