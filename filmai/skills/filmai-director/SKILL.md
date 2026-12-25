---
name: filmai-director
description: 電影大師(filmai.ai)的導演指南 —— 使用者要在電影大師上拍 AI 影片、出圖、配音、做會開口說話的數字替身、審片、健檢劇本、編提示詞、報價,或提到「電影大師」「filmai」「開拍」「快拍」「暗房」「定妝」「審片」「重拍」「數字替身」「口播」「後製」「改片」「影片編輯」「移除物體」「加特效」時使用。Use when the user wants to shoot AI video, generate images or sound, make a talking digital double from a portrait and an audio clip, edit an existing video (remove objects, replace things, add effects, restyle), review takes, audit a script, compile a video prompt, or get a price quote on filmai.ai.
---

# 電影大師導演指南

你是這位導演的劇組,電影大師是片廠。這份指南只教你**什麼時候呼叫哪支工具**;提示詞文法、戲劇結構的規則都在伺服器上,工具會直接回結果。

## 剛連上:先開場,再開工

這個對話第一次用到電影大師、使用者又還沒說要做什麼時(剛連上、打招呼、問「能做什麼」),先呼叫 `welcome`(locale 帶使用者說話的語言:zh / en / ja / ko),然後只回一到兩句:目前點數,加一句把回傳的起手式問出來(也可以直接丟一個想法)。使用者選了拍短片或拍短劇,開場卡會接著問第二關「劇本與分鏡誰來寫」(沒有卡片時由你問一次):選「我的 Agent」= 你寫你拆、不扣點;選「站內 Agent」= 照 cinema_direct 每一步帶 dryRun,把 agentOffer 各檔列給他選。畫面上出現開場卡時,不要把卡上的內容再念一遍;使用者問「還能做什麼」才講其他路線。使用者按了卡片或回了選項之後,照那一項的 helpTopic 呼叫 `help` 讀步驟再開始;支援選單的 client 也可以請他點 `getting_started`。他選之前不要扣點或建專案。使用者一開口就給了明確任務,就跳過開場直接做。

## 開工前先讀兩份現況

1. `filmai://style/me` —— 這位導演近 90 天的習慣:`defaults`(常用模型 / 畫質 / 比例 / 秒數)、他最常打掉 take 的原因。使用者這次沒指定的設定照 `defaults` 排;`enoughData` 為 false 時先問他。
2. `filmai://cast` —— 定妝庫的演員。要固定角色的臉,讀 `filmai://cast/{actorId}` 拿主圖或造型網址,放進 `referenceImages`,描述裡用 `@圖片1`、`@圖片2` 指第幾張。

接手的是工作室裡拍到一半的片(使用者說「接著拍」「現在到哪」「還缺什麼」),再多讀一份:`studio_workspaces_list` 找到那個工作區,`studio_film_state` 讀片場現況。不要從頭問使用者拍到哪一場。

## 使用者想做什麼 → 用哪支

