# 🚗 STM32 Ultrasonik Park Sensörü

**STM32F103C8T6 + HC-SR04 + SSD1306 OLED + Buzzer** kullanılarak basit bir **park/mesafe uyarı sistemi** geliştirildi.  
Sistem HC-SR04 ile mesafeyi ölçer, OLED ekranda **“Mesafe: X cm”** bilgisini gösterir ve **buzzer ile** yaklaşma uyarısı verir.

---

## 🛠 Donanım

| Bileşen | Açıklama |
|--------|----------|
| STM32F103C8T6 | Gömülü kontrolcü |
| HC-SR04 | Ultrasonik mesafe sensörü |
| SSD1306 OLED (I2C, 128x64) | Mesafe bilgisini gösterir |
| Buzzer | Yaklaşma uyarısı (sesli) |
| Jumper Kablolar | Bağlantılar |

---

## 🔌 Pin Bağlantıları

| STM32 Pin | Bağlı Bileşen | Açıklama |
|-----------|---------------|----------|
| **PB1**   | HC-SR04 **TRIG** | Tetik çıkışı |
| **PB2**   | HC-SR04 **ECHO** | Geri dönüş (3.3V seviyesine dikkat) |
| **PB6**   | OLED **SCL** | I2C Clock |
| **PB7**   | OLED **SDA** | I2C Data |
| **PA11**  | **Buzzer** | Uyarı çıkışı |
| **GND**   | Tüm devre | **Ortak toprak şart** ✅ |

> **Not (Önemli):** Birçok HC-SR04 modülünde **ECHO pini 5V** seviyesindedir. STM32F1 girişleri **3.3V toleranslıdır**. ECHO hattına **10k–4.7k** gibi basit bir **direnç bölücü** koyman önerilir.

---

## 🧠 Çalışma Mantığı

1. TRIG’e kısa tetik verilir, ECHO süresi ölçülerek **cm** cinsinden mesafe hesaplanır.
2. OLED ekranda **yalnızca** `Mesafe: X cm` gösterilir (ekranda uyarı metni yoktur).
3. Uzaklık azaldıkça **buzzer uyarı frekansı artar** (tamamen sesli uyarı).

### Uyarı Eşikleri

| Mesafe (cm) | OLED Gösterim | Buzzer Tepkisi | Açıklama |
|-------------|----------------|----------------|----------|
| **≥ 35**    | `Mesafe: X cm` | 🔇 **Sessiz**  | Güvenli |
| **< 35**    | `Mesafe: X cm` | 🟡 **Yavaş**   | Yaklaşılıyor |
| **< 25**    | `Mesafe: X cm` | 🟠 **Orta**    | Dikkat artmalı |
| **< 15**    | `Mesafe: X cm` | 🔴 **Hızlı/Sürekli** | Kritik |

> Eşikler: **15 / 25 / 35 cm** (kolayca değiştirilebilir)

---

## 📸 / 🎥 Çalışma Gösterimi

- **Video** (https://github.com/Percosh/stm32-parking-assist-system/releases/download/v1.0/stm32-parking-assist-system.mp4):

---

## 💻 Kod Parçası (Ana Döngü – Özet)

> OLED’de **sadece mesafe yazısı** var; uyarı metni gösterilmez. Uyarılar **yalnızca buzzer ile** verilir.
```c
while (1)
  {
	  distance = Read_Distance();

	  	  ssd1306_Fill(Black);
	      ssd1306_SetCursor(0, 0);
	      ssd1306_WriteString("Mesafe:", Font_11x18, White);

	      char buffer[16];
	      sprintf(buffer, "%lu cm", distance);
	      ssd1306_SetCursor(0, 25);
	      ssd1306_WriteString(buffer, Font_11x18, White);

	      ssd1306_UpdateScreen();
	      HAL_Delay(200);

	      if(distance < 15)
	      {
	          HAL_GPIO_WritePin(BUZZER_GPIO_Port, BUZZER_Pin, GPIO_PIN_SET);
	      }
	      else if(distance < 25)
	      {
	          HAL_GPIO_WritePin(BUZZER_GPIO_Port, BUZZER_Pin, GPIO_PIN_SET);
	          HAL_Delay(100);
	          HAL_GPIO_WritePin(BUZZER_GPIO_Port, BUZZER_Pin, GPIO_PIN_RESET);
	          HAL_Delay(100);
	      }
	      else if(distance < 35)
	      {
	          HAL_GPIO_WritePin(BUZZER_GPIO_Port, BUZZER_Pin, GPIO_PIN_SET);
	          HAL_Delay(300);
	          HAL_GPIO_WritePin(BUZZER_GPIO_Port, BUZZER_Pin, GPIO_PIN_RESET);
	          HAL_Delay(300);
	      }
	      else
	      {
	          HAL_GPIO_WritePin(BUZZER_GPIO_Port, BUZZER_Pin, GPIO_PIN_RESET);
	      }

 }
