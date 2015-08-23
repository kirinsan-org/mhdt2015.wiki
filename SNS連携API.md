SNSへのエンドポイントの登録とMusicHackDayトピックのサブスクリプションを行います。

### iOS

    http://172.16.200.170:8888/registerAPNS?token=APNSトークン

### Android

    http://172.16.200.170:8888/registerGCM?token=GCMトークン

### レスポンス

```json
{
  "ResponseMetadata": {
    "RequestId": "dd587917-686a-5768-beeb-37445b460d50"
  },
  "SubscriptionArn": "arn:aws:sns:ap-northeast-1:719986071946:MusicHackDayTokyo2015-global:841b4165-0d06-48dc-98b4-f765f9e4ec05"
}
```
## 登録済みEndpointArn取得

    http://172.16.200.170:8888/listArn

## 送りつけ

    http://172.16.200.170:8888/broadcast?id=トラックID&title=トラック名&image=トラック画像&artist=アーティスト名&url=楽曲URL&arn=自分のARN&avator=アバター画像URL

例:
* http://172.16.200.170:8888/broadcast?id=7x8dCjCr0x6x2lXKujYD34&title=The%20Pretender&image=https://i.scdn.co/image/73444b48291398066d45c2832d7c672e44b1a8d7&artist=Foo%20Fighters&url=https://p.scdn.co/mp3-preview/d3b0c09d22f6b9685345c10a347ef2624413fb85&source=spotify&arn=arn:aws:sns:ap-northeast-1:719986071946:endpoint/APNS_SANDBOX/HenshinCamera/075a8501-8760-3740-8258-ae14d2422267&avator=http://api.adorable.io/avatars/285/abott@adorable.png