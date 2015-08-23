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

