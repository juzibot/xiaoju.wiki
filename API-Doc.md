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
        roomTopic?: string,
        roomId?: string,
        contactName: string,
        contactId: string,
        payload: MessagePayload,
        type: MsgType,
        timestamp: number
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