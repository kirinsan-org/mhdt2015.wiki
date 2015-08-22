Gracenoteから楽曲のムードとテンポを取得します。

    http://172.16.200.170:8888/details?artist=アーティスト名&title=曲名

例: 
* http://172.16.200.170:8888/details?artist=dragonforce&title=through%20the%20fire%20and%20flames
* http://172.16.200.170:8888/details?artist=Manowar&title=Kings%20Of%20Metal

## レスポンス

```js
{
  "title": "Through The Fire And Flames",
  "artist": "DragonForce",
  "image": "http://akamai-b.cdn.cddbp.net/...",
  "tempo": 190, // テンポ(BPM)
  "mood":{
    "id":"42958",
    "text":"アグレッシヴ",
    "color": {
      "r": 0.7,
      "g": 0.6,
      "b": 0.3
    }
  }
}
```