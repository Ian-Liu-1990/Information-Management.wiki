###### 軟體
* **應用軟體**:針對**特定需求**所設計的軟體，協助使用者**特定任務**。

#### 應用程式架構
1. **Fat Client**(Rich Client)

   本地端應用程式，"優點"執行程式時可完全使用本地端所有硬體資源，豐富的使用者操作介面，互動性高，介面容易開發反應時間快。
<br>"缺點"大量部署困難，跨平台與異動更新不易。

2. **Thin Client**

   **僅**包含**使用者介面(User Interface)與基本驗證程式**，主要程式都放置於遠端伺服器。
<br>"優點"不需要安裝與佈署，俱備跨平台，異動與更新快速管理容易，執行環境不受客戶端硬體等級影響。
<br>"缺點"早期因為使用者介面框架不多，使用者介面開發受限內容不豐富。網路硬體線路不穩定或涵蓋範圍小，受限網路斷線不穩定等因素而無法正常作業
<br>但隨著網路基礎設施普及且進步，各式框架如百花齊放，這些缺點將不復存在

3. Smart Client

   除了包含Thin Client的架構和優點，還可以充分利用"網路"，"用戶端硬體資源"和"Web Service存取各種資源"。
   
   1. **使用區域端資源**:可以使用語音辨識，網路攝影機，條碼讀卡機，RFID讀卡機等硬體資源。
   2. **擴充能力高**:可用Web Service溝通，不僅能維護程式，也能持續部署與更新服務。
   3. **用戶端設備適用性高**:使用Smart Client架構開發的軟體，使用資料交換語言透過網路瀏覽器存取並交換異質系統資料的能力。
   4. **離線運作能力**:在離線時維持運作，並在連線時自動更新本地運算結果。
   5. **智慧型佈署與更新**:透過HTTP下載與部署應用軟體，撰寫部署腳本不在需要逐台安裝。

#### 資訊系統與應用
* 系統 : 具有同一個目標共同運作元件，所聚集而成的裝置或組合。

    一個完整的系統包含輸出，輸入，處理，回饋，控制
* 資訊科技 : 與電腦相關的科技，構成資訊系統的重要元件。

#### 主要資訊系統(詳表格，不在贅述)
* 作業層級
    1. 交易處理系統(Transaction Processing System, TPS)/資料處理系統(Data Processing System, DPS)
* 管理層級
    1. 決策支援系統(Decision Support System, DSS) 
    2. 群體決策支援系統(Group Support System, GDSS)
    3. 管理資訊系統(Management Information System, MIS)
    4. 企業資源規劃(Enterprise Resume Planning. ERP)  
* 策略層級(Strategic Level System)
    1. 自建系統(End User Computing System )
    2. 專家系統(ExpertSystem, ES)
    3. 策略資訊系統(Strategic Information System)
    4. 高階主管系統(Executive Information System)
