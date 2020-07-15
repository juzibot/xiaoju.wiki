# API 接入文档

## 最近更新日志

### 2020-07-15
> 1. 增加对发送消息失败原因的解释

### 2020-06-07
> 1. 获取联系人/群接口增加labels字段，返回秒回上给联系人/群打上的标签


### 2020-05-21
> 1. 接收消息回调增加小程序类型消息的payload


[更多更新日志](https://github.com/juzibot/xiaoju/wiki/API-Doc-Update-History)

# 关于token
在句子秒回上扫码登录，并新建或者加入一个企业，在添加微信号并扫码登录以后，在设置 ==> API接入页面即可找到自己的token

# 发送消息

### 发消息url为 https://ex-api.botorange.com/message/send

发送POST请求，请求数据为json格式，如下
1. text类型消息
```
{
    "chatId": "5e38ef8054eed1179f904f8e",
    "token": "5df7649ae44570065a78f337",
    "messageType": 0, // MessageType, check below
    "payload": {
        "text": "Hello World",
        "mention": [], // mention list, nullable, you can only set it when you send text message to room,
    }
}
```

2. image类型消息
```
{
    "chatId": "5e38ef8054eed1179f904f8e",
    "token": "5df7649ae44570065a78f337",
    "messageType": 1, // MessageType, check below
    "payload": {
        "url": "https://s3.cn-north-1.amazonaws.com.cn/xiaoju-material/public/rc-upload-1585297566308-2_1585297937120_%E4%BC%81%E4%B8%9A%E5%BE%AE%E4%BF%A1%E7%BE%A4%E5%8F%91%E5%9B%BE(1).png",
        "size": 1024, // image size, nullable
    }
}
```

3. link类型消息
```
{
    "chatId": "5e38ef8054eed1179f904f8e",
    "token": "5df7649ae44570065a78f337",
    "messageType": 2, // MessageType, check below
    "payload": {
        "sourceUrl": "http://mp.weixin.qq.com/s?__biz=MzA3MTA0ODYyOA==&mid=2651161429&idx=1&sn=30ee392b35dc2ac91b9408e3b25dc196&chksm=84c2af8eb3b526986e242cff11e11697dd54350a1b6bfff6082c7973fb51f170876b201bc690&mpshare=1&scene=1&srcid=&sharer_sharetime=1586011571343&sharer_shareid=fc884800739cdc7215d6a289dd736e76#rd",
        "title": "中国顶尖的技术社区们在一个群里，会聊什么",
        "summary": "微软加入群聊并发布一条重磅消息",
        "imageUrl": "https://mp.weixin.qq.com/mp/qrcode?scene=10000004&size=102&__biz=MzA3MTA0ODYyOA==&mid=2651161429&idx=1&sn=30ee392b35dc2ac91b9408e3b25dc196&send_time=",
    }
}
```

4. file类型消息
```
{
    "chatId": "5e38ef8054eed1179f904f8e",
    "token": "5df7649ae44570065a78f337",
    "messageType": 3, // MessageType, check below
    "payload": {
        "name": "句子互动引流获客",
        "url": "https://s3.cn-northwest-1.amazonaws.com.cn/xiaoju-message-payload-bucket/message/5cd4dbbf454e8b4cc7b4c496/1576906142438/%E5%8F%A5%E5%AD%90%E7%A7%92%E5%9B%9E%E4%BA%A7%E5%93%81%E4%BB%8B%E7%BB%8D.pdf",
        "size": 1024, // file size, nullable
    }
}
```

返回格式如下
```
{
    "code": 0,
    "message": ""
}
```

code具体原因说明
> 0: 发送成功
>
> -1: 无效的chatId
>
> -2: 机器人未找到（chatId对应的机器人未找到，可能已经删除）
>
> -3: 机器人不在线
>
> -4: 机器人开启了养号模式，不能使用api发送消息


`chatId`为系统中生成的id，需提前获取或一直保存
请求中的`messageType`和`payload`遵循如下格式，`messageType`需要和`payload`格式对应，否则会报错
```js
var messageType = {
    TEXT: 0,
    IMAGE: 1,
    URL_LINK: 2,
    FILE; 3,
}
```
1. 文本消息类型payload
```json
{
    "text": "你好啊，我是句子互动的商务", // message content
    "mention": ["wxid_rr9ej1o8xv9h21"], // mention list, when send message to room, can set mention list, nullable
}
```
2. 图片类型payload
```json
{
    "url": "https://s3.cn-north-1.amazonaws.com.cn/xiaoju-material/public/rc-upload-1585297566308-2_1585297937120_%E4%BC%81%E4%B8%9A%E5%BE%AE%E4%BF%A1%E7%BE%A4%E5%8F%91%E5%9B%BE(1).png", // image url
    "size": 1024, // image size, nullable
}

3. 图文链接类型payload
```json
{
    "sourceUrl": "http://mp.weixin.qq.com/s?__biz=MzA3MTA0ODYyOA==&mid=2651161429&idx=1&sn=30ee392b35dc2ac91b9408e3b25dc196&chksm=84c2af8eb3b526986e242cff11e11697dd54350a1b6bfff6082c7973fb51f170876b201bc690&mpshare=1&scene=1&srcid=&sharer_sharetime=1586011571343&sharer_shareid=fc884800739cdc7215d6a289dd736e76#rd", // link address
    "title": "中国顶尖的技术社区们在一个群里，会聊什么", // title
    "summary": "微软加入群聊并发布一条重磅消息", // description
    "imageUrl": "https://mp.weixin.qq.com/mp/qrcode?scene=10000004&size=102&__biz=MzA3MTA0ODYyOA==&mid=2651161429&idx=1&sn=30ee392b35dc2ac91b9408e3b25dc196&send_time=", // thumbnail url
}
```

4. 文件类型
```json
{
  "name": "句子互动介绍", // display name
  "url": "https://s3.cn-northwest-1.amazonaws.com.cn/xiaoju-message-payload-bucket/message/5cd4dbbf454e8b4cc7b4c496/1576906142438/%E5%8F%A5%E5%AD%90%E7%A7%92%E5%9B%9E%E4%BA%A7%E5%93%81%E4%BB%8B%E7%BB%8D.pdf", // file url address
  "size": 1024, // file size, nullable
}
```


# 接收消息

### 当收到消息时，系统会调用设置好的回调地址
* 具体的地址为`{回调地址}/message`，例如配置的是`abc.com`，则消息回调会调用`abc.com/message`
* 地址需要接收一个POST类型的请求，数据为json类型，格式如下
```json
{
    "data": {
        "messageId": "2422188041612737714", // wechat messageId
        "chatId": "5e469a2b8d429806b0fef189", // juzi system chatId
        "avatar": "http://wx.qlogo.cn/mmhead/ver_1/JiceV4HzlY2MAg0ZEfcytbic6GcibRj2FLK6oDFsR4FafVFnPBQ6Kc1Wqur2KmN8ult3Zf4cxqp2L64daRN5V7oWfIk5k4BTDMTqZQVo0Fpsj8/132", // contact or room avatar
        "roomTopic": "我的亲友团", // room topic nullable
        "roomId": "7215325536@chatroom", // room wxid nullable
        "contactName": "小北", // message conact name
        "contactId": "wxid_rr9ej1o8xv9h21",
        "payload": MessagePayload,
        "type": MsgType,
        "timestamp": 1585995128441, // message timestamp
        "token": "5dbe8221fc191f13bc072908", // token
    }
}
```

相应的`MsgType`和`payload`的格式如下
```js
var msgType = {
    Unknown: 0,
    Attachment: 1,
    Audio: 2,
    Contact: 3,
    ChatHistory: 4,
    Emoticon: 5,
    Image: 6,
    Text: 7,
    Location: 8,
    MiniProgram: 9,
    Money: 10,
    Recalled: 11,
    Url: 12,
    Video: 13,
    RoomInvitation = 9999,
    System = 10000,
    WechatSystem = 10001,
}

var RoomInvitationStatus = {
  CREATED: 0,
  SUCCESS: 1,
  ERROR: 2,
}

var SystemMsgType = {
  RECALL_MESSAGE_FAILED: 5,
  ROOM_JOIN_MEMBER: 6,
}

var WechatSystemPayloadType = {
  RoomJoin: 0,
  RoomLeave: 1,
  RoomTopic: 2,
}
```
```json
{
  "text": "你好，我是句子互动的商务", // nullable, text type message
  "voiceUrl": "https://s3.cn-northwest-1.amazonaws.com.cn/xiaoju-message-payload-bucket-test/message/5dbe8221fc191f13bc072908/1585906568737/4702253282120598446_wxid_alfwlcar4q8b22_1585906575773_.mp3", // null able, audio type message
  "imageUrl": "https://s3.cn-north-1.amazonaws.com.cn/xiaoju-material/public/rc-upload-1585297566308-2_1585297937120_%E4%BC%81%E4%B8%9A%E5%BE%AE%E4%BF%A1%E7%BE%A4%E5%8F%91%E5%9B%BE(1).png", // nullable, image type message
  "videoUrl": "https://s3.cn-northwest-1.amazonaws.com.cn/xiaoju-message-payload-bucket-test/message/5dbe8221fc191f13bc072908/1585915574246/6789282835106842_wxid_rr9ej1o8xv9h21_1585915581092_.mp4", // nullable video type message
  "title": "中国顶尖的技术社区们在一个群里，会聊什么", // nullable, url or mini program type message #new
  "appid": "wxfe0e405895cafdf9", // nullable, mini program type message
  "description": "北京健康宝，查询健康状态", // nullable, mini program type message
  "pagePath": "pages/stat/index.html", // nullable, mini program type message
  "thumbKey": "2cbbae8375353a2f3bc9f5aad5558211", // nullable, mini program type message
  "thumbUrl": "305c0201000455305302010002047fcc8b8b02033d0af80204223cfeb602045ebb9972042e6175706170706d73675f366662303563373861336661363966655f313538393335323831373538345f31363031360204010400030201000400", // nullable, mini program type message
  "username": "gh_e3b81975fe3c@app", // nullable, mini program type message

  "description": "微软加入群聊并发布一条重磅消息", // nullable, url type message
  "url": "http://mp.weixin.qq.com/s?__biz=MzA3MTA0ODYyOA==&mid=2651161429&idx=1&sn=30ee392b35dc2ac91b9408e3b25dc196&chksm=84c2af8eb3b526986e242cff11e11697dd54350a1b6bfff6082c7973fb51f170876b201bc690&mpshare=1&scene=1&srcid=&sharer_sharetime=1586011571343&sharer_shareid=fc884800739cdc7215d6a289dd736e76#rd", // nullable, url type message
  "thumbnailUrl": "https://mp.weixin.qq.com/mp/qrcode?scene=10000004&size=102&__biz=MzA3MTA0ODYyOA==&mid=2651161429&idx=1&sn=30ee392b35dc2ac91b9408e3b25dc196&send_time=", // nullable, url type message
  "name": "句子互动产品介绍", // nullable, file type message
  "fileUrl": "https://s3.cn-northwest-1.amazonaws.com.cn/xiaoju-message-payload-bucket-test/message/5dbe8221fc191f13bc072908/158562.pdf", // nullable, file type message
  "content": "", // nullable, other type message
  "roomTopic": "小迁|西二旗租房群", // nullable, RoomInvitation type message
  "avatarUrl": "https://u.weixin.qq.com/cgi-bin/getchatroomheadimg?username=Ac92cdd2d004de2dadb72e5a24d0317b741a6e87a28be9585df649e436d5f97e5", // nullable, RoomInvitation type message
  "invitaterName": "小北", // nullable, RoomInvitation type message
  "inviteModelId": "", // nullable, RoomInvitation type message
  "inviteStatus": 0, // nullable, RoomInvitationStatus enum RoomInvitation type message
  "type": 5, // nullable, SystemMsgType enum, System type message
  "wechatSystemPayloadType": 0, // nullable, WechatSystemPayloadType enum, WechatSystem type message
  "subPayload": {
    "messageId": "1109805238", // nullable, when type is RECALL_MESSAGE_FAILED
    "memberNames": ["小北"], // nullable, when type is ROOM_JOIN_MEMBER
    "inviterName": "袋袋", // nullable, when type is ROOM_JOIN_MEMBER
    "inviter": {
      "wxid": "wxid_rr9ej1o8xv9h21",
      "isSelf": true,
      "displayName": "小北",
    }, // nullable, when wechatSystemPayloadType is RoomJoin
    "inviteeList": [{
      "wxid": "wxid_rr9ej1o8xv9h21",
      "isSelf": true,
      "displayName": "被邀请人",
    }], // nullable, when wechatSystemPayloadType is RoomJoin
    "timestamp": 1587626237255, // nullable, when wechatSystemPayloadType is RoomJoin
    "remover": {
      "wxid": "wxid_rr9ej1o8xv9h21",
      "isSelf": true,
      "displayName": "小北",
    }, // nullable, when wechatSystemPayloadType is RoomLeave,
    "leaverList": [{
      "wxid": "wxid_rr9ej1o8xv9h21",
      "isSelf": true,
      "displayName": "被移除人",
    }], // nullable, when wechatSystemPayloadType is RoomLeave,
    "oldTopic": "旧群名称", // nullable, when wechatSystemPayloadType is RoomTopic,
    "newTopic": "新的群名称", // nullable, when wechatSystemPayloadType is RoomTopic,
    "changer": {
      "wxid": "wxid_rr9ej1o8xv9h21",
      "isSelf": true,
      "displayName": "小北",
    }, // nullable, when wechatSystemPayloadType is RoomTopic,
  }, // nullable, System or WechatSystem type message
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
```json
{
  "code": 0,
  "data": [
    {
      "chatId": "5dbe8287184b7cb41f5265ce",
      "botInfo": {
        "wxid": "wxid_rr9ej1o8xv9h21",
        "weixin": "iguxiaobei",
        "nickName": "小北"
      },
      "wxid": "wxid_rr9ej1o8xv9h20",
      "weixin": "kx930418",
      "nickName": "联系人昵称",
      "alias": "联系人备注",
      "avatarUrl": "http://wx.qlogo.cn/mmhead/ver_1/rIMjtIkM3fRnugJcOj9AA9BiaPpIWRia9SaxNPXMLMSj0zcBKIvboibaReOakDbicUzk3B24o87AXwSX4yibtFXicLiaA/132",
      "city": "Haidian",
      "province": "Beijing",
      "gender": 2,
      "labels": [
        {
          "id": "5eda03260e21f35ca20f9eb4",
          "name": "同事"
        }
      ]
    }
  ],
  "page": {
    "current": 1,
    "total": 428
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
```json
{
  "code": 0,
  "data": [
    {
      "chatId": "5dbe8287184b7cb41f52674e",
      "botInfo": {
        "wxid": "wxid_rr9ej1o8xv9h21",
        "weixin": "iguxiaobei",
        "nickName": "小北"
      },
      "wxid": "11293954269@chatroom",
      "topic": "大街小巷程序员",
      "avatarUrl": "http://wx.qlogo.cn/mmcrhead/WibBib8GYLV5M0UyNUyX4SA5zf5cCzOjsCG3Z1HWA1hneVfQfTIPygia6ibN31LSWqG1jFe0zXZSujPp4CwhBibXpxeQPnDp3LEYN/0",
      "ownerId": "wxid_rr9ej1o8xv9h21",
      "members": [
        {
          "wxid": "kx23498",
          "nickName": "群成员昵称",
          "avatarUrl": "http://wx.qlogo.cn/mmhead/ver_1/3mtHGNE50ZpxZX3SMwqibluNAz5GgiaAVLyzyc3Ex0TThpfrVUibnKiagiciaP5jeO2f6wYAuiaW5cXjKhsgbAHzCzNs4V4uibzLkxr0z3XaluTRGUc/132",
          "roomAlias": null,
          "isFriend": true
        }
      ],
      "labels": [
        {
          "id": "5eda03260e21f35ca20f9eb4",
          "name": "VIP客户群"
        }
      ]
    }
  ],
  "page": {
    "current": 1,
    "total": 107
  }
}
```

# 获取原图

### 获取原图url为 https://ex-api.botorange.com/message/getArtworkImage

发送POST请求，请求数据为json格式，如下
```
{
    "chatId": "bcdw2j234ko1",
    "token": "abcd",
    "messageId": "8466788600329921944",
}
```

返回格式如下
```
{
    "code": 0,
    "data": {
      "url": "http://img.botorange.com/2340afaksf.png",
      "height": 1148,
      "width": 1194,
    }
}
```
