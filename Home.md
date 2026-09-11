# BLMF 2026 全体構成

Macの同じProgram映像・音声を、VRCDNとFull NDIへ同時に送る構成です。

```mermaid
flowchart TB
  subgraph MAC["Mac Sub｜動画再生・送信"]
    S["シーン選択<br/>STANDBY ／ ENTRY_001 ／ ENTRY_002"]
    P["OBS Program<br/>選択した動画＋識別テキスト＋音声"]
    S --> P
  end
  P -->|"インターネット・RTMP<br/>映像 約2000kbps＋音声"| CDN["VRCDN"]
  CDN -->|"Live再生URL"| VENUE["VRChat BLMF会場<br/>スクリーン・会場音声"]
  VENUE --> GUEST["会場内の参加者"]
  subgraph WIN["Windows Main｜VRChat・配信画面の切替"]
    NDI["DistroAV NDI受信"]
    VRC["VRChatの会場映像・音声"]
    FULL["ENTRY_FULLSCREEN<br/>MacのProgramを直接表示"]
    VS["VRC_VENUE<br/>会場を表示"]
    OUT["Windows OBS Program<br/>配信する画面を選択"]
    SC["StreamCaster Coordinator<br/>操作受付・状態管理"]
    NDI --> FULL
    VRC --> VS
    FULL --> OUT
    VS --> OUT
  end
  P -->|"Full NDI・有線LANのみ<br/>1920×1080／60fps＋音声"| NDI
  VENUE -->|"Windowsで会場を表示・取得"| VRC
  OUT --> TW["Twitch"]
  OUT --> YT["YouTube"]

  subgraph OP["会場に入室した操作者のPC／PCVR"]
    AV["VRChatアバターの操作メニュー"]
    BR["ローカル OSC Bridge"]
    AV -.->|"OSC：操作コマンド"| BR
    BR -.->|"OSC：Ready・OnAir・Error等"| AV
  end
  BR -.->|"Tailscale：認証付き操作要求"| SC
  SC -.->|"Tailscale：状態フィードバック"| BR
  SC -.->|"OBS WebSocket：ローカル<br/>会場／動画画面の切替"| OUT
  SC -.->|"OBS WebSocket：有線LAN<br/>動画準備・シーン／再生制御"| S
```

- **Macでシーンを切り替える**と、NDIとVRCDNの両方へ反映されます。
- **Windowsで配信画面を切り替える**間も、Macの動画再生・送信は継続させます。
- `ENTRY_FULLSCREEN`ではNDI音声を使い、同じ動画の会場音声が二重に混ざらないようにします。

図は2026年9月11日の構成記録に基づきます。新構成のWindows実受信・会場再確認は残件で、StreamCasterの自動制御もまだ新シーン構成へ未対応です。

[Issue #47の実測報告](https://github.com/azumag/streamcaster/issues/47#issuecomment-5633306074)

## 会場からのOSC操作（設計上の制御経路）

**実線は映像・音声、破線は操作・状態通知です。破線は今回の新シーン構成で動作確認済みという意味ではありません。**

会場に入室した認可済みPCVR操作者が、アバターの操作メニューからOSCコマンドを送ります。同じPCのOSC Bridgeが受け取り、Tailscale経由でWindows MainのStreamCasterへ認証付き要求を送り、StreamCasterが各OBSを制御します。状態は逆方向に戻ります。操作者PCはWindows Mainと同じPCでも別の場所のPCでも構いません。

会場ワールドからOBSへ直接OSCを送る構成ではありません。ワールド固有のUdon操作経路は将来の別検討です。Tailscaleに流すのは操作・状態通知で、Full NDI映像は有線LANに維持します。

| 操作 | 設計上の動作 |
|---|---|
| NEXT／TAKE | 次動画の準備／準備済み動画の送出 |
| VENUE／ENTRY | Windowsだけ会場／動画画面へ切替。Macの再生を継続 |
| STANDBY | Macを待機画面へ切替 |
| PANIC | Windowsを会場、Macを待機画面へ戻す。配信出力は停止しない |

通常操作はDirector権限を持つ1名が担当し、PANICは認証済みかつ許可された操作者が実行できます。OSCから配信停止やOBS再起動は行いません。制御接続が切れても、既存の動画再生・NDI・VRCDN・Twitch／YouTube出力を止めない設計です。

**現行StreamCasterの固定ENTRY／entry_player前提を新シーン構成へ対応させるまでは、未対応のTAKE等を実機試験に使いません。** この追記は構成説明であり、OSCや自動制御を有効化したものではありません。

[OSC Bridgeの設計と操作仕様](https://github.com/azumag/streamcaster/blob/main/docs/blmf/operator-bridge.md)
