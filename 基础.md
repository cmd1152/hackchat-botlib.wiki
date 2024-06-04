*使用 hackchat-botlib 来在hackchat构建Bot是一个容易的事情，只需要你掌握nodejs的基础知识，就可以轻松构建*

# 连接服务器
首先，你需要通过下面方法引入这个库
```js
let Client = require("./HackChat-BotLib.js");
```
### 创建一个客户端并加入
你可以使用 `new Client("ws://xxxx")` 来创建一个新的hc客户端，然后通过在 onjoin 函数使用join方法来加入一个频道
```js
let Client = require("./HackChat-BotLib.js");
let client = new Client("wss://hack.chat/chat-ws");
let join_channel = "lounge";

client.onjoin = () => { 
  client.join({  //发送加入数据包
    channel: join_channel,
    nick: 'my_bot',
    password: '123456'
  })
  //也可以读取 client.joined 判断有没有加入频道
}
```
client.join 返回一个 布尔值 ，告诉你是否加入成功，但是如果出现Rate Limit，那么还是返回加入成功，如果要检查所有的加入，需在 `client.joinfailed` 函数处理，这个会传入失败的提示内容
### 加入失败
```js
client.joinfailed = (reason) => {
  console.log("加入失败",reason);
  client.close();
}
```
但是如果遇到验证码，那么会调用到 `client.oncaptcha`，你可以在 `client.oncaptcha` 使用 `client.chat('验证码')` 来通过验证码，但这一般不常用
```js
client.oncaptcha = () => {
  console.log("频道要求验证码！");
  client.close()
}
```
### 加入成功
加入成功后，会触发 `client.onjoined` 函数，你可以在这里写上机器人加入聊天室成功（但是如果锁房，那么也会识别为加入成功【加入到了炼狱】，这时候使用 `client.chat` 会变成emote，因为炼狱不能使用聊天功能，但是emote和私信是可以的）
```js
client.onjoined = () => {
  client.chat("Hello, world!");
  console.log("加入成功");
}
```
加入成功后，你可以使用 `client.chat(text,customId)` 来发送一个带有customID的消息，这可以让你通过 `client.updatemessage(customId,mode,text)` 来修改你的消息
|overwrite|append|prepend|complete|
|:-------:|:----:|:-----:|:------:|
|覆盖文本|添加文本到末尾|添加文本到前面|完成更新（这会让这个消息不能再被upDateMessage）|

建议使用 `client.getcustomId()` 来生成一个不重复的id

**注：`client.updatemessage`和`client.chat`都返回一个布尔值代表这个操作是否初步执行成功（如果出现了Rate Limit导致不能执行，那么还是会返回true）**
### 踢出检查
你可以设置`client.ping`的值来定时检查是否被踢出（这个值是一个布尔值，小于1000为1000），设置为0不检查，越大越久才检测到，越小越容易Rate Limit
```js
client.ping = 10000;
```
在发现频道发生改变（可能被踢出或者移动）后，`client.onchangechannel`会被触发（这个函数会传入新的频道）：
```js
client.onchangechannel = (channel) => {
  console.log("被踢出或者移动到了"+channel)
}
```
### 关闭连接
你可以使用 `client.close(reason（可选）)`来关闭客户端连接，其中的reason会被传递给 `client.onclose` 函数：
```js
client.onclose = (reason) => {
  console.log(`连接断开`,reason);
  process.exit(1);
}
client.close("test");
```
### 在线列表
你可以读取 `client.users` 和 `client.nicks` ，包含了详细的在线列表
`client.nick` 是机器人的名称（理论上实时更新）
#### client.users
这个数组包含了 `{nick:"xxx",trip:"xxx",hash:"xxx",color:"xxx",userid:"xxx",uType:"xxx",...}` 的用户信息内容，如果你连接的不是原生hc，那么可能失效
#### client.nicks
这个数组包含了在线列表中的所有用户名，你可以直接使用`.join(", ")`来快速转换为人类可读形式
#### client.nick
这个字符串储存了机器人目前的名称，使用正则表达式匹配，如果你连接的不是原生hc，那么可能失效