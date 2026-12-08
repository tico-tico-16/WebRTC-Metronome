# Architecture Overview

このドキュメントは、P2P同期メトロノームの構成を短時間で把握するための概要です。実装が変わった場合は、READMEとあわせて更新してください。

## 1. Project Structure

```text
[Project Root]/
├── frontend/
│   ├── index.html             # トップページ
│   ├── style.css              # トップページのスタイル
│   ├── host/
│   │   ├── index.html         # ホスト画面
│   │   ├── style.css          # ホスト画面のスタイル
│   │   ├── main.ts            # ホスト画面のUI制御（メトロノーム・曲のタブ、再生・停止）
│   │   ├── songEditor.ts      # 曲タブの表示と操作（保存した曲、セクションのカード、開始位置、カウントイン）
│   │   ├── songPlayback.ts    # 曲の開始メッセージと途中参加者へ送る再生状態
│   │   ├── status.ts          # 参加者ごとの状態ラベルと接続済み参加者数
│   │   ├── signaling.ts       # ホスト側WebSocketシグナリング
│   │   ├── webrtc.ts          # ホスト側WebRTC PeerConnection管理
│   │   ├── clockSync.ts       # ホスト時刻とping/pong応答
│   │   └── metronome.ts       # 音声有効化待ちと共通エンジンへの委譲
│   ├── client/
│   │   ├── index.html         # 参加者画面
│   │   ├── style.css          # 参加者画面のスタイル
│   │   ├── main.ts            # 参加者画面のUI制御
│   │   ├── signaling.ts       # 参加者側WebSocketシグナリング
│   │   ├── webrtc.ts          # 参加者側WebRTC PeerConnection管理
│   │   ├── clockSync.ts       # 参加者側のRTT/offset/jitter推定
│   │   └── metronome.ts       # 音声有効状態・時刻変換と共通エンジンへの委譲
│   ├── shared/
│   │   ├── webrtcConfig.ts    # ホスト・参加者共通のICEサーバー設定
│   │   ├── signalingSocket.ts # ホスト・参加者共通のシグナリングWebSocket（登録、ping/pongによる接続維持、受信JSONの解釈）
│   │   ├── controlValues.ts   # BPM・拍子・発声補正の範囲と正規化、拍子プリセット、BPMの増減、タップテンポ
│   │   ├── clockStability.ts  # 時計同期が安定したかの判定
│   │   ├── wakeLock.ts        # 再生中の画面の自動ロック防止（Screen Wake Lock、非対応なら何もしない）
│   │   ├── ui/
│   │   │   ├── base.css       # ホスト・参加者共通のスタイルと色の変数
│   │   │   ├── beatDisplay.ts # 拍子の数の多角形と動く点、中央のBPM・カウントダウン、曲のセクションと小節の行の表示部品
│   │   │   ├── beatPolygon.ts # 多角形の頂点と点の位置の計算
│   │   │   ├── playback.ts    # 停止・カウントダウン・再生中の判定
│   │   │   ├── labels.ts      # 接続状態・エラー・同期状態・拍子・曲の位置と長さの表示文言
│   │   │   └── outputOffsetControl.ts # 発声補正のスライダーと数値入力の連動
│   │   ├── song/
│   │   │   ├── model.ts       # 曲（セクションの並び）の型、範囲の正規化、長さと小節番号
│   │   │   ├── plan.ts        # 曲の再生計画（カウントイン、セクション境界の設定変更、終了時刻）と再生位置・開始位置
│   │   │   ├── edit.ts        # 曲とセクションの編集（追加・削除・並べ替え・値の更新、曲の新規・削除と自動の曲名）
│   │   │   └── storage.ts     # 保存した曲のlocalStorageへの読み書き（使えないときはメモリ）
│   │   └── metronome/
│   │       ├── beat.ts        # 拍間隔・拍位置の純粋関数
│   │       ├── engine.ts      # 拍管理と先読み予約、現在拍と拍の中の位置・次の強拍・発音までの遅れの照会
│   │       ├── configChange.ts # 設定変更の適用拍（アンカー）と、開始前の参加者が受けた変更のまとめ
│   │       ├── clickOutput.ts # AudioContextの有効化とクリック生成
│   │       └── vibrationOutput.ts # 振動設定・予約・取消し
│   ├── tests/
│   │   ├── helpers/browser.ts # 手動時計・タイマー・ブラウザAPIのモック
│   │   ├── metronome.test.ts  # 既存の役割別APIに対する回帰テスト
│   │   ├── metronomeEngine.test.ts # ブラウザに依存しないエンジンのテスト
│   │   ├── songPlan.test.ts   # 曲の正規化と長さ、再生計画の境界時刻・カウントイン・途中開始、再生位置
│   │   ├── songPlayback.test.ts # 参加者が受けた再生計画からの開始保留と途中参加
│   │   ├── songLibrary.test.ts # 曲の編集と、保存した曲の読み込み・正規化・上限・ストレージが使えないとき
│   │   ├── hostSongPlayback.test.ts # ホストの曲の開始メッセージと、曲の再生中に途中参加者へ送る状態
│   │   ├── wakeLock.test.ts   # 画面ロック防止の取得・解放・再表示時の再取得
│   │   ├── controls.test.ts   # 入力値の正規化、BPMの増減、タップテンポ、接続済み参加者数
│   │   ├── uiState.test.ts    # 再生状態・同期判定・表示文言
│   │   ├── signaling.test.ts  # シグナリングWebSocketの接続先・登録・ping/pong・切断時の処理
│   │   └── beatPolygon.test.ts # 多角形の頂点と点の位置
│   ├── package.json           # Vite配信、frontend build、QR生成依存
│   ├── tsconfig.json          # frontend用TypeScript設定
│   └── vite.config.ts         # ViteのMPA設定
├── server/
│   ├── src/
│   │   ├── index.ts           # Worker entrypoint
│   │   ├── room.ts            # Durable Objectによる部屋単位の接続管理
│   │   ├── origins.ts         # WebSocket接続元Originの許可判定と参加者URL
│   │   └── protocol.ts        # シグナリングメッセージの検証、宛先の制限、参加者数の上限
│   ├── tests/
│   │   ├── origins.test.ts    # Origin許可判定と参加者URLのテスト
│   │   ├── protocol.test.ts   # メッセージ検証・宛先の制限・参加者数の上限のテスト
│   │   └── tsconfig.json      # Workers型を含めないテスト用TypeScript設定
│   ├── package.json           # Wrangler実行スクリプト
│   ├── tsconfig.json          # server用TypeScript設定
│   ├── worker-configuration.d.ts # Wrangler生成のWorker型定義
│   └── wrangler.jsonc         # Worker、Durable Object、migration、observability、許可Origin・参加者数の上限の設定
├── shared/
│   └── types.ts               # frontend/server で使う共有型
├── scripts/
│   └── dev.ts                 # frontend/serverの一括起動と開発URL表示
├── README.md                  # セットアップと起動方法
├── package.json               # Bunスクリプトと依存関係
├── bun.lock                   # Bunロックファイル
├── tsconfig.json              # TypeScript設定
└── ARCHITECTURE.md            # このドキュメント
```

