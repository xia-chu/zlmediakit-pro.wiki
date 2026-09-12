[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/WebRTC-mcu%E8%AF%AD%E9%9F%B3%E8%81%8A%E5%A4%A9%E5%AE%A4) | English

# 1. Overview
This feature performs server-side mixing of multi-party voice chat rooms, resolving the client performance and network bottlenecks that plague very large SFU chat rooms. zlm integrates audio encode/decode, NS background-noise suppression, VAD (voice-activity detection), mixing, and distribution on the server side. The MCU voice chat room supports 100+ concurrent WebRTC speakers and 10,000-scale listeners for very large audio/video conferences.

# 2. How to Try It
- Download the platform-specific binary from the [issue](https://github.com/xia-chu/zlmediakit-pro/issues/3) and start zlm pro.
- Open the web page in your browser: `http://127.0.0.1/voice_room.html`
- Click the `Connect` button on the page to join a room and start chatting:
<img width="500" alt="image" src="https://github.com/user-attachments/assets/db4e6d94-0bbf-4fa4-8353-395d0e3cbbd6" />

# 3. WebRTC Client Integration
- Please first refer to the [documentation](https://github.com/ZLMediaKit/ZLMediaKit/wiki/webrtc%E4%BF%A1%E4%BB%A4%E4%BA%A4%E4%BA%92%E6%A0%BC%E5%BC%8F) to understand the basic integration flow.
- Request URL: `/index/api/webrtc?app=live&stream=user_id&type=voice_room&preferred_tcp=[0/1]&cand_tcp=[ip:port]&cand_udp=[ip:port]&room_id=room_id`

| Parameter | Required | Type | Description |
| :----: | :------: | :----: | :----: |
| `app` | Y | string | Stream app name |
| `stream` | Y | string | Stream name (user id) |
| `room_id` | Y | string | Room id |
| `type` | Y | string | Fixed to `voice_room` for the voice chat room |
| `preferred_tcp` | N | bool/int | Whether TCP mode is preferred; default is no |
| `cand_tcp` | N | string | `ip:port`. The WebRTC TCP address of zlm as visible to the player |
| `cand_udp` | N | string | `ip:port`. The WebRTC UDP address of zlm as visible to the player |

- Request method: HTTP POST
- Request body: WebRTC offer SDP
- Response body:
```json
{
   "code" : 0,
   "id" : "zlm_1",
   "sdp" : "...", // WebRTC answer SDP
   "type" : "answer"
}
```

# 4. New HTTP APIs
## 4.1 Get All Room List
  - Endpoint: `/index/api/getVoiceRoomList`
  - Example: [http://127.0.0.1/index/api/getVoiceRoomList?secret=xxxx](http://127.0.0.1/index/api/getVoiceRoomList?secret=xxxx)
  - Parameters:

    | Parameter | Required | Description |
    | :----: | :------: | :----------------------------------------------------------: |
    | `secret` | Y | API operation secret (configured in the config file) |

  - Response:

```json
 {
     "code": 0,
     "data": [
         {
             "rooms": [  # All rooms under this vhost
                 "room_0",
                 "room_1"
             ],
             "vhost": "__defaultVhost__" # Virtual host
         }
     ]
 }
```

## 4.2 Get Room User List
  - Endpoint: `/index/api/getRoomUsers`
  - Example: [http://127.0.0.1/index/api/getRoomUsers?secret=xxxx&vhost=`__defaultVhost__`&room=room_0](http://127.0.0.1/index/api/getRoomUsers?secret=xxxx&vhost=__defaultVhost__&room=room_0)
  - Parameters:

    | Parameter | Required | Description |
    | :----: | :------: | :----------------------------------------------------------: |
    | `secret` | Y | API operation secret (configured in the config file) |
    | `vhost` | Y | Virtual host, usually `__defaultVhost__` |
    | `room` | Y | Voice chat room id |


  - Response:

```json
{
    "code": 0,
    "data": [
        {
            "delay_ms": 0, # Mixing delay for this user
            "energy": 9091530,  # Speaking volume energy of this user
            "name": "live/7tedoJWXOb" # App and id of this user
        },
        {
            "delay_ms": 0,
            "energy": 6016679,
            "name": "live/VFPw34vdeY"
        }
    ]
}
```

# 5. Config File Entries to Modify
```ini
[rtc]
# Usually needs to be modified for public-network access
externIP=

[voice_room]
# Maximum mixing delay. If too low, words may be dropped during network jitter
max_delay_ms=1000
```

# 6. Playing User Video Streams
- The client uses a single bidirectional PeerConnection: uplink pushes the user's video + audio stream, downlink plays the room's mixed audio stream (no video).
- If you also need to play other users' video in the room, use SFU mode to play their live streams. For playback details, refer to the [wiki](https://github.com/zlmediakit/ZLMediaKit/wiki/%E6%92%AD%E6%94%BEurl%E8%A7%84%E5%88%99).

# 7. Listening to the Mixed Stream
- After a voice room is created, a mixed live stream is generated. Its vhost matches the joined users, the app is fixed to `voice_room`, and the stream is the room id:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/46577f9c-94db-4c9a-88a6-2b45fbb8203e" />
