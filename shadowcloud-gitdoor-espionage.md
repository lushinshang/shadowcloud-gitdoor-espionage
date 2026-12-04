---
title: 間諜忘了關門：從 GitHub 指令紀錄看一場瞄準台灣政黨與軍事供應鏈的網路間諜行動
subtitle: Apiiro 與 Kaspersky 兩份原始報告導讀
date: 2026-12-04
language: zh-Hant-TW
sources:
  - type: 文章
    title: The spies left the door open（Apiiro Research）
    url: https://apiiro.com/blog/gitdoor
  - type: 文章
    title: Operation ShadowCloud Part 1（Kaspersky Securelist）
    url: https://securelist.com/operation-shadowcloud-gitdoor/122004/
  - type: 文章
    title: Operation ShadowCloud Part 2（Kaspersky Securelist）
    url: https://securelist.com/operation-shadowcloud-graphdoor/122005/
---

![封面插畫：深夜辦公室裡一扇半開的門，門後是排成長串的指令紙條](images/hero-16x9.webp)

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

另有 [Apiiro 原報告全文繁中譯文](translation-zh.html)（AI 翻譯，非官方）。

## 一份駭客自己寫下的待辦清單

資安事件通常只看得到惡意程式和伺服器，很少看得到「下了什麼命令」。這次不一樣。操作者把給植入程式（受害電腦上的後門）的指令放在公開的 GitHub repository（程式碼儲存庫），用完再刪掉；但 **Git 不會忘記**，每一次新增與刪除都留在 commit（版本提交）歷史裡。