## 2. High-Level System Diagram

```text
                 HTTP :3000/host/
        ┌────────────────────────┐
        │     Host Browser        │
        │  UI / Web Audio / RTC   │
        └───────────┬────────────┘
                    │ WebSocket signaling only
                    │ ws://<host-ip>:3001/ws/host
                    ▼
        ┌────────────────────────┐
        │ Cloudflare Worker       │
        │ + Durable Object Room   │
        └───────────┬────────────┘
                    │ WebSocket signaling only
                    │ ws://<host-ip>:3001/ws/client?room=<roomId>
                    ▼
        ┌────────────────────────┐
        │   Participant Browser   │
        │  UI / Web Audio / RTC   │
        └────────────────────────┘

Frontend static files are served separately by Vite:
  /        -> frontend/index.html
  /host/   -> frontend/host/index.html
  /client/ -> frontend/client/index.html

Host Browser ── WebRTC DataChannel ── Participant Browser
          control: config / start / stop / state_snapshot
          sync:    ping / pong / sync_report
```

serverはWebRTC接続を成立させるためのシグナリングだけを中継します。frontendはViteでトップページ、ホスト画面、参加者画面を配信します。メトロノームのBPM、拍子、開始時刻、停止命令、同期レポートは、ホストブラウザと各参加者ブラウザのWebRTC DataChannelで直接送受信されます。音声データは送信せず、各端末がWeb Audio APIでクリック音を生成します。

## 3. Core Components

### 3.1. Frontend Static Serving

Name: Vite frontend

Description: `frontend/package.json` の `dev` は Vite を `--host 0.0.0.0 --port 3000 --strictPort` で起動します。ViteのMPA設定により、トップページ `/`、ホスト画面 `/host/`、参加者画面 `/client/` を配信します。TypeScript、CSS、HTML内のローカルアセット参照はViteが処理します。トップページからホスト画面へ移動でき、ホスト画面はサーバーから返された参加者URLをもとにQRコードを生成します。

Technologies: Vite, TypeScript, HTML/CSS, `qrcode`

### 3.2. Signaling Server

Name: Cloudflare Worker signaling server

Description: `server/src/index.ts` が Worker entrypointです。`/ws/host` へのWebSocket接続ではランダムな部屋IDを作成し、`/ws/client?room=<roomId>` へのWebSocket接続では指定された部屋IDを使います。どちらも `env.ROOMS.idFromName(roomId)` で同じ Durable Object に転送します。リクエスト、登録、シグナリング転送、切断などをJSON形式で記録し、Wrangler設定でWorkers Logs、Invocation Logs、Workers Tracesを有効化しています。

WebSocket接続では `Origin` ヘッダーを確認し、`server/wrangler.jsonc` の `ALLOWED_ORIGINS`（カンマ区切り）に一致する場合と、ホスト名が `localhost`・`127.0.0.1`・`[::1]`・プライベートIPv4（10/8、172.16/12、192.168/16）の場合だけ受け付けます。後者は `bun run dev` をLAN内で設定なしに使うためです。`Origin` がない・不正・許可外の接続は、理由を記録して403で拒否します（ブラウザはWebSocket接続に必ず `Origin` を付けます。ブラウザ以外のクライアントは任意の値を送れるため、防げるのは他サイトの画面からの接続です）。受け付けた `Origin` は `frontendOrigin` としてDurable Objectへ渡して参加者URLの組み立てに使い、空の場合は `ALLOWED_ORIGINS` の先頭を使います（シグナリングサーバー自身のOriginは使いません）。判定は `server/src/origins.ts` の純粋関数です。

