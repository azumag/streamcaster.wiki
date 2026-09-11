# BLMF 2026 全体構成

Macの同じProgram映像・音声を、VRCDNとFull NDIへ同時に送る構成です。

```mermaid
flowchart TB
  MENU["操作者PC：会場内のアバター操作"]
  BRIDGE["操作者PC：OSC Bridge"]
  CONTROL["Windows：StreamCaster"]
  SCENES["Mac OBS：シーン選択"]
  MAC["Mac OBS Program：動画・テキスト・音声"]
  CDN["VRCDN"]
  VENUE["VRChat：BLMF会場スクリーン・音声"]
  GUEST["会場内の参加者"]
  NDI["Windows：NDI受信・ENTRY_FULLSCREEN"]
  VRC["Windows：VRChat画面・VRC_VENUE"]
  WIN["Windows OBS Program：画面切替"]
  TW["Twitch"]
  YT["YouTube"]
  MENU -.->|OSC操作| BRIDGE
  BRIDGE -.->|Tailscale・認証付き要求| CONTROL
  CONTROL -.->|有線LAN・OBS WebSocket| SCENES
  CONTROL -.->|ローカル・OBS WebSocket| WIN
  SCENES --> MAC
  MAC -->|RTMP・映像約2000kbpsと音声| CDN
  CDN -->|Live再生URL| VENUE
  VENUE --> GUEST
  VENUE -->|会場映像と音声| VRC
  MAC -->|Full NDI・有線LAN・1080p60と音声| NDI
  NDI --> WIN
  VRC --> WIN
  WIN --> TW
  WIN --> YT
```

- **Macでシーンを切り替える**と、NDIとVRCDNの両方へ反映されます。
- **Windowsで配信画面を切り替える**間も、Macの動画再生・送信は継続させます。
- `ENTRY_FULLSCREEN`ではNDI音声を使い、同じ動画の会場音声が二重に混ざらないようにします。

図は2026年9月11日の構成記録に基づきます。新構成のWindows実受信・会場再確認は残件で、StreamCasterの自動制御もまだ新シーン構成へ未対応です。

[Issue #47の実測報告](https://github.com/azumag/streamcaster/issues/47#issuecomment-5633306074)

## 会場からのOSC操作（設計上の制御経路）

**実線は映像・音声、破線は操作要求です。破線は今回の新シーン構成で動作確認済みという意味ではありません。**

状態通知は操作要求と逆方向に戻ります：`StreamCaster → Tailscale → OSC Bridge → ローカルOSC → アバター`。Ready・OnAir・Error等を通知します。戻り経路は図の外に記載しています。

Macのシーンは `STANDBY / ENTRY_001 / ENTRY_002`。各ENTRYは独立Media Sourceと識別テキストを持ち、選択したシーンがProgramへ出力されます。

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
