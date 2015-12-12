# 获取点赞写真照信息 API (liked_photos)

### 1. 地址

`/api/v1/user/liked_photos`

### 2. 参数:

1. uid: 用户 ID. 必须.

### 3. 返回结果

```json
{
    status: "success",
    data: {
        liked_photos: [
            {
                date: 1449671835.768862,
                url: "http://7xod68.com1.z0.glb.clouddn.com/YS-Web/Vol.467/001.jpg",
                photo_id: "565edd337c345a177bfa3f17"
            },
            {
                date: 1449908996.073905,
                url: "http://7xod68.com1.z0.glb.clouddn.com/YS-Web/Vol.467/002.jpg",
                photo_id: "565edd337c345a177bfa3f18"
            }
        ]
    }
}
```

其中:

* date: UTC 时间的时间戳.