受信したフレームは `server/src/protocol.ts` で検証します。64K文字を超えるもの、テキスト以外、JSONでないもの、未知の `type`（`registered` などサーバーからの送信専用の型を含む）、項目が欠けたり型が違ったりするもの（`register` の `role`、`offer`/`answer`/`ice` の空でない `to` と `sdp`/`candidate` オブジェクト）には `error` を1回返して無視し、ソケットは閉じません。転送するメッセージは既知の項目だけで組み立て直し（`from` はサーバーが付けます）、送信元が加えたほかの項目は相手に届きません。

シグナリングのWebSocketは、通信のない時間が続くとキャリアNATや企業のプロキシに切られることがあります。ホストの接続が切れると部屋の参加者全員が切断されるため、ホスト・参加者のブラウザは共通の `frontend/shared/signalingSocket.ts` で、接続中は30秒ごとにテキスト `ping` を送ります。10秒以内に `pong` が返らなければ `close()` を呼び、ブラウザの `close` イベントを待たずにその場で切断時の処理を行います（切れた接続では `close` イベントが遅れることがあるためです）。`pong` はJSONとして解釈する前に取り除き、JSONでない受信は記録して無視します。タイマーは切断時にすべて止めます。サーバー側はDurable Objectのコンストラクタで `setWebSocketAutoResponse` を設定し、`ping` には実行環境が `pong` を直接返すため、ハイバネーション中のDurable Objectを起こしません。

`origins.ts` と `protocol.ts` は `cloudflare:workers` に依存せず、`server/tests/` のBunテストで検証します（型チェックはWorkers型を含めない `server/tests/tsconfig.json` で別に行います）。

Technologies: Cloudflare Workers, Wrangler, TypeScript, WebSocket

### 3.3. Room Management

Name: Durable Object room registry

Description: `server/src/room.ts` の `RoomDurableObject` が部屋IDごとにホスト1台と複数参加者を管理します。ホストが部屋を作成すると参加者URLが発行され、参加者は共有URLの `room` パラメータで対象部屋へ自動参加します。参加者が接続するとホストへ `client_joined` を通知し、以後の `offer`、`answer`、`ice` を同じ部屋内の宛先へ転送します。参加者が送れるのはホスト宛て（`host` またはホストのID）だけで、ほかの参加者宛てはエラーを返して記録します。別の参加者からofferを受け取ると、ホストとの接続が切り替わってしまうためです。ホストは参加者IDを宛先にし、自分自身には送れません。1部屋の参加者数（ホストを除く）は `MAX_PARTICIPANTS`（既定50）までで、上限に達した部屋へ参加しようとした参加者には `Room is full.`（画面では「部屋が満員です」）を送って切断します。部屋一覧や参加者による部屋検索はありません。

Technologies: Durable Objects, WebSocket Hibernation API, TypeScript

### 3.4. Host Application

Name: Host browser app

