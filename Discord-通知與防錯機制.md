# 📡 遠端監控：Discord Webhook 即時通知系統

由於 LINE Notify 於 2025 年正式停止服務，本專案遷移至 **Discord Webhook** 架構。此系統確保獵人在離開電腦期間，仍能透過手機即時掌握「出貨」狀況。

---

### 1. 系統運作流程

1.  **觸發 (Trigger)**：OpenCV 判定 `Score < 95.5`（發現色違）。
2.  **存檔 (Local Save)**：系統立即截取當前影格並儲存為 `.png`，作為數位存證。
3.  **封裝 (Payload)**：將嘗試次數 (Count)、判定分數 (Score) 與圖片路徑封裝成 JSON 格式。
4.  **傳送 (POST)**：透過 Python `requests` 庫將資料推送至 Discord 伺服器。
5.  **推播 (Push)**：Discord App 觸發手機震動與大圖預覽通知。

---

### 2. Python 實作代碼

為了確保在長達數千小時的掛機過程中不因網路波動導致程式崩潰，實作中加入了異常處理機制：

```python
import requests

def send_discord_shiny(count, score, image_path):
    webhook_url = "YOUR_DISCORD_WEBHOOK_URL"
    
    # 使用 Markdown 語法加強通知視覺效果
    # 加入 @everyone 確保穿透手機的「非緊急通知」過濾
    message = f"@everyone **【🎊 發現色違！】**\n> 嘗試次數：第 `{count}` 次\n> 判定分數：`{score:.2f}`\n> 狀態：系統已物理煞車，請回家收成！"
    
    payload = {"content": message}
    
    try:
        with open(image_path, "rb") as f:
            files = {"file": (image_path, f, "image/png")}
            r = requests.post(webhook_url, data=payload, files=files)
            if r.status_code in [200, 204]:
                print(f"Success: Discord notification sent (Count: {count})")
            else:
                print(f"Failed: HTTP {r.status_code}")
    except Exception as e:
        print(f"Error: {str(e)}")