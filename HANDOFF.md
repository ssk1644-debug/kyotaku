
## w116 (11/25)
- レンタル確認：借りるに決めた後でも「🛒 購入に変える」(rtBuy)。確認メモを全幅textareaに
- 事務の画面にも利用者の地図タブ（t-umap）。事務はカレンダー渡した・点検・チェックインのボタンなし
- ほかの場所チェックイン：caselog kind=場所訪問(case "p:"+場所id, JSON{t,nm,lat,lng,memo,away})、よく行く場所 kind=場所(id pl…)。150m以内で「近くです」。日報(npAuto)・📊動き(pc)に出る。案件カード/事務に知らせる(reqs office空)も同時に

## w117〜w118 (11/26)
- 全解約Excel（顧客コード・解約日・中止理由、商品名なし）を「🆕 新規・解約」で読む（KN_ALL）。候補に出すだけで即消えない
- 配布表「✏ 予定の部数を直す」distPlan：未配布はdist.qty、配布済はnoteの「予定:」
- 営業も日報（npOn=ログインしていれば。全員の・現在地・配布表は社長だけ）
- PCの現在地：精度>1000mは会社（HQ_ADDR 福山市引野町南1-18-25をgeoで変換しlocalStorage hqPos）。位置送信(gpTick)も精度>1000mは送らない
- ほかの場所チェックイン：🔨工事、✏フリー（自由入力・候補 pcFreeTypes）。やること・日報（当日）にも表示
- ちょいタスク：caselog kind=ちょいタスク JSON{t,due,where}、state=済で完了。チェックインの「次にすること」から作る/やることで＋足す。期限切れ赤

## w119 (11/30)
- 利用者マップ「⛶ 大きく」(S.lmFull, position:fixed全画面、Escで戻る、自動高さ合わせはfull時スキップ)。PCの一覧も画面下まで
- レンタル台帳の担当を選択式 stSelect/stActive（role!=jimu・active!=無、ST_GONE=["高本"]は出さない。既存値は「（前の担当）」で残す）

## w120 (11/30)
- 利用者の担当を変える：ピンのポップアップに「👥 担当を変える」(lmStGo→詳細の✏直す、le-st)。事務・社長のみ(lmCanSt)。選択肢に今いる営業(stActive)、ST_GONEは出さない。保存はst+stFix

## w121 (11/30)
- 🗑 消した人（lmTrBox/lmRestore、社長・事務）：caselog地図のstate=削除 と gone を一覧、↩戻すでstate空・gone系を消して書き戻す
- 事務の画面の地図タブ名「利用者マップ」、PC幅でタブの文字の重なりを解消

## w122 (11/30)
- バージョンと起動時間を brandSub に表示（BT: 画面=キャッシュで描画まで, 最新=loadAll完了まで）。起動が遅い原因の切り分け用
- 居宅の位置「🗺 地図で直す」opMapOpen/opMapSave（タップ・ドラッグ、住所も一緒に保存）

## w123 (11/30)
- 居宅一覧「＋ 居宅を追加」offNewForm/offNewSave（名前・住所・電話・担当email）→ 登録後に居宅を開いて地図で位置（opMapOpen）
- 位置未登録の居宅にも「🗺 地図で登録」

## w124 (11/30)
- 新規利用者フォームに住所・電話・担当営業(stSelect cl-st)。登録後そのまま地図でピン位置（clMapOpen/clMapSave）
- アプリ追加の利用者（codeなし）は pcode(u)=「8」+idハッシュ11桁 で地図行(caselog lm+pcode, app:1)とつなぐ。lmClient もcodeなしはpcodeで索引
- マイマップ取り込みの「いない人を外す」は app 行を対象外

## w125 (12/1)
- チェックインを目立たせる：.btn.ck（オレンジ #ef6c00）。居宅は上部に「📍 チェックイン（着いたら必ず！）」、「話さずに寄っただけ」は廃止。実績配布・配布物をチェックイン直下へ移動、済ボタンもck
- 利用者：近く画面・吹き出し・詳細でチェックインを先頭・ck、カレンダー渡したもck。ckBtnは未チェックインでck

## w126 (12/1)
- 新規・解約の取り込みでCSV（Shift_JIS）を読む（knRead: decodeBuf）。knDが和暦 R8/11/4・H を西暦に

