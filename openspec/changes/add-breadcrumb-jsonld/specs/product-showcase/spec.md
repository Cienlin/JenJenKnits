## MODIFIED Requirements

### Requirement: 結構化資料

系統 SHALL 以 JSON-LD 提供搜尋引擎可讀的結構化資料。

#### Scenario: 商品頁

- **WHEN** 搜尋引擎讀取商品詳細頁
- **THEN** 頁面包含 Product 資料：名稱、描述、所有商品照片的絕對網址、品牌、分類；有價格時另含以新台幣計價的 Offer 與該頁網址
- **AND** 頁面包含商品頁（ItemPage）資料：該頁網址、主要內容為這件商品、作者為品牌、更新日期與頁尾顯示的相同
- **AND** 頁面包含麵包屑（BreadcrumbList）資料，依序為「作品」（作品列表 `/products` 的絕對網址）、這件商品（商品名稱與該頁的絕對網址），網址都與各頁的 canonical 相同；不論商品有沒有分類，都是這兩層；商品頁資料標示這份麵包屑屬於該頁

#### Scenario: 首頁

- **WHEN** 搜尋引擎讀取首頁
- **THEN** 頁面包含品牌資料，類型同時標為組織（Organization）與網路商店（OnlineStore）：名稱「Jen織小舖」、別名「JH Craft Studio」、網址、標誌；已設定 Instagram 時列為品牌的社群帳號，並列為以繁體中文服務的客服聯絡窗口
- **AND** 頁面包含網站（WebSite）資料：名稱「Jen織小舖」、別名「JH Craft Studio」、網址為首頁的絕對網址，並標示網站的發行者是同一個品牌
- **AND** 頁面包含首頁的頁面（WebPage）資料：首頁網址、屬於上述網站、作者為品牌、更新日期與頁尾顯示的相同

#### Scenario: 未設定 Instagram

- **WHEN** 搜尋引擎讀取首頁，且網站沒有設定 Instagram 帳號
- **THEN** 品牌資料不包含社群帳號與聯絡窗口欄位（不輸出空值）

#### Scenario: 首頁常見問題

- **WHEN** 搜尋引擎讀取首頁，且首頁顯示常見問題章節
- **THEN** 首頁的頁面資料同時是常見問題（FAQPage），列出與頁面上相同的每一題題目與答案，文字與順序都和頁面上看得到的一致

#### Scenario: 沒有常見問題

- **WHEN** 搜尋引擎讀取首頁，且網站沒有任何常見問題
- **THEN** 頁面不包含常見問題（FAQPage）資料
