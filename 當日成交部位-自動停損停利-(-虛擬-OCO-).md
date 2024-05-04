# 前言
在股市裡頭，動作要快！但更重要的是要準！在這篇文章中，我們示範用富邦新一代 API，搭配 Python 來做一個自動抓單的小工具。當你的股票交易成交後，這個程式就會自動幫你把訂單加進監控名單，幫你看著止盈止損。只要碰到設定的價格，程式馬上替你下單，確保你賺的不跑掉，賠的及時止損。這種操作有點像是常見的「自動停損停利單」，一旦一邊成交了，另一邊就不會再執行。不管你是股市老手還是新手，跟著這教程一起來玩看看，讓你的投資更有智慧，操作更得心應手！<br><br>

> **Disclaimer: 本文僅供教學與參考之用，實務交易應自行評估並承擔相關風險**

<br>

# 範例程式
完整的範例程式碼在此: https://github.com/phenomenoner/FubonNeo_examples/tree/main/monitor_and_oco_stop
<br>

# 主程式流程控制
在這個部分，我們將深入探討主程式的運作流程，這是整個自動系統的核心。我們將了解程式如何透過不斷地監控和更新，來處理即時交易。
<br>

## 程式初始化
首先，程式會從 .env 檔案加載環境變數，設定用戶ID、交易密碼和憑證密碼，這些是登入交易系統所必需的資訊。<>br
```python
load_dotenv()
ID = os.getenv("ID")
PWDTrade = os.getenv("PWDTrade")
PWDCert = os.getenv("PWDCert")
```
接著，程式初始化一些必要的變數，包括用來記錄已成交訂單的 order_tracker 和一個 threading_lock，用於在多線程操作中保持數據同步。
```python
is_connected = False
login()  # 登入
order_tracker = {}
threading_lock = threading.Lock()
```
login() 是我們自定義的登入函數，於稍後說明。[login 函數解說](#login-函數) 
<br>

另外，其中 order_tracker 就是我們的監控列表，預設為字典 (dictionary) 形式，裡面的 item 之後會長這樣:<br>
```python
成交單流水號 (key) -> [成交單物件(FilledData), True/False] (value)
```
(value) 是一個 `list`, 裡面有成交單物件，還有後面 `True` 或 `False` 用以表示是否相對應的停利、停損已經觸發。<br>

若尚未觸發則為 `False`, 程式須繼續監控; 否則程式不再監控。<br>

關於成交物件，可參考富邦新一代 API 說明網站: https://www.fbs.com.tw/TradeAPI/docs/trading/library/python/EnumMatrix#filleddata <br>

## 主循環
程式的主要邏輯在一個持續運行的 while 循環中。這個循環會確保只在盤中時間運行，預設為9AM到1:25PM。
```python
while datetime.time(9, 0, 0, 0) <= datetime.datetime.now().time() < datetime.time(13, 25, 0, 0):
```

## 監控和處理成交訂單
在每次循環中，程式首先檢查是否仍然連接到交易系統。如果連接中斷，程式將嘗試重新登入。<br>

```python
if not is_connected:
    print("重新連線")
    login()
```

然後，程式會查詢當天的成交訂單記錄。如果查詢失敗，程式會檢查是否因為連線問題而失敗，並根據情況作出反應。<br>

```python
response = sdk.stock.filled_history(target_account, datetime.datetime.now().strftime("%Y%m%d"))
if not response.is_success:
    if "connection" in response.message or "login" in response.message:
        is_connected = False
        continue
```

對於每個新的成交訂單，程式會檢查該訂單是否符合條件（例如，是否是買單且未被加入監控名單）。符合條件的訂單會被添加到監控名單中。<br>

```python
for order in response.data:
    if float(order.filled_qty) >= 1000 and order.order_type == OrderType.Stock and order.buy_sell == BSAction.Buy and order.filled_no not in order_tracker:
        with threading_lock:
            order_tracker[order.filled_no] = [order, False]
            is_update = True
```

我們分別來解說 if 條件中 3 個檢查的項目：
1. `float(order.filled_qty) >= 1000`: 成交股數 > 1000 股，也就是這是整股的成交單
2. `order.order_type == OrderType.Stock`: OrderType.Stock 表示為現股交易
3. `order.buy_sell == BSAction.Buy`: BSAction.Buy 表示為買單，因為這裡我們只考慮現股買進部位的停利停損，因此可定義買單成交為新部位

## 多線程監控和下單
程式使用多線程來監控市場價格並在條件符合時自動下單。每個線程 (thread) 對應一個需要監控的訂單。
```python
threads = []
with threading_lock:
    for key, value in order_tracker.items():
        if not value[1]:
            thread = threading.Thread(target=trader, args=(key, value[0]))
            threads.append(thread)
            thread.start()
            time.sleep(0.1)
for t in threads:
    t.join()
```
這段程式碼將需要監控的成交單傳給 trader 函數，確保了每個成交訂單都被即時監控和處理，並通過多線程技術提高了效率。<br>

稍後我們會專門講解 trader 函數內容。[trader 函數解說](#trader-函數) 
<br>

## 顯示狀態更新
如果監控內容有更新的話，印出監控表單內容，方便人工觀察確認。
```python
if is_update:
            active_orders = [key for key, value in order_tracker.items() if not value[1]]
            complete_orders = [key for key, value in order_tracker.items() if value[1]]
            print(datetime.datetime.now().time())
            print(f"監控中成交流水號 (筆數: {len(active_orders)}): {active_orders}")
            print(f"已下停損停利單之對應成交流水號 (筆數: {len(complete_orders)}): {complete_orders}")
            print("\n")
```
因為 trader 函數掌控是否進行下單的邏輯，所以 `is_update` 這個小旗標會在 trader 函數中置換，若 `is_update` 為 `True` 則我們就列出相應列表。
<br>

# login 函數
這個 login 函數是整個自動交易系統的門戶。它負責建立和維護與富邦新一代API 的連線，確保交易活動能夠順利進行。以下將逐步解析這個函數的主要部分。
<br>

## 函數開頭的全域變數
首先，函數定義了使用的全域變數，這些變數對整個程式來說是通用的部分：
```python
global sdk, target_account, restStock, ID, PWDTrade, PWDCert, order_tracker, threading_lock, is_connected
```
這些變數包括了 SDK 實例 (instance)、目標交易帳號、股票市場數據接口、用戶ID與密碼等，這樣設定是為了在不同的函數間共享和管理這些重要的狀態資料。
<br>

## 建立 SDK 實例 (instance) 和登入
函數中首先創建了一個 FubonSDK 的實例，並使用環境變數中的 ID 和密碼進行登入：
```python
sdk = FubonSDK()
accounts = sdk.login(f"{ID}", f"{PWDTrade}", f"./{ID}.pfx", f"{PWDCert}")
target_account = accounts.data[0]  # 預設選用第一個可用帳號
```
使用 `sdk.login` 登入成功後，將回傳一個可用帳號的列表，我們範例中使用第一個可用帳號做為指定帳號 `target_account`。
<br>

## 建立行情連線
成功登入後，程式會初始化即時行情的連線，以便獲取和監控即時股票市場數據：
```python
sdk.init_realtime()
restStock = sdk.marketdata.rest_client.stock
```

## 連線狀態更新與錯誤處理
我們使用 `try ... excpt ...` 結構來執行以上步驟:<br>
```python
try:
    # ...
except Exception as e:
    print(f"login error {e}")
    time.sleep(5)
    login()  # 重新嘗試登入
```
這個錯誤處理機制保證了即使在遇到問題時，程式也能嘗試恢復連線，保證交易系統的穩定運行。
<br>

# trader 函數
這個 trader 函數是自動交易系統的重要部分。它負責檢查股票價格，並在條件符合時下達停利或停損訂單。這個函數的設計是為了模仿 OCO（One Cancels the Other）訂單。以下將逐步解析這個函數的主要部分。<br>

## 全域變數
如同 login 函數，這邊定義了使用的全域變數，這些變數在不同函數間共享和管理重要的狀態信息：<br>
```python
global sdk, target_account, restStock, ID, PWDTrade, PWDCert, order_tracker, threading_lock, is_connected, is_update
```

## 檢查股票價格
接著，函數使用富邦新一代API所提供的行情功能，嘗試取得該股票的最新價格資訊，並根據成交價計算停利和停損的價格。<br>

在這個範例中，我們統一使用進場價的上下 3% 做為停損停利，實務應用上也可以用帶入參數的方式指定。<br>
```python
try:
    ticker = restStock.intraday.ticker(symbol=filled_details.stock_no)
    quote = restStock.intraday.quote(symbol=filled_details.stock_no)

    filled_price = float(filled_details.filled_price)
    filled_qty = int(filled_details.filled_qty)
    last_price = float(quote["lastPrice"])
    limit_up_price = float(ticker["limitUpPrice"])
    limit_down_price = float(ticker["limitDownPrice"])

    stop_gain_price = min(limit_up_price, round(filled_price * 1.03))
    stop_loss_price = max(limit_down_price, round(filled_price * 0.97))
```
<br>
這邊我們用 `stop_gain_price` 與 `stop_loss_price` 代表停損停利價格，因為統一使用 3%，所以有可能會超過當日漲跌停價，所以我們另外抓取漲跌停價做相應處理。<br>

例如 `min(limit_up_price, round(filled_price * 1.03))` 則表示如果我們計算的 3% 上漲價格超過當日漲停價，則使用漲停價做為停利價格。<br>

## 錯誤處理
如果在檢查股票價格的過程中發生任何異常（例如數據格式錯誤），程式將捕獲這些異常並嘗試重新取得價格資訊：<br>
```python
except (ValueError, TypeError) as e:
    print(f"trader error: {e}")

    if retry_count > 3:
        print(f"Retrieve stock information failed, stock {filled_details.stock_no}, " +
              f"filled_no {filled_details.filled_no}, too many retries, abort")
        return
    else:
        return trader(filled_no, filled_details, retry_count=retry_count + 1)
```
<br>
這個錯誤處理機制確保了在多次重試失敗後，程式能夠適當終止嘗試，避免陷入無限重試的情況。<br>

## 判斷和發送委託單
接下來，程式判斷當前價格是否觸及了停利或停損的條件，如果是，則下達市價單以賣出股票：<br>
```python
if (last_price >= stop_gain_price) or (last_price <= stop_loss_price):
    new_order = Order(
        buy_sell=BSAction.Sell,
        symbol=filled_details.stock_no,
        price=None,
        quantity=filled_qty,
        market_type=MarketType.Common,
        price_type=PriceType.Market,  # 市價單
        time_in_force=TimeInForce.ROD,
        order_type=OrderType.Stock,
    )
    response = sdk.stock.place_order(target_account, new_order)
```
<br>

## 更新訂單監控列表
成功下單後，程式更新監控列表，並標記該筆資料為已更新：<br>
```python
if response.is_success and ((response.data.status == 10) or (response.data.status == 50)):
    with threading_lock:
        order_tracker[filled_no] = [order_tracker[filled_no][0], True]
        is_update = True
```
<br>
如果下單失敗，程式會檢查是否因為連線問題，並根據情況作出相應處理：<br>

```python
elif (response.message is not None) and \
        (("connection" in response.message) or ("login" in response.message)):
    with threading_lock:
        is_connected = False
    return
else:
    print(f"{filled_details.stock_no} 下單失敗, information:")
    if not response.is_success:
        print(response.message)
    else:
        print(response.data)
```
<br>
這個部分的程式碼確保了程式能夠處理各種不同的下單情況，並在需要時進行重連和錯誤報告。<br>

結合這些元素，trader 函數負責自動交易系統中最核心的功能，確保在適當的時候下達合適的訂單，達到模擬 OCO 訂單的效果。<br>

# 結語
在這篇教學中，我們示範了如何運用 Python 和富邦新一代 API 來實現自動交易的策略。透過這個範例，我們示範了如何監控已成交的訂單，並在達到設定的停利或停損價位時，自動下達相應的市價單來關閉部位。這個流程有效模仿了常見的 OCO 訂單，確保了交易者能夠保護利潤並控制損失。

透過這篇文章教學，希望不論你是交易老手還是初學者，都能幫助你體驗到自動化交易的便利與高效。希望這個教程能激發你對自動交易的興趣，並幫助你在未來的交易中獲得更好的成果。

如果你想要進一步優化這個程式，還可以加入更多的風險控制措施、優化監控條件，或者擴展到更多的交易策略。總而言之，自動交易的世界充滿了無限的可能性，期待你能在這條路上持續探索，開創自己的交易策略！

祝大家交易順利，投資獲利！