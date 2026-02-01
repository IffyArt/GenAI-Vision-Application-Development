# AI 應用與開發 圖像生成與應用

<style>
    img {
        width: 100%;
        height: auto;
    }
</style>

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

---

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

> **[🖼️ ]**
> ![1-2-1-ControlNet](assets/images/1-2-1-ControlNet.jpeg)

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

<video src="./assets/videos/1-3-1-Industry.mp4" controls width="100%"></video>

---

## 二、觀念建立與工具掃盲 (AI Literacy)

### 1. 為什麼大學老師需要關注圖像生成？

- **讀圖時代的競爭力**：現在的學生習慣「滑 Instagram/TikTok」，圖像資訊的吸收效率遠高於純文字。高品質圖像能抓住學生眼球。
- **跨領域的通用性**：
  - **醫學/生物**：生成不存在的病變示意圖、微觀細胞結構（無版權問題）。
  - **歷史/社會**：重現「宋朝夜市」的繁華景象，或將歷史人物「復活」進行對話。
  - **物理/數學**：將「多維空間」、「量子糾纏」等抽象概念具象化。

### 2. 工具比拼：三大主流平台解析

身為業界人員，我們這樣挑工具：

| 工具名稱                      | 特色                                          | 業界定位                                | 推薦學術場景                                                                 |
| :---------------------------- | :-------------------------------------------- | :-------------------------------------- | :--------------------------------------------------------------------------- |
| **Midjourney**                | 藝術性最強，光影構圖極佳，操作在 Discord 上。 | 創意發想、高品質海報、氛圍圖。          | 製作簡報背景、封面、沒有特定構圖要求的美圖。                                 |
| **Stable Diffusion / FLUX.1** | 開源、免費(本地跑)、**可控性最高**。          | 遊戲資產製作、精準控制、訓練專屬 LoRA。 | 資工/設計系首選。**FLUX.1** 為目前最強開源模型，手指與文字生成能力大幅提升。 |
| **DALL-E 3 (ChatGPT)**        | 語意理解最強，聽得懂人話。                    | 快速配圖、理解複雜邏輯的圖表。          | 老師備課首選，門檻最低。                                                     |
| **Napkin.ai**                 | 專注於 **商務/教學圖表** 生成。               | 簡報配圖、流程圖製作。                  | **極度推薦**：將文字直接轉為向量圖表 (SVG/PDF)，可編輯性極高。               |

> **[🖼️ 圖像說明 2]**
>
> - **內容**：四格比較圖：Midjourney (美圖)、FLUX.1 (精準手指/文字)、DALL-E 3 (邏輯圖)、Napkin.ai (向量資訊圖表)。
> - **標註**：工具沒有絕對好壞，只有適不適合場景。

### 3. 硬體門檻與部署策略 (Hardware & Deployment)

- **本地部署 (Local)**：隱私 100%，免費。需配備 NVIDIA 顯示卡，VRAM 建議 **12GB** 以上 (跑 SDXL/FLUX)。
- **雲端服務 (Cloud)**：付費訂閱 (Midjourney/ChatGPT)，買算力換時間，適合輕量使用者。

### 4. 現場關鍵字練習 (Prompting Practice)

- **基本公式**：`[主體 Subject]` + `[行為 Action]` + `[環境 Context]` + `[風格 Style]` + `[參數 Parameters]`
- **業界密技**：
  - 不要只說 "Best quality"，要說 "Canon R5, 85mm lens, cinematic lighting" (攝影語言)。
  - 善用否定詞 (Negative Prompt)：告訴 AI **不要**畫什麼 (例如：nsfw, distorted hands, text, blurry)。

---

## 三、教學賦能——打造高品質教材 (Content Creation)

### 1. 提示詞工程 (Prompt Engineering) 的學術版 (20 min)

- **Prompt 必備三元素**：
  1.  **媒介 (Medium)**：Oil painting, 3D render, Vector art, Polaroid photo.
  2.  **風格修飾詞 (Style Modifiers)**：_Lighting_ (Volumetric, Cinematic), _Artist_ (Studio Ghibli style, Van Gogh style), _Resolution_ (8k, unreal engine 5).
  3.  **負向提示 (Negative Prompt)**：Low quality, jpeg artifacts, blurry, text, watermark. (在 DALL-E 3 中通常不需要)