Description: ホストだけが部屋作成、BPM、拍子、再生・停止を操作できます。再生・停止は1つのボタンで切り替え、入力欄などにフォーカスがないときはSpaceキーでも操作できます（案内はボタンの `title` に表示）。PC幅（761px以上）では演奏パネルの中を、左に拍表示と再生ボタン、右にBPM・拍子・バイブレーション・詳細設定と2列に分け、表示領域の高さ650px程度のノートPCでも詳細設定を閉じた状態ならスクロールせずに収まります。左右は別の箱なので、詳細設定を開いても拍表示は動きません。右の列の先頭には「メトロノーム」「曲」のタブがあり、BPM・拍子はメトロノームタブ、曲の編集は曲タブ（3.10）に置き、バイブレーションと詳細設定はタブの下で両方に共通です（再生ボタンとSpaceキーは選んでいるタブの内容を再生します）。画面全体の幅は表示領域いっぱい（上限1920px。超横長のモニターでは拍表示と操作が離れすぎないよう中央に寄せます）、右の操作の列は画面幅に合わせて360〜460pxです。拍表示の大きさはPC幅のときだけ、左の列の幅と「画面の高さから他の要素を引いた高さ」の小さい方いっぱいになり（最小200px）、大きな画面ほど大きく表示されます（`svh` 基準のため、モバイルブラウザのバーの出入りでは変わりません。参加者画面も同じ規則です）。スマホ幅では今までどおり1列に並べます。スクロールバーの幅は常に確保し、ヘッダーはPC幅では1行、狭い幅では2行に固定して、長い状態表示は省略記号で切り、全文は `title` で表示します。ただしエラーは、接続が止まった後に出るものなので、省略せず折り返して全文を表示します（参加者画面も同じ）。BPMは数値入力に加えて±1・±5ボタン、スライダー（離したときに送信）、タップテンポ（3回目のタップから直近の間隔の平均を反映し、2秒空くとやり直し）で変更できます。数値欄では小数も入力でき、ボタン・スライダー・タップは整数で変更します。スライダーのドラッグ中や数値欄の入力途中の値は、確定するまで再生・送信・途中参加者への状態には使いません。拍子は2/4・3/4・4/4・5/4・6/8・7/8のプリセットか、分子（0から16、0は強拍なし）と分母（2・4・8・16）で指定します。BPMは分母の音符を1拍として数えるため、6/8・BPM 120では八分音符が毎分120回鳴ります。BPMは30から240で、範囲外の入力は確定時に補正した値を入力欄へ戻します。BPMと拍子は再生中も変更でき、ホストが告知した拍（0.4秒以上先のまだ予約していない拍、拍子の変更では次の1拍目）から全端末が同時に切り替えます。自動補正しきれない端末固有の出力遅延を手動調整するため、詳細設定で-500msから500msの発声補正をスライダーと数値で設定できます。画面上部のヘッダーに接続状態を表示し、中央の拍表示には、拍子の分子と同じ数の頂点を持つ多角形（1拍目が真上、時計回り）を描き、点が辺の上を一定速度で進んで拍の瞬間に次の頂点へ着きます。拍子0・1は円（点が1拍で一周）、2は縦の線分を上下に往復します。拍の直後はその拍の頂点（拍子0では円）を強調し、多角形の中央にはBPM、下に拍子を表示します。開始前は点が1拍目の頂点で待ち、中央に開始までの秒数を表示します。点の位置は発声補正の分だけ遅らせて、実際に音が聞こえる時刻に合わせます（端末の出力遅延は、クリックをその分早めに予約して打ち消します）。動きを減らす設定（`prefers-reduced-motion`）では点を動かさず、拍の直後だけの頂点（拍子0では円）の強調で拍を示します。図形は画面読み上げ用に、状態（停止中・開始までの秒数・何拍目か）と拍子・BPMをまとめたラベルを持ちます。参加者一覧は常時表示せず、ヘッダーの参加者ボタン（●と接続済みの人数）から開く参加者ダイアログにまとめます。●の色は、0人なら灰、切断された参加者がいれば赤、接続中・同期中の参加者がいれば黄、全員同期済みなら緑です。ダイアログには参加者一覧と、招待用の大きなQRコード、参加者URL、「コピー」ボタン、その横の共有ボタン（四角から上向きの矢印が出るアイコン）を表示し、部屋作成の直後に一度だけ自動で開きます。Clipboard APIが使えない環境（LAN IPのHTTPなど）では、コピーの代わりにURLを選択状態にします。共有ボタンはWeb Share API（`navigator.share`）で端末の共有メニューを開き、参加者URLだけを渡すので、LINEやDiscordなどへそのまま送れます。Web Share APIがないブラウザ（PCのFirefoxなど）やLAN IPのHTTPでは共有ボタンを表示しません。参加者ごとに接続中・同期中・同期済み・切断の状態とRTT、offset、jitterを表示し、参加者数には接続が確立した参加者だけを数えます。画面の文言は日本語で、シグナリングサーバーが英語で返す既知のエラーも日本語に置き換えて表示します。各参加者に対して1つの `RTCPeerConnection` を作り、`control` と `sync` の2つのDataChannelを開きます。

再生中に画面ロックや着信などでAudioContextが止まると、再生ボタンの下に「音声が中断されました。画面をタップすると再開します」と表示し、ページの再表示時と次のタップ・キー操作で再開を試みます。止まっている間も拍の進行（表示・振動）は続けますが、時計の止まった音声へはクリックを送らないため、再開時にまとめて鳴らず拍の位置から続きます。再生中はScreen Wake Lockで画面の自動ロックを防ぎ（非対応の端末では何もしません）、停止で解放します。

Technologies: TypeScript, WebRTC, Web Audio API, HTML/CSS

### 3.5. Participant Application

Name: Participant browser app

Description: 参加者はホストから共有されたURLまたはQRコードで開くと自動参加し、ブラウザの自動再生制限を解除する「音を有効にする」と、詳細設定の-500msから500msの手動発声補正を操作します。音声を有効にするまでは画面上部に大きな案内を表示し、有効化後は設定欄に「音声オン」と表示します。中央にはホストと共通の多角形の拍表示と同期状態を置き、RTT、offset、jitterは「接続の詳細」に表示します。接続状態はWebRTCの内部状態名ではなく日本語の文言で表示し、切断や接続失敗、サーバーのエラー時には再接続ボタン（ページの再読み込み）を表示します。ホスト・参加者とも、振動APIに非対応の端末ではバイブレーション設定に非対応である旨を表示します。ホストから受け取った状態に従ってローカルでクリック音を予約再生します。`sync` DataChannel上のping/pongからRTT、offset、jitterを推定し、ホスト時刻をローカル時刻へ変換します。再生中に参加した場合は次の強拍を開始基準として受け取り、時計同期が安定し、かつ音声が有効になるまで再生開始を保留します。ホストが曲を再生しているときは再生計画も受け取り、計画の元の開始時刻から拍の並びを組み立て直すので、曲の途中で参加してもホストと同じ拍で鳴らします。終了時刻を過ぎると（発声補正を含めて聞こえる時刻で判定）ホストの `stop` を待たずに停止し、終了後に届いた計画では再生を始めません。ホストまたはシグナリングとの接続が失われた場合は、再生と時計同期を停止します。

音声を有効にした後にAudioContextが止まった場合は、上部の案内を「音声が中断されました」と「音を再開する」ボタンに切り替えて再表示し、ページの再表示時と次のタップ・キー操作でも再開を試みます。再開すると止まっている間の拍を飛ばして拍の位置から続き、保留中の再生開始も進めます。ホストが再生中の間はScreen Wake Lockで画面の自動ロックを防ぎ、停止・ホストの切断・シグナリングの切断で解放します。

Technologies: TypeScript, WebRTC, Web Audio API, HTML/CSS