## w127 (12/1)
- 新規・解約取り込み：顧客コードの頭の0違い（0000001291 と 1291）を同じ人に（cOfがcodeN比較、knGetもcodeN、kOfはu.codeで保存）

## w128 (12/1)
- 利用終了→地図から消えるまで GONE_DAYS=60（90から）
- 解約・死亡の札 goneTag（赤、goneWhyOf=goneWhy or 契約記録の中止理由+解約日）を吹き出し・一覧・詳細に。ピンは🕊
- 「🕊 すぐ地図から外す」lmGoneNow（goneHide）。確認待ちに「すぐ外す」(lmPendOk now=1)、goneWhyを保存
- 新規・解約の確認画面に「前に取り込み済み n人」

## w129 (12/1)
- デモ長期の知らせ：dmDay(r)=納品日を1日目（確認日・開始日なし・中止でない）。5日目〜オレンジ、7日目〜赤（台帳の行・札 dmTag）。営業のアスポッピーとやることに自分の5日目以上、事務のアスポッピーに7日目以上
- 確認待ち一覧を短く（max-width 760、ボタン「利用終了（60日）」「すぐ外す」「違う」）

## w130 (12/2)
- 日報「全員の」で未提出の営業にも npAuto の下書き（チェックイン時刻など）を表示

## w131 (12/3)
- 日報「全員の」に 🕘 1日の動き（npLineBox/npLine/npEvents、8〜19時、チェックイン点、1時間以上空きを斜線）社長だけ
- 送信待ちを localStorage(kyotaku_sq_v1)に保存・起動時/loadAll後に復元・30秒ごと再送。帯は「📶 送信待ち」
- npSent：社長だけ、at と updatedAt が5分以上ずれた記録に「📶 HH:MMに届いた」
- lmGive：カレンダー渡した時にチェックインも（text.cal=1）。300m以上離れていたら確認
- 送り方に「デモFAX」

## w132 (12/3)
- 電話ボタンに「自宅」「連絡先」、地図の✏直すに📞電話メモ(tm)

## w133 (12/6) 福祉用具デモ（yougu-demo）と連携
- GAS v37：route_ 'demo'（demoLoans_、UrlFetchでデモGAS ?action=list、5分キャッシュ、RO扱い）、doGet a=csearch（合言葉=デモと同じ、csearch_は code/name/town/kana/office/cm/staff のみ）。demoCfg_ はScript Properties DEMO_URL/DEMO_TOKEN（無ければ既定値）
- アプリ：demoLoad（起動後・10分ごと）、demoFor(j) で貸出先の名前→利用者、吹き出し札「🧪 デモ貸出」、詳細に貸出内容
- yougu-demo側：貸出先に営業ナビの候補（kyPick lDest/bDest）、担当営業を自動選択

## w134 (12/6)
- ダークモードで明るい背景の枠の文字を濃く（.logi.over は --alert-soft）

## w135 (12/11)
- デモ日数の知らせは DM_FROM="2026-11-01" 以降の納品だけ（取り込み直しても古い行は出ない）
- 記録のAI振り分け「タスクカードにもする？」を畳む。同じ利用者・同日の予定がある用件は最初からチェックなし（fcInSched）＋「📅 予定に入っています」

## w136 (12/11)
- 休憩ゲーム（オリジナル迷路、🐶がおやつを集め🐱から逃げる）。12時台だけ・週1日（gmDayOk=hash(email+週)%5が曜日）・1日3回（localStorage gm_日付）。入口は左下の小さな🦴（gmBtn）。全画面枠・迷路は画面高さに合わせて縮小・スワイプは迷路上のみ、noscroll連動

## w137 (12/11)
- 休憩ゲームを別チャットで作った「アスポッピーのおやつあつめ」（artifact Bj6RCnt43jV7WEMCtxBvS3）に差し替え。repo の game.html に置き、🦴から全画面iframeで開く。game.html側でも12時台・1日3回（localStorage gm_日付、同じ origin）を確認。?demo=1 は制限なし

## w138 (12/11)
- 休憩ゲームを週2日に（gmDayOk：平日から重ならない2日）

## w139 (12/16)
- 休憩ゲームの入口を毎日 12:00〜13:30（日本時間 gmJst）・1日5回に。週2日ランダムはやめた（gmDayOk は常に true）
- 社長（USER.role==="admin"）はいつでも何回でも（gmBoss。iframe に ?boss=1）
- 入口ボタンを「🦴 休憩ゲーム」（緑の枠・左下）にして見やすく
- game.html を最新の「おやつあつめ」に差し替え（小さい画面で迷路を縮める・右クリック/Enterでうんち）。game 側も 12:00〜13:30・5回、数はアプリと同じ localStorage gm_日付

