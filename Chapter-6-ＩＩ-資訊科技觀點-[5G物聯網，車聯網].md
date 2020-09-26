## 物聯網
##  low power wide area network (LPWAN)
* 定義: 低電量需求、低位元率，長距離通訊的無線網路，
* 目的: 建立一個**私有的無線感測網路**，但也可以是一個第三方提供的服務或基礎設施，這使感測器的擁有者可以直接部屬感測器，而不必投資經費於閘道器的建設。

## 窄頻物聯網(Narrow Band Internet of Things,NB-IoT)
* 定義: 3GPP組織依據不同裝置的需求，發展出低功耗、低成本、廣域覆蓋及大量終端設備連結等特性的窄頻物聯網通訊協定，現有的4G基地台升級韌體版本即可支援NB-IoT/LTE-M，藉此達到全台信號覆蓋。**適合在少量封包傳輸設備、非即時的資料傳輸應用。**

## Long Term Evolution-Massive Machine Type Communication, LTE-M
* 定義: Cat-M1因可維持基站交握，對**即時性資料傳遞與中量封包傳輸**，更可**適用在移動物件追蹤**等特色產品。

## 5G 與務聯網
### Message Queuing Telemetry Transport, MQTT 低頻寬
* 定義: 基於TCP，為大量計算能力有限，工作帶寬有限、網絡環境不可靠的傳感器或控制器而設計的協議。

### Constrained Application Protocol, CoAP , 資源受限環境
* 定義 :基於UDP，支持REST(表述性狀態傳遞)架構風格LowPAN協議棧中的應用程式層協議，它適用於在資源受限的通訊的IP網路。

### Advanced Message Queuing Protocol, AMQP, 互通性
* 定義: 物聯網應用層中，主要適用於移動手持功能與後台資料中心的通訊和分析

* IPv6, Web3.0

## 車聯網 [IEEE 802.11p](https://zh.wikipedia.org/wiki/IEEE_802.11p)
1. [Dedicated Short Range Communication短距無線通訊技術DSRC](https://www.artc.org.tw/chinese/03_service/03_02detail.aspx?pid=13371)
    * 定義 : 基於IEEE 802.11p(Wi-Fi)開發

2. [Cellular V2X蜂窩車聯網技術C-V2X](https://www.moea.gov.tw/MNS/doit/industrytech/IndustryTech.aspx?menu_id=13545&it_id=287)
    * 定義 : 基於4G/LTE/5G通訊技術開發，聯網能力強大且覆蓋率廣，相容於現行4G及未來的5G設施，但發展時間較短，通訊標準尚在制定階段，且現階無商業化產品。

* DSRC和C-V2X皆可在5.9GHz的**Intelligent Transportation System, ITS頻譜上運行**

| - | **Dedicated Short Range Communication** | **Cellular Vehicle-to-Everything** |
|:-----:|:-----:|:-----:|
|優勢: | 1. 標準技術成熟 <br>2. 歐美均有產品 | 1. 相容4G(LTE) <br>2. 頻寬大 <br>3. 同步性佳，傳輸距離遠|
|劣勢: | 1. 不相容4G基地台<br>2. RoadSide Unit需要額外架設本地基地台| 1. 發展時間短，各類通訊標轉尚在制定階段<br>2. 市場經驗不足，無明確市場方向|

## 車聯網應用
1. **Vehicle to Network, V2N** : 使用者裝置與**服務實體以5G或4G-LTE_A無線網路**互相溝通，利用RSU有連網功能，將相關**已註冊行車資訊傳輸核心網路儲存在後台應用伺服器**，**遠端診斷車況並提供即時維修保養建議通知，降低車輛功能失效減少車禍發生，提供即時維修地點提升車商服務品質**

2. **Vehicle to Pedestrian, V2P** : 車輛與行人間進行週期性的傳送V2P通訊訊息，**提供視覺死角，碰撞風險評估，行人穿越的預防措施和弱勢行人告警**

3. **Vehicle to Infrastructure,V2I**: 讓使用者行車裝置與**路間裝置作為點對點網路中的通訊節點互相傳送應用層資訊**。
    * **RSU(Roadside Unit)路側單元**: **週期性的廣播交通壅塞與危險事故，轉彎道前的限速，坡度，路況。地下道的積水深，車輛限高等等**。作為**使用者駕駛的危險和警示**

4. **Vehicle to Vehicle, V2V** : 以**週期性的廣播為主要通訊方式**，讓車輛與車輛之間可直接可以即時互傳訊息了解彼此動態來避免碰撞發生。<br>若**受限於距離也可以使用V2I的RSU**進行支援。週期性的廣播包括**車位置和方向，行車速度和加速度**，給臨間車輛