- **CoT 應用**：先讓 AI 扮演該領域專家（如：「你是一位資深建築師...」），再請它詳細描述畫面，最後才生成。

### 2. 資訊圖表與視覺化抽象概念

- **資訊圖表 (Infographics)**：
  - _Prompt 範例_："A minimal infographic vector art illustrating the water cycle, flat design, white background."
- **視覺化抽象概念**：
  - 如何畫出「焦慮」？
  - _Prompt 範例_："Abstract representation of anxiety, chaotic tangled lines, dark blue and grey heavy atmosphere, expressionism style."

> **[🖼️ 圖像說明 3]**
>
> - **內容**：左邊是教科書上枯燥的「水循環」文字描述；右邊是 AI 生成的現代扁平化設計圖表。
> - **標註**：視覺化帶來的認知降載。

### 3. 製作一致性的教學素材 (Consistency)

這是生成式 AI 的「聖杯」。業界解決方案如下：

- **Seed (種子碼)**：基礎鎖定。
- **IP-Adapter / Reference Only**：Stable Diffusion 的外掛技術，丟入一張圖片作為「參考」，讓 AI 模仿該圖的臉孔或構圖。
- **Gen_ID (DALL-E 3)**：在對話中保持角色 ID。
- **Character Sheet 技巧**：在 Prompt 中加上 `character sheet, three views, front view, side view, back view` 一次生成多角度。

### 4. 進階應用：用 AI 寫程式製作互動教材

- **Copilot/GPT-4 + Processing/P5.js**：
  - 老師不需要會寫 code。
  - 指令："幫我寫一個 HTML/JS 網頁，展示『重力加速度』的模擬，要有滑桿可以調整重力大小。"
  - **結果**：30秒內生成一個可互動的物理實驗網頁。

> **[🎥 動圖/實時演示]**
>
> - **內容**：螢幕錄影展示與 ChatGPT 對話，生成一段 Python/HTML 程式碼，並直接在瀏覽器運行的過程。

---

## 四、課程設計與學生引導 (Pedagogy)

### 1. 翻轉作業設計

- **從「產出」轉向「策展」**：
  - **作業範例**：「請生成 10 張 logo 草稿，並撰寫 500 字報告，分析哪一張最符合『環保科技』的品牌形象，並說明你如何修改 Prompt 來優化它。」
  - **評分標準**：不評分圖片美醜，評分「Prompt 的迭代邏輯」與「鑑賞分析的深度」。

### 2. 概念明確化 (Concept Clarification)

- 學生常常「詞不達意」。強迫學生寫 Prompt，其實是在訓練他們的**邏輯表達能力**與**觀察力**。如果不夠精確，圖片就會崩壞。

### 3.「多元化」發想 (Ideation)

- 利用 AI 的隨機性打破同溫層。
- _案例_：設計系學生常畫出類似風格的作品。強制要求學生用 AI 先生成 50 種極端不同的草圖（巴洛克風、賽博龐克風、極簡風），再從中汲取靈感。

---

## 五、倫理、法規與未來素養 (Ethics & Future)

### 1. 學術倫理與版權爭議

- **當前共識**：美派 (Fair Use) vs 歐派 (嚴格保護)。台灣目前傾向這是一個工具，但**AI 生成圖目前大多無著作權**（因為非人類創作）。
- **引用的規範**：如何在論文中標註圖片來源？(建議格式：Generated by [Tool Name], Prompts used: "...", Date)。

### 2. Deepfake 與媒體識讀

- 眼見不為憑。教會學生辨識 AI 圖的特徵（光影邏輯錯誤、紋理過度平滑、文字亂碼）。
- **防詐騙教育**：聲音與臉孔都能生成的時代，驗證資訊來源比相信感官更重要。

### 3. 結語：人機協作 (Human-AI Collaboration) 的未來

- AI 不會取代老師，但「**會用 AI 的老師**」將會取代「**拒絕使用 AI 的老師**」。
- 我們培養的不是「畫圖工人」，而是懂得指揮 AI 艦隊的「指揮官」。