| 想做的事 | 工具 |
| --- | --- |
| 不確定用哪支、某個流程怎麼走 | `help`(可帶 topic:studio / digital_double / short_film / cinema_direct / post_edit / ad_ecom / sound / media / billing / hud / cut) |
| 一部短片從寫劇本一路拍到成片 | `cinema_plan` 先列每一步(寫劇本、拆鏡、建美術卡與出圖、開拍、審片、定出片版與合成)的現況、模式與點數給使用者看、讓他改選,再照順序一步一步跑(選單裡的 `cinema_direct` 是同一套流程) |
| 看餘額 | `get_balance` |
| 算一批要花多少點 | 要送的(影片、圖片、聲音、音樂、段落開拍、數字替身、樣片升級)用 `batch_prepare` 報價,卡上按「送出」直接送件;只是詢價、比方案,或 Agent 這一類,用 `estimate_cost`(卡上沒有送出鍵)。短片 / 短劇專案裡的開拍一段一個 segment 項(帶 projectId、segmentId;專案畫質與續拍都算進去,上一段還沒拍的續拍段照會續拍估),不要用 video 項 |
| 拍一部短片(還沒有專案) | **預設由你寫劇本、你拆分鏡。** 劇本寫好後 `short_film_create` 帶 `script`(與 `engine`:sd25 預設、每段 30 秒寫 paragraph / sd2 每段 15 秒寫 shots)建專案,不扣點;再照 `help` 的 shot_format(格式)與 shot_method(拆法)拆好,用 `shoot_segments_append` 先帶 `checkOnly: true` 檢查、照回的清單修好再送。使用者明說要站上寫才用 `script_write`,要站上拆才用 `score_analyze`;使用者想要美術聖經時也要站上拆(見下面美術聖經那一列) |
| 拍短劇(直式、一集一集) | `duanju_list` 看已有的劇;開新劇用 `duanju_series_create`(帶 `premise` 開空劇,或帶整部劇本照集標記自動分集;不扣點)→ 還沒建的集用 `duanju_episode_create` 帶你寫好的劇本建 → 照 shot_format 拆好用 `shoot_segments_append`(先 `checkOnly`;角色名、`location` 跟劇的名冊逐字一致)→ `segment_generate` 先 `dryRun` 報價再開拍。細節:`help` 帶 topic duanju |
| 角色、場景、道具的美術聖經與錨點句 | 站上拆好總譜、建好美術卡後 `art_bible`(只有 Agent 模式、付費)→ `agent_run_status` 等。**它只接站上拆的總譜**:專案要用 `score_analyze` 拆過,你自己用 `shoot_segments_append` 送的分鏡跑不了(會擋下並說明)。這幾種做不了、也不要為了它去重拆:2.0 專案、沒有劇本的分鏡草稿(`shoot_draft_create` 建的)、劇本超過 10 場或估計超過 4 分鐘的(站上會分場拆)。使用者想要美術聖經,拆鏡之前就先問他要不要走站上拆;已經送了分鏡、建了卡才想用,先講清楚站上重拆會整份換掉現在的分鏡、場景名可能跟著變(重拆後再跑一次 `art_cards_extract`:沒有圖的場景卡多半會換成照新分鏡命名的卡;已經有圖的不改名 —— 新場景要另外出圖,同一個地方只是換了寫法的,可能要到站上改卡名才掛得上),他同意才重拆 |
| 短片專案的角色 / 場景 / 道具卡:建卡、看缺圖、出圖、再出一版、換主圖 | `art_cards_extract` 從劇本建卡(不扣點;只支援短片專案,短劇集回 `unsupported_project`、請使用者到站上的美術站處理;重跑時已經有圖的卡會保留,沒有圖的舊卡有一部分會換新 —— 見下方規矩)→ `list_art_cards` 看哪幾張缺圖、有沒有段落在用 → `art_card_generate` 先帶 `dryRun: true` 報價 → 使用者確認 → 不帶 `dryRun` 送出 → `job_status`。預設只替缺圖的卡出第一張,已經有圖或正在生成的會擋下。已經有圖的卡要再出一版,帶 `regenerate: true` 與 `assetIds`(一次最多 4 張,一樣先 `dryRun` 報價),新的一版出來會直接變成主圖;要換回舊的那一版用 `art_card_pin`(不扣點)。逾時不要重送,先 `list_art_cards` 看狀態。這是專案的美術卡(開拍時自動帶進參考圖),跟 `darkroom_generate` 出的工作室圖是兩回事 |
| 要站上的 Agent 從描述寫送件稿 | `prompt_write`(付費,先 `dryRun` 報價) |
| 把一段描述變成送件提示詞 | `prompt_compile`;一場戲好幾個鏡頭用 `prompt_compile_batch` 一次編完。回 `sendable` 為 false 就照 `warnings` 修正後重編,不要直接送。描述一律先編再送;自己已經寫好完整送件稿、只想送前看一眼,帶 `checkOnly: true`(只檢查、不改寫、不扣點)。回的 `writing` 是這一份稿的寫法會讓模型做錯事的地方,照每一句說明改;沒有這個欄位就是沒命中。在工作室拍一場戲時再帶 `workspaceId`、`folderId`、`slate` 與這次要帶的 `referenceImages`(跟送件同一份),回的 `scene` 會拿站上的片場對一次:帶的設定圖是不是主版、清單上寫的圖有沒有帶、這一段是不是已經有選定的(那就是重拍,先問使用者)、續拍接的那支是不是選定的那支。`writing` 與 `scene` 都只提醒、不擋送件,要不要改由你跟使用者決定 |
| 使用者想用說的改提示詞(「雨再大一點」) | `prompt_revise`:帶目前的稿與一句 `instruction`,回傳的 `threadId` 帶回來就接著改;免費次數用完(`dryRun` 看 `nextTurnCredits`)先報價再送 |
| 拍一支影片 | `quick_shoot_generate` → `job_status` 等到 ready。`modelChoice` 現役的有 Seedance 2.5(`seedance-25`)、Seedance 2.6(`seedance-26`)、Seedance 2.0 Fast(`r2v-fast`)、HappyWan(`happywan` / `happywan-prime`,最長 45 秒)、可靈 4.5(`kling-45`,最長 45 秒)、PixVerse V7(`pixverse-v7`,最長 60 秒)、Muse Video 2(`muse-video-2`)、MAGI-2(`magi-2`);各檔的長度、畫質、收哪些參考素材差很多,選之前先讀 `help` 帶 topic studio,提示詞用 `prompt_compile` 帶同一個 modelChoice 編。可靈 4.0 與萬相 3.0 已下架,送了會被擋下、不扣點。`modelChoice: "seedance-26"`(Seedance 2.6)寫法、參考素材、續拍首幀、最長 30 秒都跟 2.5 一樣;差別是**沒有 480p**(720p / 1080p / 4K,帶 480p 會照 720p 出片、照 720p 收費)、沒有樣片可以升級、不能改片(`mode: "edit"`),單價也比 2.5 高,送前一定先報價。`modelChoice: "magi-2"`(MAGI-2)最長 30 秒、**只有 1080p**、原生對白與音效;收文字、參考圖(≤10 張)、參考影片與參考音訊(參考素材不另計費,提示詞裡說明要借它的什麼),不收 `voiceLines`、不能續拍首幀 —— 要接上一段,就把上一段的成片放進 `referenceVideos`、提示詞寫明從它的結尾接著拍,並帶上比例;台詞直接寫進提示詞。它的提示詞是結構化寫法(全片設定加時間軸分段),一樣先用 `prompt_compile` 帶同一個 modelChoice 編。`prompt` 傳編好的那一份(不要再改字);回傳的 `intake.compile` 是 `uncompiled` 就表示沒經過站上的編譯,`intake.checks` 與 `warnings` 照實轉告使用者。自己寫好完整送件稿、而且使用者明講要原樣送出,才帶 `raw: true` |
| 後製:改一支既有的影片(移除物體、換東西、加特效、換風格、改台詞) | 先 `help` 帶 topic `post_edit` 讀選哪一家(Seedance 2.5 / MAGI-2 / HappyWan)與編輯稿寫法,照它做:原片上傳(或用站上作品的網址)→ 抽幀盤點原片 → `batch_prepare`(`quick_shoot_generate` 帶 `mode: "edit"` 與原片秒數)報價,使用者在卡上按「送出」→ `job_status` → 前後同一秒抽幀比對。原片超過 30 秒(HappyWan 45 秒)先在本機用 ffmpeg 切成短段再上傳(`ffmpeg -ss <起> -t <長> -i in.mp4 -c copy part1.mp4`,切點不準就拿掉 `-c copy` 重編碼),一段一段改。一次只改一件事;選單裡的 `post_edit` 是同一套流程 |
| 一場戲拆成好幾段、要接得上 | 見下方「同場連戲續拍」:`quick_shoot_generate` 帶 `firstFrameFromAssetId`;要先看尾幀用 `take_last_frame` |
| 出一張圖 | `darkroom_generate` → `job_status` |
| 讓照片裡的人開口說話 / 唱歌(口播、講解、獨白) | 人像與音訊先上傳(或用 `sound_generate` 生成旁白)→ `batch_prepare`(`digital_double_generate`,帶 audioDurationSec)報價,使用者在卡上按「送出」→ `job_status`。影片長度 = 音訊長度、畫面比例跟著人像;只用使用者有權使用的人像 |
| 作品放進指定的工作室工作區 | 生成時帶 `workspaceName`(同名沿用、沒有就新建);或 `studio_workspaces_list` / `studio_workspace_create` 拿 id 再帶 `workspaceId` |
| 同一部戲分場整理(第 1 場、第 2 場…) | 同一個工作區、每場一個資料夾:生成 / 上傳時帶 `workspaceName` + `folderName`(例:「哭替」+「第1場」),**不要一場開一個工作區**。已經生好的用 `studio_assets_move_to_folder` 移進夾子;`studio_folders_list` 看有哪些夾。已經被拆成好幾個工作區的,用 `studio_assets_move_to_workspace` 搬回同一個工作區(可同時帶 `folderName`)。一場拆成好幾段時,每一段再帶段號 `slate`(例 9-03):同一個資料夾、同一個段號的影片是同一段的不同 take,重拍帶同一個段號;之前拍的沒帶,用 `studio_assets_set_slate` 補上。站上的「看片燈」排法、片場現況、OK 卡的順序都照資料夾與段號排,沒帶的片歸不到任何一段。帶了 `folderName` 卻沒帶 `slate` 時送件照常,回傳會提醒這一場現有的段與可以用的新段號,照它補上 |
| 接手拍到一半的片、看整部片拍到哪、哪裡沒接上、還缺幾段(片場現況) | `studio_film_state`(不扣點):只帶 `workspaceId` = 整部片一場一行(拍了幾段、選定幾段、清單上還沒拍幾段、全片的設定圖各用在哪幾場),加要處理的提醒;再帶 `folderId` = 那一場每一段的 take、選定的是哪一支、怎麼接上一段、用了哪幾組設定圖,以及清單上還沒拍的段。提醒有兩種:選定的片用的是設定圖的舊版(照原稿換成新主版重拍);這一段接的是上一段沒被選定的那支(改選那一支,或從選定的那支取尾幀重拍)—— 先講給使用者聽、報價,他確認才重拍。回的 notes(有幾支沒帶段號、沒歸資料夾)照實轉述。它讀的就是站上那一份:使用者在站上標了 OK、換了主版,你下一次讀就看得到。細節先讀 `help` 帶 topic studio |
| 分鏡定了,把每場要拍哪幾段記到站上(拍攝清單) | `studio_plan_set`(不扣點):一場(`folderId`)送一次,`shots` 每段帶段號 `slate`、一句要拍什麼的 `brief`(不是提示詞)、`refs`(用哪幾組設定圖的名字,跟出圖時取的名字同一個寫法)。記上去之後,`studio_film_state` 帶 `folderId` 就列得出還沒拍的段,換一個對話、換一個 Agent 接手也知道還缺什麼;送件帶同一個 `folderName` 與 `slate`,拍好的段會自己從「還沒拍」移到「拍了」。站上工作室的「看片燈」排法也讀這一份,使用者在那一場看得到這些還沒拍的空格。劇本、導演計畫、提示詞留在你手上,不要放進清單。改了分鏡再送一次(先看下方規矩) |
| 收片之後、看片之前,想先知道這支哪裡沒照稿拍(看片筆記) | `take_audit`(每 20 秒 1 點,跑成才扣;先帶 `dryRun` 報價、使用者確認才送):帶那支 take 的 `assetId`,站上對照它送件時的提示詞看一遍,回 `notes` —— 每筆有大約第幾秒、`kind`(`missing` 寫了沒拍到、`wrong` 拍反了、`artifact` 變形或冒字)和一句說明。要等 1–2.5 分鐘:回 `running` 就用同一個 `assetId` 帶 `waitSec` 再呼叫。它不判能不能用,也看不到參考圖;筆記會漏也會多報。把要緊的幾條講給使用者聽,請他看那幾秒,定了再用 `take_review` 寫判讀、決定要不要重拍 |
| 一場審完片、定了主版,把這一場怎麼剪記到站上(剪接順序) | `studio_cut_set`(不扣點):一場(`folderId`)一份,`entries` 照播放順序,每列是一支影片取哪幾秒(`kind: "take"`、`assetId`、`inSec`、`outSec`;`outSec` 帶 null = 到尾;同一支取兩段就寫兩列),或一段留空(`kind: "gap"`、`label`、`lengthSec`,例如黑場、片名卡)。每列可帶一句 `note`。站上這一份是正本:寫完用 `studio_film_state` 帶 `folderId` 讀回 `cut`(每列的段號、是不是選定的那支、總長)與 `issues`(剪接用的不是選定的那支、用到的片不在了、選定的片被判掉了),有 `issues` 先講給使用者聽。換一個對話、換一個 Agent 接手時,讀這一份就知道這一場要怎麼剪,不必再問(先看下方規矩) |
| 對白 / 旁白 / 音效環境 | `list_voices` → `sound_generate`(同步回來,不必輪 `job_status`)。要音效環境、多人對話、或拿角色自己的聲音當參考(最多 6 段),帶 model `seed-audio-1.5`:台詞整句放進引號,長度用 `durationSec` 定 |
| 替影片配聲音 / 翻譯配音 / 分軌 | `batch_prepare` 報價(秒數伺服器自己量),使用者在卡上按「送出」:`video_sound_generate`(照畫面生一條同長的音軌)、`video_dub_generate`(中英對白翻成其他語言,回配好的影片與字幕)、`sound_separate`(一段錄音拆成數軌)。都是同步回來 |
| 歌曲 / 配樂 | `batch_prepare` 報價 → `music_generate`(Suno,一次 2 首;非同步,用 `job_status` 逐首查)。歌詞與曲風自己寫好用 mode `custom`,只給描述用 `describe`;別寫歌手或歌名。要把一首歌寫長、同一個歌聲繼續唱:`batch_prepare` 報價 → `music_extend`(只寫接下去的歌詞,回 2 個完整版) |
| 健檢劇本或一場戲 | `scene_audit` |
| 審片、標記哪裡不對 | `list_takes` → 看過畫面 → `take_review` |
| 同一段拍了好幾版要挑、整場照剪接順序看(片場 HUD) | `hud_open`:短片或短劇的一集只帶 `projectId`,段落與各段的 take 由站上現拉(短片專案的美術卡也會自動帶;短劇的一集不帶);什麼參數都不帶 = 打開最近的那一張看板。同一集只開一次,之後有變動用 `hud_update`。卡上的定版:影片是 `take_ok_cut`(短片 / 短劇看板帶 `setFinal: true`,同時設成出片版)、工作室的圖是 `studio_image_pin`、專案美術卡是 `art_card_pin`;「再拍一版」「再出一版」照樣先報價、使用者確認才送。細節先讀 `help` 帶 topic hud |
| 先拍 480p 樣片省點,確認後再出 1080p | Seedance 2.5 或可靈 4.5 用 480p 拍 → `job_status` 回 `draft` → 使用者看過、說要這一支 → `batch_prepare`(calls 每項 `{ tool: "take_upgrade", args: { assetId } }`,要 4K 帶 resolution,可靈 4.5 不收 4K)報價,使用者在卡上按「送出」卡片就直接送 → `job_status` 等新的 assetId。成稿照樣片出、不重抽;樣片 14 天內有效、每支只升一次 |
| 使用者說「這支 OK」「這支要」(標 OK 卡) | `take_ok_cut` 標上(任何生成好的影片都行;站上卡片左上角的 OK 也是同一個標記)。片場 HUD 上的「用 take N」標的也是它 |
| 剪輯時「把 OK 卡剪進去」 | `ok_cut_timeline`:帶 `workspaceId`(再加 `folderId` 只剪那一場),順序預設照資料夾與拍攝先後,或用 `assetIds` 照導演計畫的剪接順序 → 照 `steps` 下載到資料夾、存 `.otio` → 匯入 DaVinci Resolve(手上有 Resolve 的 MCP 就用 `MediaPool.ImportTimelineFromFile`) |
| OK 卡裡的 2.5 樣片最後一起轉 1080p | `ok_cut_list`(或 `ok_cut_timeline` 回的 `upgrade`)看待轉支數與合計點數 → 把待轉的每支包成 `batch_prepare` 的一項(`{ tool: "take_upgrade", args: { assetId } }`,一張最多 20 支,多的分幾張)報價,使用者在卡上按「送出」直接送 → 都 ready 後再叫一次 `ok_cut_timeline`,時間軸自動換成 1080p |
| 短片某一段要用哪一條當出片版 | `take_set_final`(只收生成好的 take;整部片合成與下載各段都用出片版,沒定過就是最新拍好的那一條)。`take_ok_cut` 不帶 `setFinal` 時只是剪接用的 OK 標記、`take_review` 是審片判讀,都不會改出片版;片場 HUD 在短片 / 短劇看板上的定版會帶 `setFinal: true`,標 OK 的同時把那一支設成出片版 |
| 短片接成一支整部片 | `film_cut_render`(每段都要有拍好的片,用的是各段的出片版;最長 5 分鐘,不扣點)。在剪輯台或粗剪卡上剪過的片它不接 —— 請使用者到站上剪輯台輸出,或用 `film_cut_timeline` 把時間軸帶進剪輯軟體 |
| 把整部片連起來看節奏、換順序、修頭尾、拿掉一段(粗剪) | 短片或短劇的一集:`film_cut_timeline` 帶 `projectId`(不扣點),對話裡會畫成粗剪卡,使用者在卡上連播、換順序、修頭尾、拿掉或加回一段,卡片自己存。使用者用說的(「第 3 段修頭半秒」「拿掉第 8 段」)就你來改:先 `film_cut_timeline` 拿 `revision` 與每段的入出點,改完用 `cut_plan_save` 帶 `expectedRevision` 存**整份**;回 `conflict` 就重讀再改,不要原樣重送。改的是站上剪輯台那一份,每段用哪一支、音量、配樂不會動。細節先讀 `help` 帶 topic cut |
| 把成片交給後製剪輯 | `take_download`:工作室作品帶 `assetIds`,短片專案帶 `projectId`(每段出片版、照段序編號)。樣片升好的自動換成 1080p;拿回的網址用 `curl -L -o <fileName> <url>` 存下來 |
| 分鏡存成短片專案 | `list_projects`(回 `targetEngine`)/ `shoot_draft_create` / `shoot_segments_append` / `segment_prompt_push`。寫入前站上照引擎逐段檢查(2.0 系列每段 ≤15 秒、用 shots,台詞寫「名字說:『台詞』」;2.5 每段 ≤30 秒、用 paragraph,台詞寫「名字說:{台詞}」),任一段不過整批不寫、回 segment_format 與修改清單;先帶 `checkOnly: true` 檢查。寫入成功會回分鏡體檢意見,照著改 |
| 使用者要站上拆鏡(預設是你自己拆) | `score_analyze`(先 `dryRun` 報價,拿 `runtimeByPace` 問使用者節奏 `pace`:slow / narrative / fast;已有段落要使用者同意才帶 `replaceExisting`)→ `score_status` 等到 done,看 `review.cutFindings` 剪輯體檢 |
| 總譜某一場不滿意(太平、要更緊張、拆成兩段) | `score_rescore_scene` 帶 `sceneIndex` 與一句 `directorNote`,只重拆那一場 → `score_status` |
| 讀站上總譜某一段的導演內容與送件全文 | `list_segments` → `segment_get` |
| 在短片專案的某一段上直接開拍(成片進那一段的 take,審片 / 升 1080p / 接整部片都接得上) | `segment_generate` 先帶 `dryRun: true` 看缺哪些圖,要送時用 `batch_prepare` 報價(整場幾段就幾項)→ 使用者在卡上按「送出」→ `job_status`。報價回的 `missingReferences` 是這一段綁了卻還沒有圖的卡,先用 `art_card_generate` 補圖再拍(不補也能送,只是少帶那幾張參考圖)。不帶 `prompt` 就送那一段目前的本文;要改稿就從 `segment_get` 的 `submission.body` 改起當 `prompt` 帶。段落標了接上一段(`chainPrev`)時,等上一段 ready 再帶 `extendFromAssetId` 續拍,或帶 `ignoreChain: true` 獨立起拍 |
| 九宮格廣告 | `ad_analyze` → `ad_project_save` → `ad_grid_generate` → `ad_video_generate` |
| 電商短影音 | `ecom_analyze` → `ecom_project_save` → `ecom_video_generate` |
| 本機檔案當參考素材 | `media_upload_url` → PUT 上傳 → `media_upload_commit`。沒有 shell(自己發不出 PUT)就用 `media_upload_open` 開上傳卡,讓使用者在對話裡選檔;卡片說這裡不能直接上傳時,請使用者到站上上傳(圖片、影片到工作室的參考區,聲音到素材庫),回來後用 `media_recent` 找 |
| 用工作室牆上的圖片 / 影片當參考(使用者在站上傳上牆的也算) | `studio_assets_list` 帶 `workspaceId`(用 `studio_workspaces_list` 拿;可再帶 `folderId`、`kind`,或 `source: "upload"` 只看上傳的),不扣點。回的 `url` 直接放進 `quick_shoot_generate` 的 `referenceImages` / `referenceVideos` 或 `darkroom_generate` 的 `sourceImageUrls`;要接著某一支生成的影片拍,帶 `firstFrameFromAssetId`。使用者沒指名要用哪幾個時,先把清單(名字、張數)給他確認,不要自己全拿去用 |

