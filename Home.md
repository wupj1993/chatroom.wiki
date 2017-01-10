# 2017年1月10日
项目：chatroom
<br>
【开发】:完成私聊开发，目前界面粗糙，没有权限控制
<br>
【明日计划】:优化界面，开始引入spring security
<br>
【笔记】:目前私聊使用时用户id，但是后端不知道怎么用注解发送消息（@SendToUser）因为中间这个值默认他是使用session，
可是他变如何订阅是个问题，目前不懂。
` stompClient.subscribe('/single/' + userId + '/chat', function(message){
                showSingle(message);
            });`
