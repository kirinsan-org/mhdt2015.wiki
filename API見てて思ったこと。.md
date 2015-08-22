### Gracenote
- ムード解析があれば、聴いてる曲そのものじゃなく、「こんなの聴いてる」というのを外から見れるようにできそう。


###Spotify
- iOS SDKとLibspotify(C)がフルファンクション対応
- Android APIはフルトラック再生とWebAPIのラッパの併用？
- [資料](developer.spotify.com)
- 雰囲気的な要素は[含まれない模様](https://developer.spotify.com/technologies/metadata-api/lookup/)

### Petitlyric
- 歌詞から全文検索などできる
- 歌詞と楽曲のタイミングを取れる
- [API資料](http://docs.petitlyrics.com/hackathon/api.html)

### レコチョク
- 楽曲が本来拾えるらしいが、今回は視聴音源のみ。
- Spotify以外の音源ソースとして混在できてもいいかもしれない。

### Estimote
- ビーコン30個レンタルあるらしい。
- 資料もらいました。
    - [Estimote スタートガイド Music Hack Day](http://cl.ly/060e1R132m2B)
    - [Estimote Proximity Content 接近検知コンテンツ](http://cl.ly/272B2m1x0j1V)
- 30番目のビーコンをもらってリネームしました「30 Kirinsan.org」

### [対象外] SoundCloud
- [API](https://developers.soundcloud.com/docs/api/reference#tracks)経由で bpm と key_signature を取得できる。