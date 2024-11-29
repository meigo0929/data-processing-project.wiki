### 1. 資料清洗
* 處理缺失值：
  * 去除或填補 CustomerID 等欄位的缺失值。
* 移除異常值：
  * 移除數量 (Quantity) 為負數或價格 (UnitPrice) 為負的交易。
* 處理重複數據：
  * 檢查並移除完全相同的重複記錄。
### 格式化日期欄位：
* 將 InvoiceDate 轉換為標準的 datetime 格式，便於時間序列分析。
### 2. 資料轉換與特徵工程
* 新增欄位：
  * `TotalPrice = Quantity * UnitPrice`：計算每筆交易的總銷售額。
  * `Month`、`Day`或 `Weekday`欄位：從 `InvoiceDate`中提取交易月份、日期或星期。
* 聚合數據：
  * 根據 CustomerID 聚合每個客戶的購買總額、購買次數等。
  * 根據 StockCode 或 Description 聚合產品的銷售量與收入。
* 建立標籤：
  * 基於交易歷史為客戶打標籤，例如 "高價值客戶" 或 "低活躍客戶"。
### 3. 計算關鍵績效指標 (KPIs)
* 總銷售額：
```python
total_sales = data['TotalPrice'].sum()
```
* 客戶轉換率： 計算活躍客戶數量占比：
```python
conversion_rate = len(data['CustomerID'].dropna().unique()) / total_visitors
```
* 每月銷售額趨勢： 使用群組聚合查看每月銷售額變化：
```python
monthly_sales = data.groupby(data['InvoiceDate'].dt.to_period('M'))['TotalPrice'].sum()
```
* 退貨率： 計算負數 Quantity 占總交易的比例。
4. 分類與分群
* 客戶分群 (Clustering)： 使用 RFM 分析（Recency, Frequency, Monetary）來分類客戶：
  * Recency：最近一次購買距離現在的時間。
  * Frequency：購買次數。
  * Monetary：購買金額總和。
* 產品分類： 使用 Description 和銷售數據，分群產品類型。
* 預測模型： 構建基於 CustomerID 的購買行為預測，例如：是否會再次購買。