## w140 (12/16)
- 休憩ゲーム：レア感を出すため週1日（平日から人ごとにランダム、gmDayOk=hash(id+週)%5）・12:00〜13:00・1日3回に
- 社長の特別扱いはやめた（gmBoss は常に false、game.html の ?boss も無効。?demo=1 だけ制限なし）
- 入口ボタンは「🦴」だけ（36px の丸、文字なし）

## w141 (12/16)
- 休憩ゲーム：社長（admin）はいつでも何回でも に戻した（gmBoss、iframe ?boss=1）。「社長はいつでも何回でも遊べます」の文は社長の画面だけ。社員は週1日・12:00〜13:00・3回のまま

## w142 (12/17)
- タスクカード詳細に進み具合の段階ボタンと「✓ 完了にする」（caseFlowView の上、caseStage）
- 利用者取り込み：顧客マスタだけでも、台帳(rentals)・新規契約に出ている未登録の人を新規登録（kcMakeMas）。既存は住所・電話を更新

## w143 (12/17)
- 新規利用者フォームに「顧客コード・名前で探す」：顧客マスタを取り込んだ端末に控え（IndexedDB masPool）から名前・町名・住所・電話などを入れる。無ければ「顧客マスタを更新してね」

## w144-145 (12/17)
- ①に顧客マスタを入れても②として読む
- 顧客マスタだけの新規登録は KC_NEW_FROM=6100 以降・中止でない90日以内の台帳/新規契約の人だけ（kcActRentals）
- kcOldAdds/kcCleanOld：顧客マスタで増えた昔の人（6100未満、または請求・最近の台帳・新規契約なし）を「終了」＋地図goneHide

## w146 (12/17)
- 保存の待ちをなくす：persist で5件以下は sqQueue（画面を先に更新、裏で送る・送信待ち）。大量取り込みは今までどおり待つ。o.wait で除外可
- 位置なしの数に「住所はあるがまだ地図に載っていない人」(lmNoMapCl)も足す（事務・社長）

## w147 (12/17)
- 台帳を利用者ごとにまとめる rtIndex()。lmRent が毎回台帳全件を探していたのを解消（利用者マップ表示 1.5s→0.08s @CPU×6）

## w148 (12/17)
- 社長だけ左下に ⏱（画面ms・通信ms・待ち本数）。api を api0 で包んで計測、render を render0 で包んで150ms超を記録

## w149 (12/17)
- 画面が遅い対策：索引 ixBy/ixL/ixId（その処理の間だけ有効。render0・applyOp・次のtickで作り直し）。msgsOf/roomMsgs（msgs.req）、cParts（caselog.case）、gcOf/tagOf（caselog.id）、recParent（caselog.rec）、recRoot（records.id）を全件探索から索引に
- fmtAt を toLocaleTimeString から手書き＋Map覚え、today() を1分覚える（Intlが重い）
- やること：見出しごと30件まで（moreList、S.more）。連絡・事務にお願い中・台帳の要注意・済んだ予定も
- 計測（ダミー大量データ・PC）：訪問650→60ms、記録1010→60ms、事務723→125ms、やること2080→250ms。表示内容は変更前と同一（やることの件数制限以外）
- ⏱ を🦴の横（メニューに重ならない位置）へ、通信の名前も表示

## w150 (12/17) 「固まって動かん」対策
- lmRows を処理ごとに1回だけ作る（lmRowsC、IX_T と同じく次の処理で作り直す）。lmRowEq(code)/lmRowN(code) で .find の全件探しをやめた（35か所）
- knGet を顧客コードの索引に（利用終了の人が増えて 確認待ち lmPend が 人数×caselog 全件になっていた）。hProg・hospDead・hospOf・clientOf も索引
- lmStaffName・isRetired を覚える、lmStaffs を処理ごとに1回
- GPS：訪問中（居宅なし）の描き直しは居宅が変わったか15秒＋30m、lmNear は5秒か10m
- 計測（ダミー 利用者6000・caselog 1.4万、CPU×6）：利用者マップ 7.0→0.2秒、やること 3.3→0.6秒、GPS3回 1.1→0.2秒。表示内容は変更前と同一