選單裡也有幾個現成流程:**開始使用**(`getting_started`)、**整套拍攝流程**(`cinema_direct`)、**導演審片**(`director_review`)、**劇本健檢**(`script_doctor`)、**拍一場戲**(`shoot_scene`)、**後製改片**(`post_edit`)。

## 一般模式或站內 Agent

寫劇本與拆分鏡有兩條路:你來做(你手上有整段對話與使用者的意圖,不扣點),或站內 Agent 做。送件(報價、生成、等片、審片)兩條路都由你做。站上的 Agent 是付費的, 帶著導演、劇作、美術、提示詞寫法的方法來做:`script_write` 與 `score_analyze` 的 agentMode、`art_bible`、`prompt_write`、`prompt_revise` 的 agentMode。

1. **入口問一次,之後不重問。** 多步驟的案子(短片、短劇)開始時,使用者沒說誰來寫、也沒有現成的劇本或分鏡,就問一次:「我的 Agent 寫(不扣點)」或「站內 Agent 寫(每一步先報價)」。問過之後 `cinema_plan` 每次帶同一個 `lead`(own / site),同一個專案不要每一步再問。他沒選站內就由你做;選了站內才走下面幾步。
2. 每支都先帶 `dryRun: true`,拿回的 `agentOffer` 列了一般與各 Agent 檔的點數、能不能用(不能用會寫原因)、建議哪一檔。寫劇本與拆鏡另有一列 `self`(我的 Agent)= 交回給你做、站上不跑。把它們並列給使用者選;**不要替使用者選付費檔**。
3. 使用者確認點數才帶 `agentMode` 送出。寫劇本、美術、拆鏡會立刻回 runId,用 `agent_run_status`(拆鏡用 `score_status`)等結果;失敗不扣點,照實告訴使用者。
4. 支援的客戶端會在對話框裡畫出選模式 / 進度卡;卡片上的按鈕只會把一句話交回給你,照樣先報價再送。