### 3.6. Metronome Scheduling

Name: Local Web Audio scheduler

Description: ホスト・参加者は共通の `MetronomeEngine` に拍管理と先読み予約を委譲します。`ClickOutput` は `OscillatorNode` と `GainNode` でクリック音を生成し、`VibrationOutput` は振動の設定・予約・取消しを管理します。1拍目は高い音、それ以外は低い音です。拍子0では強拍を付けません。

エンジンには端末の現在時刻、ホスト時刻から端末時刻への変換、周期タイマー、音声・振動出力、予約可能状態の判定を注入します。ブラウザAPIや `ClockSync` への直接依存はありません。ホストの時刻変換は恒等関数、参加者は予約ごとに時計同期の変換関数を評価します。時刻・拍間隔は秒、タイマー間隔・振動時間・UIの発声補正はミリ秒です。拍間隔は `60 / BPM` 秒で、拍子の分母（`beatUnit`）は表示と通信にだけ使い、拍間隔の計算には使いません。拍表示のために、エンジンは予約済みの拍から「何拍目か」に加えて「その拍の中のどこにいるか（0〜1、その拍の長さで割った値）」を返し、予約済みの最後の拍を過ぎると1で止めます。まだ予約がないとき（参加者が音声を有効にする前など）は、開始時刻と設定から同じ値を計算します。エンジンは各クリックを、端末が報告する出力遅延 `AudioContext.outputLatency`（Safariなど非対応の環境では `baseLatency`、それもなければ0）の分だけ早めて予約します。ブラウザが報告する値なので0〜0.5秒に収め、有限の数でなければ0として扱います。これによりクリックは「拍のホスト時刻＋発声補正」に聞こえ、出力遅延の大きい端末（Androidの20〜80ms、Bluetoothの100〜250msなど）も手動調整なしで他の端末とそろいます。`outputLatency` を報告しない環境のBluetooth機器などでは自動補正が効かないため、発声補正は±500msまで設定できます。振動はWeb Audioの出力を通らないため、クリックが聞こえる時刻に合わせて予約します。そのため、拍表示が見込む「音が聞こえるまでの遅れ」は発声補正だけです。エンジンは各拍を予約した時点の発声補正を使って「その拍が聞こえるホスト時刻」を記録し、表示はそれをもとに、最も新しく聞こえた拍とその中の位置を描きます（発声補正を大きく下げた直後は、聞こえる順番が拍の順番と入れ替わることがあるため）。拍の中の位置は「この拍が聞こえた時刻」から「次の拍が聞こえる時刻」までの割合で、補正の変更でクリックの間隔が伸び縮みしても、点はクリックが聞こえる瞬間に頂点へ着きます。開始前のカウントダウンも、最初のクリックが予約済みならその聞こえる時刻で終わります。そのため再生中に発声補正を変えても、すでに予約したクリックと表示はずれません。

25ms間隔のタイマーは直接発音には使わず、180ms先までのクリック音をWeb Audio APIへ予約します。20msを超えて遅れた拍は予約せずに進め、予約履歴は64拍まで保持します。発声補正と出力遅延は `audioNow + (hostToLocalTime(beatHostTime) - localNow) + offsetSeconds - latency` の最後に加減し、先読みと遅延許容の判定もこの時刻で行います。どちらも履歴のホスト時刻・拍番号には反映しません。

既存の `HostMetronomeScheduler` / `MetronomeScheduler` の公開メソッドとimport元を維持しています。ホストの `start()` は音声有効化を待機します。参加者の `start()` は同期的で、別途音声を有効化し、AudioContextがrunningの場合に予約を進めます。ホストの予約判定は従来どおりAudioContextの存在のみです。

再生中のBPM・拍子変更は、ホストが切り替える拍（アンカー）を決めて `config` メッセージで送り、全端末がその拍で切り替えます。アンカーは新しい設定で鳴らす最初の拍のホスト時刻 `applyAtHostTime` と小節内の拍番号 `beatInBarAtApply`（拍子0では0）で、ホストがまだ予約していない拍のうち0.4秒後（先読み0.18秒、タイマー25ms、通信遅延と出力遅延の目安の合計）以降の最初の拍、拍子（分子・分母）の変更では小節が途中で切れないよう次の1拍目を選びます。エンジンはアンカーの拍まで今の設定で予約を続け、そこから新しい設定と拍番号で進めるので、受信時刻やタイマーの位相が端末ごとに違っても拍の時刻とアクセントは一致します。変更が遅れて届き、アンカーより後の拍まで予約済みだった端末では、予約済みのクリックは取り消せないため古い設定の拍はそれ以上予約せず、まだ扱っていない最初の拍から新しい拍の並びで続けます。停止中の変更はアンカーを0として送ります。音声の有効化や時計同期を待って開始を保留している参加者は、届いた変更を `configChange.ts` の純粋関数で開始基準と変更の列にまとめ、開始時にすでに来たアンカーは開始基準に置き換え、まだ先のものは最初の予約より前にエンジンへ渡します。途中参加用の開始基準（次の強拍の照会）もエンジンが保留中の変更を含めて求め、最新の設定が適用された後の1拍目を返すので、スナップショットの設定と開始時刻は1つの拍の並びを表します。拍表示の図形とBPMは聞こえている拍の設定で描くため、変更が聞こえた時点で切り替わります。

