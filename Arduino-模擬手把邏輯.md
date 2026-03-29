# 🕹️ 單片機韌體：手把模擬與煞車控制

本頁面說明如何設定 Pro Micro 的開發環境，以及核心按鍵邏輯的實作方式。

---

### 1. 開發環境設定

1.  **安裝 Arduino IDE**：
    前往 [Arduino 官方網站](https://docs.arduino.cc/software/ide/) 下載並安裝最新版 IDE。
2.  **開發板支援**：
    * 選擇 `Arduino Leonardo` 或 `SparkFun Pro Micro`。
    * 核心晶片必須為 **ATmega32U4** 才能支援原生 USB HID (控制器模擬)。

---

### 2. 核心代碼實作 (.ino)

韌體邏輯採用 **「循環重刷 + 序列監聽」** 模式。當 Serial 接收到煞車訊號時，立即切斷所有輸出。

* **專案源碼**：[定點神獸代碼 (GitHub)](https://github.com/josh24311/pokemon_shinyHunt/blob/main/sketch_mar11a.ino)

#### 邏輯流程偽代碼：
```cpp
void loop() {
  // 1. 檢查是否有電腦傳來的煞車指令
  if (Serial1.available() > 0) {
    char signal = Serial1.read();
    if (signal == 'S') {
      while(1) {
        // 發現色違：進入死迴圈，點亮 LED 報警
        digitalWrite(LED_BUILTIN, HIGH);
      }
    }
  }

  // 2. 執行重刷動作 (L + R + Start + Select)
  performSoftReset();
  delay(WaitTime); // 等待開場動畫
}