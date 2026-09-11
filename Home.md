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
    NDI --> FULL
    VRC --> VS
    FULL --> OUT
    VS --> OUT
  end
  P -->|"Full NDI・有線LANのみ<br/>1920×1080／60fps＋音声"| NDI
  VENUE -->|"Windowsで会場を表示・取得"| VRC
  OUT --> TW["Twitch"]
  OUT --> YT["YouTube"]
```

- **Macでシーンを切り替える**と、NDIとVRCDNの両方へ反映されます。
- **Windowsで配信画面を切り替える**間も、Macの動画再生・送信は継続させます。
- `ENTRY_FULLSCREEN`ではNDI音声を使い、同じ動画の会場音声が二重に混ざらないようにします。

図は2026年9月11日の構成記録に基づきます。新構成のWindows実受信・会場再確認は残件で、StreamCasterの自動制御もまだ新シーン構成へ未対応です。

[Issue #47の実測報告](https://github.com/azumag/streamcaster/issues/47#issuecomment-5633306074)