曲（セクションごとの「BPM・拍子・小節数」の並び、拍子は1〜16）は、`frontend/shared/song/plan.ts` の `buildPlaybackPlan` が、開始セクション・小節とカウントイン（0〜2小節、開始セクションの設定）から再生計画に変換します。計画は開始時刻と最初の設定、カウントインと各セクションのセグメント、2つ目以降のセグメントの最初の拍に置く設定変更（`beatInBarAtApply: 1`、同じ設定でも置きます）、終了時刻からなり、エンジンは通常の開始と同じく「開始設定とアンカー付き変更の列」として受け取ります。終わりがあるのは曲だけで、`StartOptions.endHostTime` 以降の拍は予約しません。次の拍が終了時刻に達すると周期タイマーを止めますが、表示が最後の拍を描き終えられるよう予約済みの拍は `stop()` まで残し、次の強拍とアンカーの照会も終了時刻以降は返しません。終了時刻のない通常のメトロノームは従来どおり停止まで続きます。拍の時刻は、開始または変更が適用された拍を起点に「起点＋拍数×拍間隔」で求めます。ホスト時刻はエポック秒（約1.8×10⁹）のため、拍間隔を1拍ずつ足すと加算ごとの丸めが積み重なり、拍間隔が2進小数でないテンポ（100 BPMの0.6秒など）では数十拍で比較の許容誤差（1µs）を超えて計画の境界より手前にずれ、境界の直前に古い設定のクリックが1つ余分に予約されるためです。計画の境界も同じ式で求めるので、どの端末がどの拍から加わっても同じ時刻になります。表示用に、`planPositionAt` がある時刻のセクション名と小節番号（曲の通し番号、カウントインは数えません）を返します。

Technologies: Web Audio API

### 3.7. Clock Synchronization

Name: DataChannel ping/pong clock sync

Description: 参加者は `sync` DataChannelで350msごとにpingを送り、ホストからpongを受け取ってRTT、offset、jitterを推定します。直近12サンプルを保持し、RTTが小さい5サンプルを優先してoffsetを平均化します。5サンプル以上かつjitterが25ms未満になるまで「同期中…」と表示し、同期が安定してから保留中の再生を開始します。この安定判定は `frontend/shared/clockStability.ts` にあり、ホストも `sync_report` のサンプル数とjitterから参加者ごとの同期状態を表示するのに使います。

Technologies: WebRTC DataChannel, `performance.timeOrigin`, `performance.now`

### 3.8. WebRTC Connectivity

Name: Shared ICE configuration

Description: ホストと参加者は `frontend/shared/webrtcConfig.ts` の共通 `RTCConfiguration` を使います。ICEサーバーには無料公開STUNサーバー `stun:stun.l.google.com:19302` を設定しています。TURNサーバーは設定していないため、対称NATやUDP制限などがあるネットワークではP2P接続を確立できない場合があります。シグナリングのメッセージは前の処理の完了を待たずに処理されるため、`setRemoteDescription` の完了前に届いたICE候補は `frontend/shared/peerSignals.ts` の `IceCandidateQueue` に保持し、完了後に届いた順で追加します（それ以降の候補はすぐに追加します）。SDPを適用できなかった場合は、ホストの参加者ダイアログでは切断、参加者画面では接続失敗として表示します。参加者は、送信元IDが `host-` で始まるホストからの `offer`・`ice` だけを受け付けます。

Technologies: WebRTC, ICE, STUN

### 3.9. Shared Types

Name: Shared protocol types

Description: `shared/types.ts` に、シグナリング、制御メッセージ、同期メッセージ、メトロノーム設定の型を集約します。frontend と server の両方が同じプロトコル型を参照します。ホストが曲を再生しているときは `start` と `state_snapshot` に任意の `plan`（`PlaybackPlanMessage`：変更の列、終了時刻、セグメント、曲の小節数）が付き、`startHostTime` と設定は計画の開始時刻（カウントインの最初の拍）と最初の設定になります。スナップショットでも、次の強拍ではなく計画の元の開始時刻を送ります。serverのWorker runtime型は `server/wrangler.jsonc` から `wrangler types` で生成した `server/worker-configuration.d.ts` を使います。

Technologies: TypeScript

### 3.10. 曲練習（曲タブ）

Name: Host song tab

Description: ホストの曲タブでは、セクション（名前・BPM・拍子・小節数）を並べた曲を編集して再生します。タブは停止中だけ切り替えられます。選んだタブは保存せず、ホスト画面を開いたときは常にメトロノームタブを表示します（曲は必要な人だけが使うため）。曲の編集に部屋は不要で、再生には従来どおり部屋が必要です。

曲はこの端末の `localStorage`（`p2p-metronome:songs` に曲の配列、`p2p-metronome:current-song` に開いている曲のID）に、編集のたびにすぐ保存し、次回は最後に開いていた曲を開きます（`frontend/shared/song/storage.ts`）。保存できるのは50曲までです。読み込みでは各曲を `normalizeSong` で正規化し、オブジェクトでない項目は捨て、重複したIDには新しいIDを付けます。曲名が空の曲には「曲 N」（ほかの曲が使っていない最小のN）を付け、1曲もなければ既定の曲（120 BPM・4/4・8小節のセクション1つ）を作ります。ストレージを開けない環境ではメモリに保存し、ページを閉じるまで編集できます。書き込みが拒否されても画面の編集は続きます。「新規」は既定の曲を自動の曲名で追加して開き、「削除」は確認のうえ削除して次の曲（最後の曲なら前の曲）を開きます。最後の1曲を削除すると既定の曲を作ります。曲名を空にすると、入力を終えたときに自動の曲名を付けます。