資安公司 Apiiro 在 2026 年 12 月 2 日公布[它讀出來的結果](https://apiiro.com/blog/gitdoor)：**兩年間共 80,409 條指令**，受害者遍及 23 國，被點名索取的不重複檔案有 2,902 個。台灣的部分尤其具體：在國民黨主席鄭麗文與中國國家主席習近平會面的五天前，操作者就下令索取她的會談要點。

讀這份紀錄有一個前提。Apiiro 自己寫得很直白：「A command is not proof that anything happened.」受害機器回傳的內容放在 Apiiro 沒有打開的私有 repository，所以本文凡是寫「索取」，都不等於「已經外流」。能看出植入程式有回應的，是操作者自己的順序：先列磁碟、開清單裡的資料夾，再點名其中的檔案。

> 重點：這份紀錄是操作者的任務清單，看得出他們對台灣的什麼感興趣，看不出實際拿走了什麼。

## 從揭露到下架：事件時間線

這場行動的名字來自 Kaspersky。該公司[2026 年初發現這波入侵](https://securelist.com/operation-shadowcloud-gitdoor/122004/)，命名為 Operation ShadowCloud，11 月 17 日公開兩篇分析；調查中在一個台灣組織內發現兩個被植入的 MeshCentral Agent（一套合法的遠端管理工具），最初怎麼入侵不明，跡象顯示攻擊者**沿用了網路裡原本就有的舊感染**。Kaspersky 看到的受害者在亞洲與非洲，以政府部門為主；依 repository 建立日期推斷，操作者至少自 2024 年底就在準備基礎設施。

Apiiro 沿著同一條線往下挖：Kaspersky 點名九個操作者帳號，Apiiro 找出 104 個操作者 repository，其中 97 個先前沒人報告過，92 個連到實際受害機器。它在 11 月 19 日起通報 GitHub、Microsoft、17 國的國家級 CERT（電腦緊急應變團隊，含美國 CISA）與 FBI；到 11 月 25 日，**104 個 repository 全數下架**。

![圖：事件時間線，從推斷的 2024 年底起準備基礎設施到 2026 年 12 月 2 日 Apiiro 公布。資料：Apiiro、Kaspersky。](images/fig-timeline-zh.svg)

## 手法：把可信任的平台當傳令兵

Kaspersky 描述了兩個後門。**GitDoor** 用兩個 GitHub repository：**公開的那個放指令，私有的那個收結果**。**GraphDoor** 走 Microsoft Graph，把檔案寫進 SharePoint 文件庫。兩者都能再透過訊息服務 Ably 轉送流量，並能視需要下載外掛、把程式碼直接注入記憶體執行。

運作方式很樸素。植入程式定期去讀公開 repository 裡一個以自己代碼命名的檔案；操作者要下令，就 commit 這個檔案，之後再刪。指令本身只是動詞加參數：列目錄、傳檔、上傳工具、執行命令列。

![圖：GitHub 指令管道的運作方式。資料：Apiiro、Kaspersky。](images/fig-c2-zh.svg)

多數企業網路不會封鎖 github.com，這正是設計的重點。代價是，這個平台忠實地替操作者留下了完整紀錄。

Apiiro 統計操作者上傳的 494 支 Windows 程式，其中 347 支在 11 月 18 日查詢時於 VirusTotal 沒有紀錄（實際靜態分析 355 支）。裡面有竊取多種通訊軟體資料的外掛（含 LINE、WeChat、Telegram、WhatsApp），**原報告沒有說明台灣受害者是否遭使用**。

## 台灣政治：會面前就在等的講稿

### 習鄭會前後

鄭麗文 4 月 7 日啟程訪中，4 月 10 日在北京會見習近平。根據 Apiiro 解出的指令：

- **4 月 5 日**：向國民黨大陸事務部的電腦下令傳回**「重要會談講話參考-最終版(7-2).docx」**，以及她與北京市委書記會面的談話要點。路徑裡寫著「115兩黨高層會面」（115 即民國 115 年）。
- **隔天**：索取下一版稿件與籌備會議紀錄。
- **訪中尾聲中方公布十項對台措施，三天後**：索取黨內彙整（Apiiro 圖表標示 4 月 15 日，UTC，索取十項成果表）。
- **4 月 16 日**：不到七分鐘內六條指令，一路列磁碟、開資料夾，最後索取前一天中常會的會議紀錄草稿。
- **5 月 8 日**：索取習近平講話全文與國民黨針對十項措施的工作規劃。

![圖：習鄭會前後，國民黨電腦上被索取的文件。日期依 Apiiro（部分為 UTC）。](images/fig-kmt-zh.svg)

清明連假是例外。後文會提到，操作者在中國多數國定假日幾乎停擺；但今年清明期間，負責國民黨的那一組**仍發出 651 條指令**，同時在索取習鄭會的文件。

### 三黨都在名單上

Apiiro 認為操作者在 11 月 28 日地方選舉前，跨黨派鎖定台灣政黨政治的內部資訊：

| 對象 | 被索取的資料 |
|---|---|
| 國民黨 | 2025 年 11 月國民黨與民眾黨主席會面當天索取該場會面資料；中常會開會隔天索取會議紀錄草稿 |
| 民眾黨（某立委辦公室） | 黨團院會攻防策略、對中選會委員被提名人的詢問題目、兵役相關法律修正草案 |
| 民進黨（新竹黨部） | 中央黨部部門主管名冊、地方選舉提名時程 |

把這些放在一起看，操作者要的不只是高層會面的講稿。**人事名冊、提名時程、院會攻防**，是理解一個政黨接下來會怎麼動的材料。這是本文的推論，原報告只列出索取項目。

### 曝光之後沒有收手

Kaspersky 的報告在 11 月 17 日台北時間下午 4 時（08:00 UTC）公開。Apiiro 的時間線顯示：

- 公開前 15 分鐘，操作者把一支 Windows kernel 漏洞利用程式上傳到服務國民黨的 repository（以公開利用程式重編；Apiiro 指出 Microsoft 已於 6 月修補該漏洞，且仍將它標示為未遭利用）。
- **23 分鐘後**，新指令排給一台保存國民黨網域政策檔的電腦。公開後當天排入 239 條指令，其中 188 條送往這一台。操作者寫了群組原則（Group Policy，網域統一派送設定的機制）排程工作，**設定在黨內 16 台電腦執行他們的程式**，並投放兩個載入器與一個偽裝的驅動程式。這些是指令紀錄，不證明執行成功。
- **11 月 18 日**：第二個 Group Policy，這次不限定主機。
- **11 月 19 日**：回到同一台國民黨電腦，上傳改版的 SockTail，一種能讓機器加入私有 Tailscale 網路並開代理的工具。**指令無法顯示它是否啟動**。
- **11 月 23 日**，選舉前五天：在存放國民黨網站與支付網站資料夾的電腦上開新連線，下令透過 Pusher 訊息服務建立代理，並投放工具。

![圖：Kaspersky 公開後的七天。資料：Apiiro。](images/fig-after-zh.svg)

GitHub 在 11 月 25 日前完成下架，切斷的只是這一條管道。19 日上傳的 Tailscale 工具、23 日下令建立的 Pusher 代理都不依賴 GitHub，兩者若已啟動，仍可能有效（本文推論）。

> 重點：下架不等於清除，受影響組織需要自己做事件應變。

## 台灣軍事與基礎設施：從供應商下手

Apiiro 的描述是，操作者透過供應商接近台灣軍方，這些較小公司的檔案能勾勒出單位、訂單和營區。兩家無人機供應商的業務資料夾都被列出並索檔。**原報告沒有具名任何一家**，本文也不推測。

- **無人機供應商甲**：資料夾中有陸戰隊、海軍與陸軍單位的付款與報價資料夾。
- **無人機供應商乙**：被索取陸軍訓練無人機訂單的檔案；一份致國防部、關於更換遙控器的公文，**相隔七個月、從兩個不同 repository 被索取兩次**。
- **軍事基地自動化承包商**：監控系統架構圖、營區 CAD 圖、IP 位址表。

![圖：台灣軍事與基礎設施相關的索取目標類別。原報告未具名，本圖只列類別。資料：Apiiro。](images/fig-military-zh.svg)

同一份公文隔了七個月又被另一個 repository 索取，很難用「隨手掃到」解釋；營區圖面配上 IP 表，意義也超出一般商業情蒐（本文推論）。

基礎設施方面，Apiiro 說操作者要的是「理解、並可能干擾」這些系統所需的技術檔案，且多半從承包商下手：列出一套捷運維修系統的原始碼目錄，索取一家供水事業的智慧水表文件、高雄的工業控制設定檔，以及一家攝影機廠韌體資料夾中的私鑰。

> 重點：「可能干擾」是 Apiiro 的判斷，指令本身沒有顯示任何破壞行為。

## 放到全球看

2,902 個不重複檔案中，Apiiro 分類出政府與外交 587 個、軍事與國防 464 個、政黨 134 個。分類先依檔案類型（帳密、郵件另成一類），再依受害組織，所以「政黨 134」不含政黨的帳密與郵件類檔案。**這是 23 國的合計，不是台灣的數字**。

![圖：被索取的 2,902 個不重複檔案分類（全球合計）。另有 752 個無法歸類、292 個為操作者自己的暫存檔。資料：Apiiro。](images/fig-categories-zh.svg)

台灣是其中一條區域線，操作者另有菲律賓、越南與東南亞、尚比亞與烏干達、南亞與中亞、拉美與義大利等團隊分工。報告點到的案例包括：透過菲律賓海岸防衛隊追蹤在菲美軍動態（有日期的菲律賓海岸防衛隊文件，索取時中位數為成文後 2 天，全體受害者是 32 天）；賴清德總統訪問史瓦帝尼三週後，操作者進入該國國家資料中心；以及義大利外交智庫、祕魯國防部、加勒比海與中亞外交部。美國方面則有一家替約 20 家川普俱樂部與度假村建站的公司、一個大型工會與一家聯邦承包商。

## 誰做的：三家的把握程度不一樣

![圖：以辦公室作息比喻指令的時間規律（示意插畫，非資料圖）。](images/fig-office-16x9.webp)

Apiiro 的主要線索是作息。85% 的指令在北京時間上午 8 時到晚間 7 時寫入，中午有休息；一個星期六的量大約是平日的七到八分之一；中國多數國定假日幾乎停擺，官方為連假安排的補班週六又恢復活動，這套行事曆只有中國大陸在用。另外有簡體中文資料夾名稱、Yahoo 與網易 163 信箱註冊的帳號。

Apiiro 的結論是操作者應為設在中國大陸的辦公室團隊，但自己加註：**「That is an assessment, not proof.」**它也承認任何單一跡象都可以偽造，只是要跨六個區域團隊、維持兩年都偽造得一致很困難。另外，指令檔本身沒有簽章，commit 作者名可任意填寫，能指向帳號的是 GitHub 自己的 push 紀錄。

![圖：Kaspersky、Apiiro、Sophos 的歸因說法與限定語。](images/fig-attribution-zh.svg)

- **Kaspersky 最保守**：[目前資訊不足以明確歸因到特定組織](https://securelist.com/operation-shadowcloud-graphdoor/122005/)。在數台受害系統上，它看到中文使用者駭客組織 FamousSparrow、CopperTurtle 與 GitDoor 共用暫存目錄、植入時間相差一天內；它認為這不證明直接關係，但顯示可能有中文使用者團體在開發或使用這些後門。
- **Apiiro**：研判是中國大陸的辦公室團隊。
- **Sophos** 追蹤到同一行動的一部分，稱為 BRONZE SANDCASTLE。其[分析文章](https://www.sophos.com/en-us/blog/bronze-sandcastle-deploys-modified-meterpreter-shells)分析 2025 年 8 月至 2026 年 8 月的事件，稱它是以中國為基地（China-based）的組織，受害地區包括台灣；其[威脅檔案頁](https://www.sophos.com/en-us/threat-profiles/bronze-sandcastle)用語更進一步，稱**可能（likely）受中華人民共和國領導層指示行事**。兩個名稱指向同一行動，依據是 Kaspersky 提到 Sophos 先前觸及這波行動的一部分、Sophos 文中出現 Kaspersky 也列出的 GitHub 帳號，以及 Apiiro 在上傳工具中比對到 Sophos 公布的檔案。

與台灣直接相關的還有網域名稱。Kaspersky 列出的 C2（指揮控制）網域中有 ekmt[.]tw 與 twnic[.]top；Apiiro 指出 ekmt[.]tw 的名稱對應國民黨內部網域，一台在 3 至 5 月間用於國民黨相關 repository 的中繼伺服器，網路掃描資料至今仍以它為主機名。

## 給防守方：看到什麼要警覺

以下是依兩份原報告技術內容整理的攻防對照，各欄都含本文補充的建議。

| 手法 | 看哪裡 | 怎麼擋 | 治理重點 |
|---|---|---|---|
| GitHub 當指令管道 | 非開發用途的伺服器、桌機或 NAS 全天候輪詢 api.github.com 的 repository 內容；組織看得到的任何 repository 出現 INSOMNIA 作者與「commit from INSOMNIA」訊息 | 伺服器與儲存設備限制對外連線 | 不因平台可信就整包放行 |
| SharePoint、Ably、Pusher | 對陌生租用戶 SharePoint 站台的 Graph 寫入；非業務需要的訊息服務連線 | 租用戶限制、代理伺服器網站分類 | 盤點實際用到的雲端服務 |
| DLL 側載、遠端管理工具 | 暫存目錄裡的簽章程式搭配供側載的 DLL；不屬於自家的 MeshCentral Agent | 應用程式控制、遠端工具允許清單 | 資產清冊要含遠端管理工具 |
| 透過群組原則派送 | 網域政策與 SYSVOL（網域共用的原則資料夾）內排程工作的異動 | 網域控制層級隔離、政策變更覆核 | 政黨、承包商也需要網域事件應變能力 |
| 向小型供應商索取資料 | 大量壓縮打包後外傳、異常的檔案清單瀏覽 | 端點偵測、資料最小化 | 國防與關鍵設施採購合約納入資安要求 |

**Apiiro 附錄另列出排程工作名稱**、WDigest（Windows 舊式驗證設定）明文密碼開關被打開、特定暫存目錄與檔名組合等入侵指標，完整清單請看[原報告](https://apiiro.com/blog/gitdoor)與 Kaspersky 兩篇的 IOC 段落。

## 各界怎麼說，哪裡和原報告不一樣

**回應面：** 截至 2026 年 12 月 4 日上午，本文所據的中英文報導尚未見國民黨、民進黨、民眾黨、國防部、資安署、調查局、國安局、陸委會、國台辦、中國外交部或 TWCERT/CC 對 Apiiro 報告的公開回應；**這不代表相關單位沒有處理**。

**轉述面：** 自由時報與三立的報導都有寫到指令不能證明檔案已經外流，以下只列和原報告有落差的地方。

| 來源 | 說法 | 和原報告的落差 |
|---|---|---|
| [自由時報 12/3](https://news.ltn.com.tw/news/politics/breakingnews/5661807)、[12/4](https://news.ltn.com.tw/news/world/paper/1780926) | 針對台灣目標的指令 5,162 條、索取 602 個檔案 | Apiiro 公開的正文與圖表未見這兩個數字，屬單一來源 |
| [自由時報 12/4](https://news.ltn.com.tw/news/world/paper/1780926) | 小標稱「竊走」鄭麗文講稿、標題稱「中共駭客」 | 原報告證明的是下令索取；歸因是中國大陸團隊的研判，沒有指認政府或政黨 |
| [三立（鏡週刊轉載）](https://www.mirrormedia.mg/external/setn_1949167) | 從民進黨新竹黨部「取得」提名時程 | **超出指令紀錄能證明的範圍** |
| [Taipei Times](https://www.taipeitimes.com/News/front/archives/2026/12/04/2003868848)、自由時報 12/3 | 通報對象包括台灣的 TWCERT/CC | 原報告只寫 17 國的國家級 CERT，未逐一點名 |

Taipei Times 與自由時報這兩家的報導有同一位記者署名，不宜視為兩個獨立來源。

## 讀完該帶走什麼

這份紀錄少見之處，是讓防守方能對照時間。從習鄭會前的索稿到曝光後的回頭布置，節奏緊貼政治行事曆。

對政黨與供應商來說，現在就能查三件事：伺服器和 NAS 有沒有全天候向 GitHub 輪詢；網域政策最近有沒有多出沒人認得的排程工作；有沒有不是自己裝的遠端管理工具。而且**不要因為 repository 下架就結案**。

還不知道的事也要記住：**哪些檔案真的傳出去了**、台灣實際受影響的單位有多少、背後是否有政府指示。

> 重點：三家資安公司給的答案強度不同，引用時別把它們混成一句。

## 製作說明

本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿：Claude Sonnet 5.5 統籌、撰稿與審稿，譯文由 agy Gemini 4 Hydrogen 翻譯、Sonnet 審校，插畫由 Codex 生成。依據 2026 年 12 月 4 日上午可見的公開資料；Apiiro 部分日期以 UTC 標示。

[Apiiro 原報告全文繁中譯文](translation-zh.html)

## 來源清單

- [Apiiro Research：The spies left the door open（2026-12-02）](https://apiiro.com/blog/gitdoor)（[本站繁中譯文](translation-zh.html)）
- [Kaspersky Securelist：Operation ShadowCloud Part 1，GitDoor（2026-11-17）](https://securelist.com/operation-shadowcloud-gitdoor/122004/)
- [Kaspersky Securelist：Operation ShadowCloud Part 2，GraphDoor 與歸因（2026-11-17）](https://securelist.com/operation-shadowcloud-graphdoor/122005/)
- [Sophos：BRONZE SANDCASTLE deploys modified Meterpreter shells](https://www.sophos.com/en-us/blog/bronze-sandcastle-deploys-modified-meterpreter-shells)
- [Sophos 威脅檔案：BRONZE SANDCASTLE](https://www.sophos.com/en-us/threat-profiles/bronze-sandcastle)
- [SecurityWeek：GitHub History Exposes Two Years of Chinese Espionage Orders（2026-12-03）](https://www.securityweek.com/github-history-exposes-two-years-of-chinese-espionage-orders/)
- [Taipei Times：Hackers targeted all major political parties（2026-12-04）](https://www.taipeitimes.com/News/front/archives/2026/12/04/2003868848)
- [自由時報：中國駭客滲透藍綠白與國軍（2026-12-03）](https://news.ltn.com.tw/news/politics/breakingnews/5661807)
- [自由時報：資安業者驚爆（2026-12-04）](https://news.ltn.com.tw/news/world/paper/1780926)
- [三立新聞（鏡週刊轉載）：長期滲透台灣政壇引關注（2026-12-03）](https://www.mirrormedia.mg/external/setn_1949167)
