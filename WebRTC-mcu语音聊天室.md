简体中文 | [English](https://github.com/xia-chu/zlmediakit-pro/wiki/WebRTC-mcu-voice-chat-room_en)

# 一、简介
该功能通过服务端对聊天室多人语音混音解决超大规模sfu聊天室客户端性能、网络瓶颈问题。zlm在服务端集成了音频编解码、NS背景噪音消除、VAD音量大小检测、混音、分发等一系列逻辑，mcu语音聊天室支持100+级别webrtc连麦，万人级别语音旁听超大规模音视频会议。

# 二、体验方式
- 在[issue](https://github.com/xia-chu/zlmediakit-pro/issues/3)下载指定平台二进制包，启动zlm pro。
- 浏览器打开网页: http://127.0.0.1/voice_room.html
- 点击网页`连接`按钮，加入房间，开始聊天：
<img width="500" alt="image" src="https://github.com/user-attachments/assets/db4e6d94-0bbf-4fa4-8353-395d0e3cbbd6" />

# 三、webrtc客户端对接方式
- 请先参考[文档](https://github.com/ZLMediaKit/ZLMediaKit/wiki/webrtc%E4%BF%A1%E4%BB%A4%E4%BA%A4%E4%BA%92%E6%A0%BC%E5%BC%8F) 了解基本对接方式。
- 请求地址: /index/api/webrtc?app=live&stream=user_id&type=voice_room&preferred_tcp=[0/1]&cand_tcp=[ip:port]&cand_udp=[ip:port]&room_id=room_id

| 参数名 | 是否必须 | 类型 | 释意 |
| :----: | :------: | :----: | :----: |
|  app   | Y | string |流应用名|
| stream | Y | string |流名称(用户id)|
| room_id | Y | string |房间id|
| type | Y | string | 语音聊天室固定为voice_room |
| preferred_tcp | N | bool/int |是否为tcp模式优先，默认否|
| cand_tcp | N | string |ip:port, zlm对播放器可见webrtc tcp地址|
| cand_udp | N | string |ip:port, zlm对播放器可见webrtc  udp地址|

- 请求方式: http post
- 请求body: webrtc offer sdp
- 回复body: 
```json
{
   "code" : 0,
   "id" : "zlm_1",
   "sdp" : "...", // webrtc answer sdp
   "type" : "answer"
}
```

# 四、新增http api
## 1、获取所用房间列表
  - 接口路径: `/index/api/getVoiceRoomList`
  - 范例：[http://127.0.0.1/index/api/getVoiceRoomList?secret=xxxx](http://127.0.0.1/index/api/getVoiceRoomList?secret=xxxx)
  - 参数：

    |  参数  | 是否必选 |                             释意                             |
    | :----: | :------: | :----------------------------------------------------------: |
    | secret |    Y     | api操作密钥(配置文件配置) |

  - 响应：

```json
 {
     "code": 0,
     "data": [
         {
             "rooms": [  # 该虚拟主机下所有房间列表
                 "room_0",
                 "room_1"
             ],
             "vhost": "__defaultVhost__" # 虚拟主机
         }
     ]
 }
```

## 2、获取房间用户列表
  - 接口路径: `/index/api/getRoomUsers`
  - 范例：[http://127.0.0.1/index/api/getRoomUsers?secret=xxxx&vhost=`__defaultVhost__`&room=room_0](http://127.0.0.1/index/api/getRoomUsers?secret=xxxx&vhost=__defaultVhost__&room=room_0)
  - 参数：

    |  参数  | 是否必选 |                             释意                             |
    | :----: | :------: | :----------------------------------------------------------: |
    | secret |    Y     | api操作密钥(配置文件配置) |
    | vhost |    Y     | 虚拟主机，一般为__defaultVhost__ |
    | room |    Y     | 语音聊天室房间id |


  - 响应：

```json
{
    "code": 0,
    "data": [
        {
            "delay_ms": 0, # 该用户混音延时
            "energy": 9091530,  # 该用户说话音量大小
            "name": "live/7tedoJWXOb" # 该用户app和id
        },
        {
            "delay_ms": 0,
            "energy": 6016679,
            "name": "live/VFPw34vdeY"
        }
    ]
}
```

# 五、配置文件需要修改项
```ini
[rtc]
# 公网访问一般需要修改此项
externIP=

[voice_room]
# 混音最大延时，太低在网络抖动时说话可能会丢字
max_delay_ms=1000
```

# 六、播放用户视频流
- 客户端采用单PeerConnection双向方式，上行推送用户视频+语音流，下行播放房间混音流(无视频)。
- 如果需要再播放房间中其他用户视频，需要SFU方式播放其他用户直播流，播放方式请参考[wiki](https://github.com/zlmediakit/ZLMediaKit/wiki/%E6%92%AD%E6%94%BEurl%E8%A7%84%E5%88%99)。

# 七、旁听混音流
- 语音室创建后会生成一路混音直播流，vhost与加入用户一致, app固定为voice_room, stream为房间id:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/46577f9c-94db-4c9a-88a6-2b45fbb8203e" />