セクションのカードでは名前（任意、40文字まで）、BPM（30〜240、小数可）、拍子（分子1〜16、分母2・4・8・16）、小節数（1〜999）を入力し、上下で並べ替え、削除します（最低1つ）。追加したセクションは最後のセクションのテンポ・拍子・小節数を引き継ぎ、名前は空です。数値は確定時（`change`）に正規化して入力欄へ戻し、空欄や数値でない入力では元の値を残します。名前と曲名は入力中も保存します。編集は `frontend/shared/song/edit.ts` の純粋関数で行い、画面は `frontend/host/songEditor.ts` が組み立てます。構成の変更（追加・削除・並べ替え・曲の切り替え）ではカードを作り直し、値の変更では入力欄をその場で更新してフォーカスを保ちます。カードの下に合計の小節数と長さ（約M分S秒）を表示します。開始位置はセクションとその中の小節（1〜そのセクションの小節数）で選び、曲を切り替えると最初のセクションの1小節目に戻り、並べ替えや削除では選んだセクションに追従します。カウントインはなし・1小節（既定）・2小節で、開始位置のテンポと拍子で数えます。

再生ボタン（またはSpaceキー）では、`buildPlaybackPlan` で2秒後からの再生計画を作り、ホストのエンジンへ開始設定・変更の列・終了時刻を渡して、`start` に計画を付けて送ります（`frontend/host/songPlayback.ts`）。曲の再生中に参加した端末へのスナップショットは、計画の元の開始時刻と最初の設定に計画を付けます。メトロノームタブの設定（`appliedConfig`）は曲で変わらず、曲の再生中に届いたメトロノームの設定変更は無視します。終了時刻が聞こえる時刻（発声補正を含む）を過ぎると、ホストは自分の再生を止めますが、`stop` は送りません。参加者はそれぞれ自分の発声補正で終了が聞こえた時点で止まるため、ホストより補正の大きい参加者の最後のクリックが `stop` で消えることがありません。停止ボタンによる途中の停止は従来どおり `stop` を送ります。

拍表示の拍子の下には、曲のときだけ「セクション名　小節 n / N」（曲の通し番号、名前がなければ「セクション k」）の行を出し、カウントイン中は「カウントイン　n / N 小節」とし、上の「再生中」も「カウントイン」にします。位置は `planPositionAt` で聞こえている時刻（現在時刻−発声補正）から求めるので、ホストと参加者で同じときに切り替わります。開始前のカウントダウン中と、ホストが曲タブで停止しているときは開始位置を表示し、停止中のホストの拍表示は開始セクションのBPM・拍子で描きます。メトロノームの再生中や参加者の停止中は行を出さず、従来と同じ表示です。PC幅では行の高さの分だけ図形を小さくし、再生ボタンの位置を変えません。

再生中は両方のタブと曲タブのすべての入力・ボタンを無効にして「再生中は構成と開始位置を変更できません。」の案内を出し、聞こえているセクション（カウントイン中は開始セクション）のカードを強調して「再生中　n / N 小節」（そのセクションの中の小節、カウントイン中は「カウントイン　n / N 小節」）を表示します。カードの表示は小節が変わったときだけ更新します。

Technologies: TypeScript, Web Storage API, HTML/CSS

## 4. Development & Testing Environment

Local Setup Instructions:

```bash
bun install
bun run dev
```

ルートの `scripts/dev.ts` がViteとWranglerを子プロセスとして一括起動し、localhostと検出したLAN IPv4アドレスの開発URLを表示します。ローカル起動後、トップページは `http://localhost:3000/`、ホスト画面は `http://localhost:3000/host/` で開きます。同一LAN内のスマホや別PCから参加する場合は、ホスト画面も `http://<LAN IP>:3000/host/` で開き、表示される `http://<LAN IP>:3000/client/?room=<roomId>` またはQRコードを使って参加します。

Production:

- Frontend: Cloudflare Pages (`https://metronome.tico-tico.com/`)
- Signaling server: Cloudflare Workers + Durable Objects (`metronome-signal.tico-tico.com`)
- Observability: Workers Logs, Invocation Logs, Workers Traces

Testing:

```bash
bun run test
bun run typecheck
bun run build:frontend
```