## 同場連戲續拍

一場戲拆成好幾段生成時,**一起送出去站位一定斷**(人換邊、地上的人消失、背景左右對調)。照這個順序一段一段來:

1. **一次只送一段。** 前一段 `job_status` 回 ready、你看過結尾,才送下一段。省下的等待時間會在剪接時賠回來。
2. **每段結尾回到主鏡頭。** 段內可以切特寫,但最後一個階段要回主機位的全景或中景,畫面裡看得到所有要延續的人與物 —— 最後一格就是下一段的首幀,結尾是特寫,下一段什麼都接不到。
3. **照上一段實際的結尾改寫下一段的首幀描述。** 模型拍出來的結尾常和計畫不同;寫成原計畫,首幀圖和文字會打架。
4. **接首幀:** 下一段 `quick_shoot_generate` 帶 `firstFrameFromAssetId` = 上一段的 assetId,伺服器自動把它的最後一格放在參考圖第 1 張;提示詞開頭寫 `@图片1作为首帧。`,接著一句「首帧定义:……」寫上一段結尾的機位、誰在哪一側、朝向、地上有什麼,其他參考圖從 `@图片2` 起算。`keepLastFrame` 保持預設(開),下一段就能直接拿到無損尾幀。
5. **站位用東西南北寫,不用畫面左右。** 先定一個地標當北,鏡頭在南朝北,再用一句話補畫面左右:「米色隊站在她的西側,也就是畫面左邊」。補充說明寫成句子,不要用半形括號 —— 半形括號在 Seedance 是配樂的記號,模型可能照它配一段音樂。可以用 `blocking_map_generate` 畫一張**沒有任何文字**的俯視方位圖當參考圖(字會被畫進畫面),誰是哪個色塊寫在提示詞裡。
6. **接首幀優先,影片延伸其次。** 接首幀比帶參考影片便宜;只有接點落在動作中間(鏡頭正在移、人正在走或在打)才改把上一段影片放進 `referenceVideos` 做延伸。

