# 获取写真集信息 API (albums)

### 1. 地址

`/api/v1/albums`

### 2. 参数:

1. max: 请求最大专辑数 (如果不存在这么多则返回能提供的最大值). 默认: 10
2. beg_id: 起始专辑 ID, 返回数据中会给出当前最后一本写真集的 ID, 可以作为下次请求的起始 ID 参数.

### 3. 返回结果

```json
{
    status: "success",
    data: {
        albums: [
            {
                name: "Vol.665-Gカップはにかみ美少女入学!!",    ,
                models: [
                    "片濑美月"
                ],
                cover_url: "http://7xod68.com1.z0.glb.clouddn.com/YS-Web/Vol.665/000.jpg",
                press: "YS-Web"
            },
            {
                name: "Vol.664-天使の繭",
                models: [
                    "山口まゆ"
                ],
                cover_url: "http://7xod68.com1.z0.glb.clouddn.com/YS-Web/Vol.664/000.jpg",
                press: "YS-Web"
            }
        ],
        last_id: "565ee3e17c345a1983aefc48"
        }
}
```