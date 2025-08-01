TEST-7-DMA I2C MASTER
===
I2C MASTER傳輸資料至I2C SLAVE
---
# 內容
- 開發板與開發板連接，使用I2C互相傳輸。
- 與TEST-5使用中斷方式不同，此練習使用DMA、I2C監聽方式進行傳輸、接收，也更接近實用。
---
## 描述
- 練習STM32如何使用I2C MASTER並與I2C SLAVE連接，互相通訊。
- MCU傳送write-read-command(含4 byte data)給SALVE接收。
- 開發板有一顆button，按下button，則觸發MCU I2C傳輸資料給SLAVE。
- 此範例為MASTER，按下BUTTON後傳輸資料給SLAVE，收到4 byte data的SLAVE會回傳資料給MASTER端。
- 於MCU debug模式確認是否有接收到data。
---