自動テストにはBun標準の `bun:test` を使用します。`frontend/tests/metronome.test.ts` はホスト・参加者の既存公開APIに対する回帰テストで、共通化前に成功する状態を確立し、共通化後も同じ期待値を使っています。ブラウザAPIのモックは各テスト後に復元し、グローバルを差し替えるスイートは `describe.serial` で直列実行します。`metronomeEngine.test.ts` はブラウザのグローバルを用意せず、注入した依存だけで予約を検証します。`controls.test.ts` は、画面から切り出した入力値の正規化、拍子のプリセットと分母、BPMの増減、タップテンポ、接続済み参加者数の判定を検証します。`uiState.test.ts` は、再生状態（停止・カウントダウン・再生中）、ホストの参加者ボタンの人数と状態の集約、時計同期の安定判定、接続状態・エラー・同期状態・拍子とBPMの表示文言と拍表示の読み上げ用ラベル、ホストの参加者状態ラベルを検証します。`beatPolygon.test.ts` は、拍子ごとの図形の種類、頂点の位置、点の位置（辺の上の補間、最後の拍から1拍目への折り返し、円の一周）を検証します。`songPlan.test.ts` は、曲の正規化（範囲外の値、セクション数・小節数の上限、数値でない入力）、長さと小節番号、再生計画の境界時刻（テンポ・拍子の混在、途中開始、カウントイン）と再生位置・開始位置を、`songPlayback.test.ts` は、参加者が受けた計画からの開始保留と途中参加を検証します。`songLibrary.test.ts` は、セクションと曲の編集（追加・削除・並べ替え・値の正規化、自動の曲名、新規・削除）と、手書きの `FakeStorage` を使った保存した曲の読み込み・保存（正規化、壊れたデータ、50曲の上限、読み書きできないストレージとメモリへの切り替え）を、`hostSongPlayback.test.ts` は、ホストの曲の `start` メッセージと、曲の再生中に途中参加者へ送るスナップショットを検証します。`uiState.test.ts` では、曲の位置・開始位置・カードの進行・長さ・開始位置の選択肢の文言も検証します。

対象は拍子0・1・3・4、開始境界・途中開始、先読みと遅延許容、時計差・発声補正、設定更新、現在拍・聞こえている拍の中の位置・強拍の照会、音が聞こえるまでの遅れ（再生中の発声補正の変更を含む）、音声有効化の遅延・拒否、音声パラメータ、振動、周期タイマーの停止と再開始、曲の終了時刻と再生計画（エポック秒のホスト時刻を含む）です。内部フィールドではなく、拍照会と出力予約の時刻・アクセントを確認します。共通コードとテストもfrontendの型チェックに含めます。

今後も各リファクタリングの前に対象と影響範囲のテストを追加し、変更後は蓄積した全テストを実行します。不具合修正では、その項目の着手時に正しい期待動作を決め、修正前に失敗する再現テストを追加します。

CIは `.github/workflows/ci.yml` のGitHub Actionsで、`main` へのpushとプルリクエストごとに、`bun install --frozen-lockfile` の後でテスト・型チェック・frontendのビルドと、デプロイしない `wrangler deploy --dry-run` によるWorkerのビルドを実行します。

`server/wrangler.jsonc` を変更した場合は、Wranglerの生成型も更新します。

```bash
bun run --cwd server types
```

ブラウザの結合確認は、同一PCの複数ブラウザタブまたは同一Wi-Fi内の複数端末で、トップページからの遷移、部屋作成、参加者ダイアログの表示（作成直後の自動表示、参加者ボタンの●の色、一覧、招待のコピーと共有）、共有URL/QRからの自動参加、音声の有効化、再生・停止（ボタンとSpaceキー）、再生中のBPM・拍子変更、途中参加、切断時の停止、RTT/offset/jitter表示、発声補正を確認します。曲タブでは、セクションの編集・並べ替え、再読み込み後の復元、曲の追加と切り替え、短い曲の再生（ホストと参加者のセクション・小節の行、強調されるカード、終了時の自動停止）、曲の途中参加を確認します。ブラウザの画面状態やモックでは、実際のスピーカー間の音響同期や振動モーターの動作は検証できません。これらは対応端末で確認します。

### R01後も残る既知の課題

- R02: BPM・拍子変更は共通の切り替え拍で適用するようになり、端末間で変更後の位相はずれなくなりました。残る制約として、0.4秒の余裕を超えて変更が届いた端末では、予約済みの古い設定のクリックが鳴ってから新しい拍の並びに合流します（予約済みの音源を取り消さないR03aと同じ理由です）。
- R03a: Stopは周期タイマー・拍履歴・振動を解除しますが、Web Audioへ予約した未発音の音源は取り消しません。
- R03b: ホストのAudioContext有効化待ちの間にStopした場合、古いStartが待機完了後に再生を開始し得ます。

これらは挙動保持の共通化と分けて修正します。通信・時計同期・サーバーのテストは今回の対象外です。

## 5. Future Considerations / Roadmap

- WebRTC接続状態やDataChannel状態の診断表示を増やす。
- 部屋の永続化やホスト再接続が必要な場合は、Durable Object storageの利用を検討する。
- スケジューラの回帰テストに加えて、時計同期ロジックやメッセージ処理の単体テストを追加する。

## 6. Project Identification

Project Name: P2P同期メトロノーム

Runtime: Bun scripts, Vite frontend, Cloudflare Workers server

Primary Language: TypeScript

Date of Last Update: 2026-10-29

## 7. Glossary / Acronyms

BPM: 1分あたりの拍数です。

WebRTC: ブラウザ間でP2P通信を行うための技術です。このシステムでは音声ではなくDataChannelだけを使います。

DataChannel: WebRTC上で任意のデータを送受信するチャンネルです。`control` と `sync` の2種類があります。

RTT: Round Trip Timeの略で、参加者からホストへpingを送り、pongが戻るまでの往復時間です。

offset: 参加者が推定した「ホスト時刻 - 参加者時刻」です。ホスト時刻をローカル時刻へ変換するために使います。

jitter: offsetサンプルの揺れ幅です。同期が安定したかどうかの判定に使います。

state_snapshot: 新しく参加したクライアントへ、現在の再生状態、BPM、拍子、開始時刻を伝える制御メッセージです。