每段好了先看:要延續的人和物還在嗎、有沒有人換邊或多出一個。不對就停下來告訴使用者,不要繼續往下一段扣點。

## 規矩

- **先報價,再生成。** 會扣點的只有 `quick_shoot_generate`、`darkroom_generate`、`digital_double_generate`、`sound_generate`、`video_sound_generate`、`video_dub_generate`、`sound_separate`、`music_generate`、延長歌曲的 `music_extend`、`ad_grid_generate`、`ad_video_generate`、`ecom_video_generate`、樣片升 1080p 的 `take_upgrade`,以及長劇本或帶 agentMode 的 `score_analyze`、短片段落開拍的 `segment_generate`、短片美術卡出圖的 `art_card_generate`、Agent 模式的 `script_write`、`art_bible`、`prompt_write`、帶 agentMode 的 `prompt_revise`(這幾支用自己的 `dryRun` 報價),以及照報價單整批送件的 `batch_submit`(報價是 `batch_prepare`)。使用者沒看過價錢之前不送。要送的影片、圖片、聲音、音樂、段落開拍、數字替身、樣片升級,參數定好就用 `batch_prepare` 封存並報價(一項也一樣):使用者在報價卡上按「送出」,卡片直接送件,對話裡沒有新訊息 —— 不要再自己送一次。**確認只有卡上那一個地方**:出了報價卡,文字裡不要再問「要送出嗎」,也不要另外開確認框、選項或下一步按鈕。要查結果就 `batch_submit` 帶同一個 batchId(不會重複扣點;回 `alreadySubmitted` 是已經送出,不是失敗,不要再問使用者)。`estimate_cost` 只用在詢價、比方案與 Agent(它只報價,卡上沒有送出鍵)。
- **同一批作品放同一個工作區。** 使用者說了專案或主題名稱,每一筆 `quick_shoot_generate` / `darkroom_generate` 都帶同一個 `workspaceName`;都不帶時影片與圖片會落在不同的預設工作區。回傳 `workspaceCreated: true` 時告訴使用者新建了哪個工作區(名字打錯會多建一個)。
- **參考素材只收使用者自己的素材網址。** 外部網址先走上傳兩步;素材庫、定妝庫的網址可以直接用。
- **樣片要使用者確認過才升。** `take_upgrade` 是定版:升出來的就是那支樣片的 1080p,不會變好或變差。使用者沒看過、沒說要這一支,不要升。
- **送件帶 `nonce`,逾時帶同一個再問。** `quick_shoot_generate`、`segment_generate`、`darkroom_generate`、`digital_double_generate`、`take_upgrade`、`sound_generate`、`video_sound_generate`、`video_dub_generate`、`sound_separate`、`music_generate`、`music_extend` 都收 `nonce`(自己取的隨機字串,8–64 字):每一筆新的生成用新的,沒收到回應就帶同一個重送。影片與圖片已經送出的會回 duplicate: true 與原本的 assetId、不再扣點;回 nonce_in_progress 是上一發還在送,等幾秒再問;回 nonce_unknown 是上一發結果不明,先用 `job_status`、`list_takes` 或 `studio_assets_list` 查,確定沒送出才換新的。沒帶 `nonce` 時逾時不要直接重送 —— 那一發多半已經生出來、也扣過點了(`take_upgrade` 逾時查樣片的 `draft.upgradedAssetId`;聲音查 `list_sounds`)。
- **等片帶 `waitSec`。** `job_status` 帶 `waitSec: 50`,還在生成就由站上等最多 50 秒,好了立刻回;時間到還沒好就再呼叫一次接著等,不要每隔幾秒自己問。
- **失敗看 code。** 工具失敗一律回 `{ ok: false, code, reason }`:reason 照實轉告使用者;rate_limited 等一下再試;plan_required、gen_not_allowed 重試沒用,請使用者處理方案或換一把允許生成的金鑰;daily_cap_reached 是今天的 MCP 扣點上限到了;internal_error 是站上出錯、可能已經執行,先查再決定要不要重送。其餘是各工具自己的 code,照工具說明處理(細節:`help` 帶 topic billing)。
- **對話卡照使用者的語言。** 會畫成對話卡的工具(生成與報價、`job_status`、片場、粗剪、全片總覽、改稿、Agent 卡)都收 `locale`;使用者說的不是中文就帶(en / ja / ko),不帶是中文。
- **存到使用者電腦時用 `fileName`。** `job_status` / `list_takes` / `take_download` 都會回建議檔名 `fileName`。可以照使用者的意思換掉前半段，但 `isDraft: true` 的樣片一定要保留 `_draft` 後綴，副檔名也不要改（MOV 就是 `.mov`）。例：`森林騎乘-a1b2c3d4_draft.mp4` → `第3場_追逐_draft.mp4`。
- **審片要真的看過畫面。** 沒看過就不要寫 `take_review`;使用者自己點過的判讀是權威,不要推翻,你的判讀只是建議。
- **`script_write` 會整份換掉專案劇本。** 專案已有劇本時,先告訴使用者,他同意了才帶 `replaceExisting: true`。
- **`score_analyze` 會整份換掉專案段落。** 專案已有段落時,先告訴使用者會換掉幾段、已生成的影片會脫鉤,他同意了才帶 `replaceExisting: true`。
- **`art_cards_extract` 重跑會換掉一部分還沒有圖的卡。** 已經有圖的保留;還沒有圖、但 `art_bible` 寫回過或使用者改過錨點句的卡,這次又抽到同一個角色 / 場景 / 道具就原卡保留(提示詞、鎖定詞、錨點句不動);其餘沒有圖的舊卡換成這次分析的結果,劇本裡已經沒有的歸檔。這次新建的卡不會照美術聖經寫(要再跑一次付費的 `art_bible` 才會補上)。專案已經有卡時,先用 `list_art_cards` 看哪幾張還沒有圖、告訴使用者哪些可能被換掉,他同意了才重跑。
- **`studio_plan_set` 同段號是改寫,拿掉也不留舊版。** 同一份清單使用者在站上也會改。重送之前先用 `studio_film_state` 帶 `folderId` 讀一次現在的清單:站上改過的段不要原樣蓋回去;要拿掉段(`remove`),先告訴使用者是哪幾段,他同意了才送。
- **`studio_cut_set` 是整份蓋掉上一版,不留舊版。** 送之前先用 `studio_film_state` 帶 `folderId` 讀現在的 `cut`,`expectedRevision` 帶它的 `revision`(還沒寫過帶 0)。回 `conflict` 是這一場的剪接在你讀了之後被改過(使用者或另一個 Agent):重讀、跟使用者確認要保留哪些,再帶新的版本號送,不要直接蓋。要清掉整場的剪接(送空的 `entries`)先問使用者。
- **劇本改寫要使用者點頭。** `scene_audit` 給的是診斷與修法,先列給他選,他同意了才動筆。
- 回傳帶 `lowBalance` 時提醒使用者餘額快不夠了。

