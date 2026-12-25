今ぶっ壊れてるよごめんね
# 近況報告<br>
## 主な変更点・追加機能（`V1` からの差分）

登録サイト数は **50 → 305件（+258追加 / 3削除）** に拡張されています。

### 1. 登録サイトの大幅追加（+258件）
- **game（+108件）**: A Dark Room, Agar.io, Akinator, Cookie Clicker, Chess.com, Coolmath Games, Bonk.io, Diep.io, Contexto, Codenames Online, Colonist.io, Antimatter Dimensions, Armor Games, Candy Box 2, DLsite など
- **video（+104件）**: AnimePahe, AniSuge, Anitaku, AniWorld, AnimeGG, CinebyTV, CinemaOS, AZMovies, DramaCool, DaddyLiveHD, CrackStreams, AllManga, 123AnimeHub, Anify, Aether など
- **manga（+25件）**: MangaFire, MangaGo, MangaNato, Weeb Central, 青空文庫, 小説家になろう, Anna's Archive, Z-Library, Library Genesis, Hitomi.la, Comix.to, GetComics, AudioBookBay など
- **tool（+16件）**: Gmail, Qiita, Foxit PDF, YTMP3, Y2Mate, SpotDownloader, SpotifyMate, SpotMate, Lucida, Soulseek, Downline, AzMP3 など
- **sns（+3件）**: X (旧Twitter), Instagram, Discord
- **search（+2件）**: DuckDuckGo, GIGAZINE

> **削除されたサイト（3件）**: `Invidious`, `NHK ONE`, `YouTube NoCookie`（いずれも `video`）

---

### 2. ホーム・ウィジェット（新規9種）
- 天気予報（7日分スワイプ対応）
- よく聴く音楽・プレイリスト
- ライブTV（手動再生・軽量 ※クリーン版ではデフォルトOFF）
- ニュースランキング Top 20
- クイック検索＆URLランチャー
- 続きから再開
- お気に入りサイト固定
- クイックメモ＆TODO
- 時計＆目標カウントダウン

---

### 3. AI・翻訳・入力支援
- **AIアシスタント / 拡張AI**: 音声入力対応チャット、画面・ページ情報の要約、サイト検索、フォーム・チャート・チェックリスト等のUIパーツ描画
- **AI字幕・リアルタイム吹替**: 英語動画の字幕翻訳および音声合成（`SpeechSynthesis`）による吹替
- **ページ翻訳・選択翻訳**: Webページ全体の日本語化および選択テキストの翻訳
- **ジェスチャーキーボード & IME**: 顔・ジェスチャー／ピンチ操作、Google日本語入力API中継によるひらがな→漢字変換（`/__gw/ime`）

---

### 4. 漫画・オフライン保存
- **Webtoon / 見開きリーダー変換**: 表示中の漫画を高速リーダーで再構築
- **並列保存（漫画raw）**: 複数話をまとめて ZIP またはギガストックへ一括保存
- **漫画自動翻訳**: 画像内テキストの検出・翻訳と背景サンプリングによる再描画（`/__gw/manga-tr`）
- **漫画のしおり**: 保存したページ・話数から続きを再開
- **ギガストック（オフライン保存）**: 保存済みの漫画・音楽・動画を IndexedDB / Service Worker でオフライン再生・管理（ZIP書き出し・MediaSession連携）
- **Markdownリーダー**: `/__gw/md-reader`

---

### 5. 音楽・動画・TV
- **ミュージック / ミニプレイヤー拡張**: YouTube音声のみ連続再生、クロスフェード、波形表示、イコライザー、カバーアートキャッシュ、MP3エンコード対応
- **歌詞表示**: 再生中の楽曲の歌詞取得・表示（`/__gw/lyrics`）
- **テレビ（IPTV）**: 日本の公開テレビ番組のHLS再生・チャンネル切替・お気に入り保存
- **ABEMA / TVer 最適化**: オンボード・スキップ処理、サンドボックス判定、トークン整理
- **動画・音声ダウンローダー中継**: `aw-relay` / `aw-resolve`, `fm-relay`, `pk-dl`, `ytaudio`, `ytinfo`, `ytmsearch`
- **再生補助**: Picture-in-Picture、Wake Lock、MediaSession API 対応

---

### 6. ユーティリティ・偽装・開発者ツール
- **スマホリモコン**: QRコード読み取りで別端末から小窓プレイヤーを遠隔操作
- **ライブ監視**: 4桁PINによる画面共有・リモート監視
- **ゲームに招待**: ゆるパの部屋への自動参加・招待通知
- **画面を暗転**: 偽装ノート／暗転画面への切替（サイト別除外設定あり）
- **パニックボタン**: 即座に Google 検索画面へ移動
- **Pocket Burp**: `fetch` / `XHR` の通信記録・送信前編集
- **広告ブロック / 切替**: `mrw-ad-switch` による広告遮断制御
- **同じ画面で開く**: 別サイトを小窓・分割ペインで追加表示
- **お知らせ / 初回クイックガイド**: エラー・更新通知とポータル内の案内表示

---

### 7. クリーン版での無効化・最適化
- **削除・遮断（`410 Gone`）**: Supabase 連携、Supercookie / デバイスID追跡、チャット・DM・オンライン表示、管理者画面、カスタムモード、自動サイト死活監視（`probe-sites`）
- **安定化・軽量化**: リロード時のTV強制遷移修正、帯域幅・リクエスト数削減、SVGアイコン刷新、Error 1027 / クォータ時の短縮クールダウン
- 
その他の細かい機能100ー200(俺もわからん)
# 行数
15000→60000<br>
実質機能も4倍だね(笑)

# 仕組み
リバースプロキシを使ってうんぬんかんぬんやってます。<br>
ブラウザ ─▶ このサーバー(buildしたもの)─▶ Cloudflare Worker(複数) ─▶ 目的のサイト<br>
気が向いたら中身のコードも出します。<br>
なんかただのプロキシ言われてて泣く(作るの2ヶ月くらいかかりました(<br>
漫画とかの項目は半分以上手作業で書きました、それ以外の構造が似てるやつはチャチャッとやってわかんないのはAIにやらせました(あべまとか)。フロントはAIです。手作業でやったら53みたいなUIできたのでご愛嬌<br>
改造おkです(改造のしようがないけど)<br>
# 言い訳
あべまはpc対応めんどかったです。<br>
xとかInstagramもできそうだけどモチベが湧きません<br>
正直最初は身内用のつもりでやっていたのでYoutubeはNocookieのみです、eduは気が向いたらやります<br>
vercelはサーバーレスなのでwebsocketが使えず、半分以上のサイトが使えなくなります。ご了承を<br>



