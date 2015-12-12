# 获取写真图信息 API (photos)

### 1. 地址

`/api/v1/photos`

### 2. 参数:

1. album_name: 专辑名. 必须.
2. press: 出版社名称. 必须.
3. max: 请求最大图片数. 默认: 0, 表示所有. 可选.
4. beg: 起始图片号, 默认: 0. 可选.

### 3. 返回结果

```json
{
status: "success",
    data: {
        press: "YS-Web",
        photos: [
            {
                url: "http://7xod68.com1.z0.glb.clouddn.com/YS-Web/Vol.646/010.jpg",
                id: "565edd337c345a177bfa5927"
            },
            {
                url: "http://7xod68.com1.z0.glb.clouddn.com/YS-Web/Vol.646/011.jpg",
                id: "565edd337c345a177bfa5928"
            }
        ],
        album_name: "Vol.646",
        models: [
            "松川佑依子"
        ]
    }
}
```