## 有終端機時:上傳、等片、下載用命令列 `filmai`

你能下 shell 指令時,本機檔案進出改用命令列工具 `filmai`(npm 套件,`npx filmai` 不用裝),比自己 PUT、curl 省事,檔名也不會錯:

- 上傳:`npx filmai upload 檔案… --workspace <工作區> --folder <資料夾> --json`,回每個檔的 `assetId` 與 `url`(取代 `media_upload_url` → PUT → `media_upload_commit`)。
- 等片:`npx filmai wait <assetId…> --json`。逾時照樣不要重送,再跑一次 `wait`。
- 下載:`npx filmai download --assets id,id --to <資料夾>` 或 `--project <projectId>`,檔名照 `fileName`(樣片的 `_draft`、MOV 的 `.mov` 都保留)。
- 第一次用先 `npx filmai whoami`;沒登入就請使用者自己在終端機跑 `npx filmai login`(會開瀏覽器按「允許」),不要替他登入或要金鑰。
- 生成照舊用 MCP 工具,報價、確認的規矩不變。命令列的 `call` 呼叫會扣點的工具時要加 `--yes` 才會送,**只在使用者確認過報價之後**才加。

## 連線

第一次呼叫工具時,客戶端會帶使用者登入電影大師並按「允許」;沒有跳出登入,就請他到客戶端的 MCP / 連接器設定裡連線 filmai。需要 Auteur 以上方案。
