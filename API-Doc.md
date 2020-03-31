# API 接入文档

# 发送消息

### 发消息url为 https://ex-api.botorange.com/message/send

发送POST请求，请求数据为json格式，如下
```
{
    “chatId”: “bcdw2j234ko1”,
    “token”: “abcd”,
    “messageType”: 1, // MessageType, check below
    “payload”: {
        “text”: “Hello World”
    }
}
```

返回格式如下
```
{
    “code”: 0,
    “message”: “”
}
```

`chatId`为系统中生成的id，需提前获取或一直保存
请求中的`messageType`和`payload`遵循如下格式，`messageType`需要和`payload`格式对应，否则会报错
```ts
enum MessageType {
    TEXT = 0,
    IMAGE = 1,
    URL_LINK = 2,
    FILE = 3,
}

TextPayload {
    text: string,
    mention?: string[],
}

ImagePayload {
    url: string,
}

UrlPayload {
    sourceUrl: string,
    title: string,
    summary: string,
    imageUrl: string,
}

FilePayload {
    url: string,
    name: string,
}
```





# 接收消息

### 当收到消息时，系统会调用设置好的回调地址
* 具体的地址为`{回调地址}/message`，例如配置的是`abc.com`，则消息回调会调用`abc.com/message`
* 地址需要接收一个POST类型的请求，数据为json类型，格式如下
```ts
{
    data: {
        messageId: string,
        chatId: string,
        avatar: string,
        roomTopic?: string,
        roomId?: string,
        contactName: string,
        contactId: string,
        payload: MessagePayload,
        type: MsgType,
        timestamp: number,
        token: string,
    }
}
```

相应的`MsgType`和`payload`的格式如下
```ts
enum MsgType {
    Unknown = 0,
    Attachment = 1,
    Audio = 2,
    Contact = 3,
    ChatHistory = 4,
    Emoticon = 5,
    Image = 6,
    Text = 7,
    Location = 8,
    MiniProgram = 9,
    Money = 10,
    Recalled = 11,
    Url = 12,
    Video = 13,
}

TextPayload {
    text: string,
}

VoicePayload {
    voiceUrl: string,
}

ImagePayload {
    imageUrl: string,
}

VideoPayload {
    videoUrl: string,
}

UrlPayload {
    title: string,
    description: string,
    thumbnailUrl: string,
    url: string,
}

FilePayload {
    name: string,
    fileUrl: string,
}

RawPayload {
    content: string,
}
```

# 获取联系人列表

### GET https://ex-api.botorange.com/contact/list

此接口为分页接口，单页最大100条，需要自行翻页获取所有数据

参数：
```
token, // 必选
current, // 可选，默认为0，即第一页
pageSize, // 可选，默认为10，最大为100
wxid, // 可选，用来搜索某wxid的用户，当传入此参数时，current 和 pageSize 失效
```
参数需要通过url传入，例如：
```
GET https://ex-api.botorange.com/contact/list?token={your-token}&current=1&pageSize=4
```
上面这条请求会查询第5-8条数据，即每页四条，第二页的数据

```
GET https://ex-api.botorange.com/contact/list?wxid=wxid_xxxxx
```
上面这条请求会查询 wxid 为 wxid_xxxxx 的用户

返回数据为json格式，具体格式如下：
```ts
{
  code: number,
  data: {
    chatId: string, // chatId 可以用来主动发送消息
    botInfo: { // 当前联系所属的托管微信的相关信息
      wxid: string,
      weixin: string,
      nickName: string,
    },
    wxid: string, // wxid
    weixin: string, // 微信号
    nickName: string,
    alias: string,
    avatarUrl: string, // 头像的链接地址
    city: string,
    province: string,
    gender: number, // 性别，0未知，1男，2女
  }[],
  page: {
    current: number, // 当前页数
    total: number, // 数据总数
  }
}
```

# 获取群列表

### GET https://ex-api.botorange.com/room/list

此接口为分页接口，单页最大100条，需要自行翻页获取所有数据

参数：
```
token, // 必选
current, // 可选，默认为0，即第一页
pageSize, // 可选，默认为10，最大为100
wxid, // 可选，用来搜索某 wxid 的群，当传入此参数时，current 和 pageSize 失效
```
参数需要通过url传入，例如：
```
GET https://ex-api.botorange.com/room/list?token={your-token}&current=2&pageSize=5
```
上面这条请求会查询第11-15条数据，即每页五条，第三页的数据

```
GET https://ex-api.botorange.com/room/list?wxid=chatroom@xxx
```
上面这条请求会查询 wxid 为 chatroom@xxx 的群

返回数据为json格式，具体格式如下：
```ts
{
  code: number,
  data: {
    chatId: string, // chatId 可以用来主动发送消息
    botInfo: { // 当前群所属的托管微信的相关信息
      wxid: string,
      weixin: string,
      nickName: string,
    },
    wxid: string, // wxid
    topic: string, // 群名
    avatarUrl: string, // 头像的链接地址
    ownerId: string, // 群主的wxid
    members: {
      wxid: string,
      nickName: string,
      avatarUrl: string,
      roomAlias: string,
      isFriend: boolean,
    }[],
  }[],
  page: {
    current: number, // 当前页数
    total: number, // 数据总数
  }
}
```




# 获取原图

### 获取原图url为 https://ex-api.botorange.com/message/getArtworkImage

发送POST请求，请求数据为json格式，如下
```
{
    “chatId”: “bcdw2j234ko1”,
    “token”: “abcd”,
    “messageId”: “8466788600329921944”,
}
```

返回格式如下
```
{
    “code”: 0,
    “data“: {
      “url“: “http://img.botorange.com/2340afaksf.png“,
      “height“: 1148,
      “width“: 1194,
    }
}
```
