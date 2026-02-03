# AI 應用與開發 圖像生成與應用

## 一、前言說明：AI 圖像生成的底層邏輯

### 1. 生成式 AI 的演進 (The Evolution)

這不是一夕之間發生的魔法，而是從「規則」到「統計」的典範轉移：

#### **階段一：演算法生成藝術 (Algorithmic Generative Art)**

- **代表工具**：**p5.js**, Processing.
- **核心邏輯**：**「人寫規則，電腦執行」**。
- **運作方式**：藝術家透過程式碼撰寫明確的邏輯（如：`if (x > 100) drawCircle()`）並引入「隨機數 (Randomness)」來創造變化。即使圖像再複雜，其背後的每一筆畫都是人類邏輯的延伸。

##### 演算法生成藝術圖解

![1-1-1-p5js](assets/images/1-1-1-p5js.jpeg)

> **演算法藝術的應用場景**
>
> - **互動裝置藝術 (Interactive Installation)**：結合感測器，當人走過去時，牆上的幾何圖形會跟著變化 (e.g., TeamLab)。
> - **資料視覺化 (Data Visualization)**：將複雜的天氣數據、股市漲跌，轉化為有機的流動圖形。
> - **特點區隔**：這階段的創作是「可解釋的」(Explainable)，每一條線為什麼這樣畫，工程師都解釋得出來；而後面的 AI 生成，更多了「不可解釋」的黑盒子特性。

[P5.js 教學線上範例 - https://iffyart.github.io/GenAI-Vision-Application-Development/assets/html/1-1-1-p5js.html](https://iffyart.github.io/GenAI-Vision-Application-Development/assets/html/1-1-1-p5js.html)

[線上背景圖片產生器範例 - https://bgjar.com/](https://bgjar.com/)

#### **階段二：對抗生成網路 (GANs, Generative Adversarial Networks)**

- **核心邏輯**：**「左右互搏，互相演化」**。
- **運作方式**：這是深度學習生成圖像的早期霸主。它由兩個神經網路組成：
  1.  **生成器 (Generator) - 偽造者**：負責製造假鈔（生成假圖片）。
  2.  **判別器 (Discriminator) - 警察**：負責分辨這張鈔票是真鈔還是假鈔（分辨真圖與 AI 圖）。
  - _結果_：警察越來越會驗鈔，偽造者的技術也被迫越來越高超，最終生成出以假亂真的圖片。

##### 對抗生成網路圖解

![1-1-2-GAN](assets/images/1-1-2-GAN.jpeg)

#### **階段三：擴散模型 (Diffusion Models)**

- **核心邏輯**：**「從毀滅中重建」**。
- **運作方式**：現今的主流技術（Midjourney, Stable Diffusion 背後的原理）。
  - **Forward (加噪)**：想像將一滴墨水滴入水中，直到整杯水變混濁（純雜訊）。
  - **Reverse (去噪)**：AI 學習如何從這杯混濁的髒水中，逆向推導還原回最初的那滴墨水。這種方式比 GANs 更穩定，且能產生更多樣化的細節。

##### 擴散模型去噪過程圖解

![1-1-3-Diffusion](assets/images/1-1-3-Diffusion.jpeg)

##### AI 生成演化三階段圖解

左邊是 p5.js 的幾何線條；中間是 GAN 生成的模糊人臉；右邊是 Diffusion 生成的高清細節圖
![1-1-4-AI-Evolution](assets/images/1-1-4-AI-Evolution.jpeg)

##### 使用不同風格的 AI 生成圖片

使用不同的關鍵字，可以生成不同的風格的圖片，這就是藉由 CLIP 將文字與圖像映射到同一個向量空間，引導擴散模型朝該方向生成。

![1-1-5-AI-Style](assets/images/1-1-5-AI-Style.jpeg)

### 2. 技術概念解析 (Core Concepts)

要駕馭它，必須理解它眼中的世界：

#### **A. 潛在空間 (Latent Space) - "壓縮的宇宙"**

- **概念**：AI 處理圖片不是針對幾百萬個像素 (Pixels) 運算，而是先透過 VAE (Variational Autoencoder) 將圖片壓縮成一個「高維度的數學座標」。
- **比喻**：想像超市的貨架。所有「紅色圓形水果」都在同一區（蘋果、番茄），而「黃色長條水果」在另一區（香蕉）。AI 創作的過程，其實就是在這個巨大的地圖上「漫遊」，找到一個從未有人去過的座標，然後將其「解壓縮」成圖像。

#### **B. CLIP (Contrastive Language-Image Pre-training) - "翻譯蒟蒻"**

- **概念**：由 OpenAI 開發，它是連接「文字」與「圖像」的翻譯機。
- **運作**：它將圖像與文字映射到同一個向量空間。當你輸入 "A cute dog"，CLIP 會計算這個向量與潛在空間中哪些圖像特徵的向量最接近（Cosine Similarity），引導擴散模型朝該方向生成。

#### **C. 條件控制 (Conditioning) - "除此之外的規範"**

- **概念**：除了文字 Prompt，我們還能給 AI 更多限制。像是給它一張線條圖 (Canny)、一張深度圖 (Depth) 或是一個人體骨架圖 (OpenPose)。這就是 **ControlNet** 的核心。

##### AI 圖像生成核心概念圖

![1-2-1-ControlNet](assets/images/1-2-1-ControlNet.jpeg)

### 3. 現行應用與各產業範例 (Industry Use Cases)

AI 已從「玩具」變成「生產力工具」：

- **遊戲開發 (Game Dev)**：
  - _資產生成_：生成無接縫貼圖 (Seamless Texture)、UI 圖示、道具 Icon。
  - _3D 輔助_：先用 AI 生成三視圖，建模師再依此建模；甚至直接將圖轉為 3D 模型 (TripoSR / Meshy)。
  - _NPC 對話_：利用 LLM + TTS 結合圖像生成，創造有臉孔且能即時語音互動的 NPC。
- **建築與室內設計 (Architecture)**：
  - _快速渲染_：將隨手畫的潦草草圖 (Scribble)，透過 ControlNet 瞬間渲染具體的材質與光影。
  - _風格遷徙_：同一個客廳模型，一鍵切換「北歐風」、「工業風」、「日式侘寂風」給客戶挑選。
- **時尚與電商 (Fashion & E-commerce)**：
  - **虛擬試穿 (VTON)**：不需外拍，利用 AI 將衣服「穿」在不同模特兒身上 (ID-Preserving)。
  - **場景合成**：將棚拍的球鞋，透過 Inpainting (重繪) 技術，自然地合成到「雨後的東京街頭」。
- **影視動畫 (Film & Animation)**：
  - _動態分鏡 (Animatic)_：用 AI 快速生成有氛圍的分鏡腳本，甚至生成簡易動態預覽 (Gen-2 / Kling)，節省前期溝通成本。
  - _Matte Painting_：生成壯闊的科幻城市背景或外星球地貌，供合成師使用。
- **漫畫與連環畫 (Comics & Webtoons)**：
  - _背景輔助_：漫畫家繪製角色，AI 自動生成繁複的教室、街道背景（需訓練專屬 Style LoRA）。
  - _上色助手_：將黑白線稿自動上色，提供配色靈感。
- **行銷與社群 (Marketing)**：
  - _時事跟風_：當網路上出現熱門迷因（如：大谷翔平愛犬），小編能在一分鐘內生成自家吉祥物與該迷因互動的圖片。
- **產品設計 (Product Design)**：
  - _CMF 探索_：針對同一個造型的吹風機，快速生成 50 種不同的 Color (色彩), Material (材質), Finish (表面處理) 組合。

[線上 AI 應用與開發 圖像生成與應用 - https://iffyart.github.io/GenAI-Vision-Application-Development/assets/html/1-3-1-Industry.html]

<br>

## 二、觀念建立與工具掃盲 (AI Literacy)

### 1. 為什麼大學老師需要關注圖像生成？

- **讀圖時代的競爭力**：現在的學生習慣「滑 Instagram/TikTok」，圖像資訊的吸收效率遠高於純文字。高品質圖像能抓住學生眼球。
- **跨領域的通用性**：
  - **醫學/生物**：生成不存在的病變示意圖、微觀細胞結構（無版權問題）。
  - **歷史/社會**：重現「宋朝夜市」的繁華景象，或將歷史人物「復活」進行對話。
  - **物理/數學**：將「多維空間」、「量子糾纏」等抽象概念具象化。

> **[🧠 延伸知識] 為什麼人腦偏愛圖像？ (The Psychology of Visuals)**
>
> - **圖優效應 (Picture Superiority Effect)**：研究顯示，人腦對於圖像的記憶留存率遠高於純文字。三天後，人們可能只記得 10% 的聽覺資訊，但若加上圖像，記憶率可提升至 65%。
> - **雙重編碼理論 (Dual Coding Theory)**：文字與圖像分別透過不同的認知通道處理。當兩者同時呈現時，大腦建立了兩條提取路徑，顯著降低「認知負荷 (Cognitive Load)」，讓學生能瞬間理解複雜概念（如：一張解剖圖勝過千字描述）。

##### 圖像的確立認知 (Visual Ambiguity Resolution)

為什麼我們需要圖像？因為文字即使再精確，在不同背景的人腦中仍有巨大的認知落差。

![2-1-1-Industry](assets/images/2-1-1-Industry.jpeg)

> **[💡 延伸思考] 同一個字，不同的世界**
>
> 舉例來說，當我們說到 **"Server"**：
>
> - **工程師**：想到的是機房裡閃爍燈號的「伺服器」。
> - **餐廳經理/廚師**：想到的是端著盤子的「服務生」。
>
> 當我們說到 **"Switch"**：
>
> - **網管人員**：想到的是「網路交換器」。
> - **水電師傅**：想到的是牆上的「電燈開關」。
> - **大學生/玩家**：想到的是「Nintendo Switch 遊戲機」。
>
> 這就是 **雙重編碼** 的重要性。一張圖能瞬間消除所有歧義，確保所有人都在同一個頻率上溝通。

### 2. 從需求出發：您想創造什麼？ (Function-First Approach)

身為業界人員，我們不先談工具，先談「目的」。不同的創作目的，需要不同的「兵器」：

#### **A. 遊戲場景與概念氛圍 (Game Arts & Scenery)**

- **核心需求**：極致的光影、構圖張力、創意發散。
- **推薦武裝**：**Midjourney v6**
  - _理由_：它的美學模型是目前最強的，能用最簡單的 Prompt 產出電影級的畫面。適合製作 Title Screen、Loading 畫面或初期 Moodboard。

#### **B. 人物角色與一致性控管 (Character Design)**

- **核心需求**：三視圖 (Character Sheet)、精準骨架控制、換衣不換臉。
- **推薦武裝**：**Stable Diffusion (WebUI/ComfyUI)** 或 **FLUX.1**
  - _理由_：唯有透過 **ControlNet** (骨架控制) 與 **LoRA** (角色微調模型)，才能確保角色在漫畫或遊戲中穩定演出，不會「每一格都長得不一樣」。

#### **C. 商業圖表與資訊視覺化 (Infographics & Charts)**

- **核心需求**：邏輯清晰、文字正確、向量格式 (SVG) 可編輯。
- **推薦武裝**：**Napkin.ai**
  - _理由_：專為商務人士設計。你丟入一段文字（如：行銷漏斗理論），它直接生成可編輯的向量圖表，完勝傳統 AI 產圖的亂碼問題。

#### **D. 簡報與排版設計 (Presentation & Layout)**

- **核心需求**：快速產出 PPT 結構、排版美觀。
- **推薦武裝**：**Gamma** / **Canva AI**
  - _理由_：Gamma 能一鍵生成完整的 Slide Deck；Canva 則能利用 Magic Edit 快速修改配圖。

#### **E. 影視動畫與動態分鏡 (Video & Motion)**

- **核心需求**：讓靜圖動起來、運鏡控制。
- **推薦武裝**：**Runway Gen-3** / **Luma Dream Machine** / **Kling (可靈)**
  - _理由_：目前的影片生成三巨頭，能生成 5~10 秒的高品質片段，足夠用於動態分鏡 (Animatic) 或社群短影音。

---

### 3. 主流平台總結 (Platform Summary)

了解需求後，我們將工具歸納為三大類：

| 平台類型       | 代表工具                             | 適用族群                    | 關鍵優勢                                                   |
| :------------- | :----------------------------------- | :-------------------------- | :--------------------------------------------------------- |
| **簡單雲端系** | **Midjourney**, **DALL-E 3**         | 老師、企劃、行銷            | **門檻低**。像聊天一樣，無需搞懂硬體，美感由 AI 負責。     |
| **硬核本地系** | **Stable Diffusion**, **FLUX.1**     | 設計師、遊戲美術、工程師    | **控制力強**。可精修細節、訓練私有模型，**免費**但吃顯卡。 |
| **垂直應用系** | **Napkin.ai**, **Gamma**, **Runway** | 特殊需求者 (圖表/簡報/影片) | **專精化**。解決通用模型做不好的特定痛點。                 |

> **[個人推薦] Google One (Gemini Advanced/Imagen 3)**
>
> - **Banner 與行銷素材神器**：Google 整合了最新的 **Imagen 3** 模型，在寫實度、光影質感與文字構圖上表現極為優秀。
> - **生態系優勢**：如果您是 Google One AI Premium 訂閱戶，除了能生成高品質圖片，更能直接在 **Google Slides** 或 **Docs** 中呼叫 AI 快速製作 Banner，是目前「生產力」最高的選擇。 |

<br>

## 三、教學賦能——打造高品質教材 (Content Creation)

### 1. 提示詞工程 (Prompt Engineering)

這是一門「準確描述腦中畫面」的技術，我們通常分為**三個維度**來思考：

#### **A. 基礎公式 (The Formula)**

`[主體 Subject]` + `[行為 Action]` + `[環境 Context]` + `[風格 Style]` + `[參數 Parameters]`

#### **B. 情境應用策略 (Scenario Strategy)**

不同情境下，Prompt 的重點完全不同：

- **情境 1：追求「真實攝影感」(Photorealism)**
  - _重點_：強調相機、光線、物理質感。
  - _關鍵字_：`Canon R5`, `85mm lens`, `f/1.8` (大光圈景深), `Natural lighting`, `Texture of skin`, `Hyper-realistic`.
  - _範例_：_"A portrait of an elderly man, wrinkles and skin texture, natural window lighting, shot on 35mm film, melancholic atmosphere."_
- **情境 2：追求「風格化插畫」(Stylized Art)**
  - _重點_：強調畫風、筆觸、藝術家。
  - _關鍵字_：`Vector art`, `Flat design`, `Watercolor`, `Thick lines`, `Pastel colors`, `Trending on ArtStation`.
  - _範例_：_"A cyberpunk city street at night, neon lights, anime style, cel shaded, vibrant colors, by Makoto Shinkai."_

#### **C. 進階工程技巧 (Engineering Pro Tips)**

1.  **權重控制 (Weighting)**：
    - AI 常常聽不懂重點。在 Midjourney 可以用 `::` 加權，在 Stable Diffusion 用 `(word:1.5)`。
    - _例子_：`Forest::2, fog::1` (森林比霧更重要)。
2.  **與其說「不要什麼」，不如說「要什麼」**：
    - 相較於一直說 "No ugly face"，不如詳細描述 "Symmetrical face, sharp eyes, clear skin"。
3.  **迭代思維 (Iteration)**：
    - 沒有人能一次詠唱成功。先生成一張，觀察缺點（如：光太暗），然後在Prompt中加入對應修飾詞（如：`bright studio lighting`），重複此過程。

#### **✨ 實戰：優化你的 Prompt**

| 等級              | Prompt 範例                                                                                                                                                                                    | 生成結果預期                                                       |
| :---------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------- |
| **Lv.1 (太籠統)** | "A dog." (一隻狗)                                                                                                                                                                              | 隨機的狗，背景不明，風格不一。                                     |
| **Lv.2 (加細節)** | "A cute golden retriever running in the park, sunny day." (一隻可愛的黃金獵犬在公園跑，晴天)                                                                                                   | 畫面清楚，但可能構圖普通，像路人拍的照片。                         |
| **Lv.3 (大師級)** | "A dynamic low-angle shot of a joyful golden retriever leaping catching a frisbee, green park background, golden hour sunlight, rim lighting, high detail fur, 8k resolution, photorealistic." | 具備動感低角度、黃金光感、逆光邊緣光、毛髮細節清晰的專業攝影作品。 |

##### 不同等級的差異示意圖

![3-1-1-Prompt](assets/images/3-1-1-Prompt.jpeg)

### 2. 資訊圖表與視覺化抽象概念

老師最實用的功能——將「知識」轉為「視覺」：

- **資訊圖表 (Infographics)**：
  - _Prompt 範例_："A minimal infographic vector art illustrating the water cycle, flat design, white background, distinct colors for evaporation and precipitation."
  - _工具推薦_：**Napkin.ai** (直接貼上文字生成架構圖) 或 **Recraft.ai** (生成向量圖)。
- **視覺化抽象概念**：
  - 如何畫出「焦慮」？"Abstract representation of anxiety, chaotic tangled lines, dark blue and grey heavy atmosphere, expressionism style."
  - 如何畫出「量子糾纏」？"Two glowing particles connected by a swirling energy thread in a dark void, visualizing quantum entanglement, sci-fi style."

##### 圖像說明

![3-2-1-Infographics](assets/images/3-2-1-Infographics.jpeg)

- **內容**：左邊是教科書上枯燥的「水循環」文字描述；右邊是 AI 生成的現代扁平化設計圖表。
- **標註**：視覺化帶來的認知降載。

##### Napkin 產生的示意圖

![3-2-2-Napkin](assets/images/3-2-2-Napkin.jpeg)

### 3. 製作一致性的教學素材 (Consistency)

這是生成式 AI 的「聖杯」。在製作繪本或系列教材時，如何讓角色不「換臉」？

- **Seed (種子碼) 鎖定**：固定亂數基礎，讓構圖變化減小。
- **Character Sheet (角色表)**：
  - Prompt: _"Concept art character sheet of a cute robot teacher, white and blue metal, front view, side view, back view, neutral background"_。
  - 先生成這張，之後剪下各個角度作為參考圖 (Image Prompt)。
- **IP-Adapter (墊圖神器)**：Stable Diffusion 的強大功能。將角色的臉部圖片作為「臉部特徵參考」，強制新生成的圖片使用同一張臉。
- **Gen_ID (DALL-E 3)**：在同一個對話 Session 中，要求 ChatGPT "Maintain the same character ID" 來保持一致。
- **[新玩意] Google Whisk (Labs)**：
  - _原理_：Google 最新推出的實驗工具（Labs）。它不靠複雜咒語，而是讓你「拖拉圖片」。
  - _做法_：你可以上傳一張「自拍照」作為 **Subject (主體)**，再上傳一張「浮世繪」作為 **Style (風格)**。Whisk 會自動融合兩者，生成「浮世繪風格的你」，完美解決了「畫風統一」與「主角不變」的難題，門檻比 Stable Diffusion 低非常多。

### 4. 進階應用：用 AI 寫程式製作互動教材

老師不需要精通程式，只需要精通「如何問 AI」：

- **工具**：Google Gemini。
- **Prompt 範例**：
  > "Create web app，使用 HTML 製作，用 svg 繪製一個可交互動態示範： 「工作範例」的工作原理。"
- **結果**：30秒內生成一個可互動的物理實驗網頁，老師只需複製貼上即可使用。

[React useState 線上範例 - https://iffyart.github.io/GenAI-Vision-Application-Development/assets/html/3-4-1-react.html](https://iffyart.github.io/GenAI-Vision-Application-Development/assets/html/3-4-1-react.html)

<br/>

## 四、課程設計與學生引導 (Pedagogy)

### 1. 翻轉教材設計：跨學科的批判性思維 (Critical Thinking)

在 AI 能夠輕易產出「逼真圖像」的世代，教育的重點不再是「畫得像」，而是**「判斷真偽」**與**「跨域整合」**。

#### **A. 擴增認知與多元觀點 (Diverse Cognition)**

AI 能打破單一學科的限制，讓學生看見「可能」的世界：

- **物理 x 藝術**：請 AI 繪製不可見的「重力波」或「四維空間」，讓抽象概念具象化，幫助學生理解複雜理論。
- **生物 x 設計**：設計一種「適應極端高溫」的架空生物。學生必須運用生物學知識（散熱結構、表皮材質），才能寫出合理的 Prompt，而非天馬行空亂畫。

#### **B. 現實驗證與批判力 (Reality Check)**

AI 就像一個「很會畫畫但常說謊的學生」。我們利用這個特性來訓練學生對 **「現實世界」** 的認知：

- **作業範例：AI 考古學 (The AI Archaeologist)**
  - _任務_：生成一張「1920年代台灣街頭」的照片。
  - _批判過程_：
    1.  **驗證細節**：AI 畫的建築是「巴洛克式」還是「閩南式」？符合當時的都市計畫嗎？
    2.  **尋找謬誤**：路人的服裝是 1920 的風格，還是誤植了 1950 的元素？招牌文字是正確的漢字嗎？
  - _教學目標_：學生必須先對「真實歷史」有深刻的研究，才有能力指出 AI 的錯誤。**這反過來強化了學生對現實世界的觀察力與考據能力。**

> **[💡 核心觀念]** 在 AI 時代，我們培養的不是「繪圖工匠」，而是具備 **「批判力」** 與 **「邏輯驗證能力」** 的指揮官。

### 2. 概念明確化 (Concept Clarification)

解決「語言的歧義性」是 AI 在教學現場最大的價值：

- **文字的認知落差**：
  - 當老師說「設計一個**溫馨**的客廳」時，來自北歐的學生想到「極簡白牆與木頭」，來自台灣的學生想到「暖黃光與布沙發」。文字描述在每個人的腦海中產生的畫面是截然不同的。
- **圖像即共識 (Visual Consensus)**：
  - AI 生成圖能瞬間將這些抽象形容詞「具象化」。透過產圖，師生能指著同一張圖溝通：「這裡的『溫馨』是指這種色溫嗎？」。
  - **教學應用**：利用 AI 快速對焦（Sync），確認所有人對專題方向的認知是一致的，避免「做了半學期才發現誤會老師的意思」。

### 3.「多元化」發想 (Ideation) - 打破同溫層

- **數量暴力法**：人類大腦容易「固著」。
- **案例**：設計系作業要求「設計一個咖啡杯」。
  - _Human_：畫出 3 個草圖，都很像常見的馬克杯。
  - _AI_：5 分鐘內生成 50 個草圖。有以「融化冰塊」為造型的、有「懸浮磁力」的、有「生物有機體」風格的。
  - _收斂_：儘管 40 個不能用，但剩下的 10 個中，可能就有學生從未想過的創意起點。

### 4. 專題救星：解決「想得到但做不出」的技術落差 (Capstone Project Rescue)

在指導學生專題時，我們常遇到**「點子很棒，但做出來很醜」**的困境。AI 能填補這個「執行力鴻溝」：

- **痛點一：想做桌遊/卡牌，但整組沒人會畫畫**
  - _AI 解法_：使用 Midjourney 或 FLUX.1 生成統一畫風的卡牌插圖。
  - _教學重點_：指導學生如何設定 **Style Reference (風格參考)**，確保「騎士卡」和「怪獸卡」看起來是同一套遊戲，而不是從網路亂抓的圖庫大雜燴。
  - _價值_：學生能將時間花在**「遊戲機制設計」**與**「數值平衡」**，而不是被美術拖垮進度。
- **痛點二：想做 App/網站，但介面像 90 年代的老古董**
  - _AI 解法_：使用 Uizard 或 Galileo AI (生成 UI 的工具)，或用 Midjourney 生成 "Modern UI/UX Dashboard design"。
  - _教學重點_：讓 AI 生成配色方案 (Color Palette) 與版面配置 (Layout)，學生負責邏輯串接。這讓資工系學生的作品也能有設計系的水準。
- **痛點三：工業設計/建築草圖令人費解**
  - _AI 解法_：**ControlNet (Scribble Mode)**。
  - _教學重點_：學生只需畫出「歪歪扭扭的線稿」，AI 就能將其渲染成「質感完美的產品渲染圖」。這讓師生溝通聚焦在「造型邏輯」，而非「手繪技巧」。

<br>

## 五、倫理、法規與未來素養 (Ethics & Future)

### 1. 學術倫理與版權爭議

- **法律現況 (2025)**：
  - **台灣/美國**：純 AI 生成之圖片（無人類實質精神創作參與）**不受著作權保護**。
  - **歐盟**：採較嚴格規範，需揭露「此為 AI 生成」。
- **學術引用規範**：
  - 建議格式：_Image generated by Midjourney v6; Prompt: "An isometric view of a smart city..."; Date: 2026-02-02._
  - **不可**將 AI 圖宣稱為自己的手繪作品（這是學術欺詐）。

### 2. Deepfake 與媒體識讀

眼見不為憑的時代，如何教學生保護自己？

- **辨識 AI 圖的特徵 (Forensics)**：
  - _放大看細節_：瞳孔是否正圓？耳環是否對稱？背景文字是否是亂碼？手指關節是否合理？
  - _光影邏輯_：影子的方向是否與光源一致？
- **防詐騙教育**：接到兒女求救視訊時，請對方「轉頭」、「揮手遮臉」（目前的即時 Deepfake 在遮擋時容易穿幫），或建立「家庭通關密語」。

### 3. 結語：人機協作 (Human-AI Collaboration) 的未來

- **AI 不會取代老師，但「會用 AI 的老師」將會取代「拒絕使用 AI 的老師」。**
- **新時代的人才定義**：
  - 舊時代：技術精湛的工匠（畫得最像的人）。
  - AI 時代：眼界開闊的**指揮官/策展人**（最知道要畫什麼，並能指揮 AI 畫出來的人）。

## 系統需求分析與使用者分析

### 業務假設

#### 步驟一：每個成員完成一個自己的假設

#### 步驟二：每個成員分享自己的答案

#### 步驟三：彙整、組織、排定優先順序

| 業務假設                                           | 內容填入 |
| -------------------------------------------------- | -------- |
| 我認為客戶需要                                     | Text     |
| 這些需求能以這個方法解決                           | Text     |
| 我的第一個客戶是(或即將事)                         | Text     |
| 客戶最想從服務裡獲取的價值                         | Text     |
| 客戶還能獲取這些額外的好處                         | Text     |
| 通過這項方法獲取大多數的顧客                       | Text     |
| 獲利營收的方式                                     | Text     |
| 我的市場裡的主要競爭者                             | Text     |
| 我能打倒競爭對手的原因                             | Text     |
| 最大的產品風險                                     | Text     |
| 我們會透過這個方式解決問題                         | Text     |
| 當我們看到客戶產生什麼變化時，代表我們成功了       | Text     |
| 還有哪些其他假設一但被證明是錯誤，將會導致專案失敗 | Text     |

| 使用者假設                                 | 內容填入 |
| ------------------------------------------ | -------- |
| 使用者是誰                                 | Text     |
| 產品適用於使用者的工作或是生活中的哪些地方 | Text     |
| 產品解決了哪些問題                         | Text     |
| 產品的使用時機與方法                       | Text     |
| 產品的重要功能為何                         | Text     |
| 產品的樣貌與表現方式？                     | Text     |

### 建立使用者故事模擬

| 草圖、名稱、角色 | 影響行為因素   |
| ---------------- | -------------- |
| 需求、障礙、期望 | 使用者操作週期 |

| Amy 媽媽 40歲                                                                                | 已婚、有兩個小孩、關心教育、可支配收入 |
| -------------------------------------------------------------------------------------------- | -------------------------------------- |
| 需要了解小孩的在校學習情況、需要明確進行頻估、親師溝通、學校裡學過時的科技工具、幫助小孩學習 | 長期                                   |
