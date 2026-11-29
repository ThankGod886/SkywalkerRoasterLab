# SkywalkerRoasterLab
Ⅰ<br>
這是我設計的韌體程式，讓 Skywalker Roaster 能夠使用USB線連接到 Artisan 和 無線藍芽連接到HiBean。它使用 ESP32 S3 N16R8 作為控制器。<br>
This is the firmware I designed, enabling the Skywalker Roaster to connect to Artisan via USB and to HiBean via Bluetooth. It utilizes an ESP32 S3 N16R8 as the controller.<br>
![image](https://github.com/ThankGod886/SkywalkerRoasterLab/blob/main/esp32s3devkitc1.jpg)<br>
ⅠⅠ<br>
![image](https://github.com/ThankGod886/SkywalkerRoasterLab/blob/main/Artisan_Ble_Bride_Mode.jpg)<br>
ⅠⅠⅠ<br>
Develop a Modbus device using an Arduino Uno or Nano and a MAX6675 (KType) or MAX31865 (RTD). Connect it to a computer via USB to add a second temperature probe to the Skywalker. In Artisan, simply add an extra device to use it. The original ESP32 S3 controller can run simultaneously without any changes.
![image](https://github.com/ThankGod886/SkywalkerRoasterLab/blob/main/modbusmax6675_1.jpg)
![image](https://github.com/ThankGod886/SkywalkerRoasterLab/blob/main/modbusmax6675_2.jpg)

韌體採非商業用途授權：允許免費使用；但禁止用於營利、販售或商業行為，除非獲得授權。
The firmware is licensed for non-commercial use: free use is permitted, but use for profit, sale, or commercial activities is prohibited unless authorized.

版免責聲明
【重要安全警告與免責聲明】
本韌體（以下簡稱「本軟體」）係以「現狀（AS IS）」免費提供，不附帶任何明示或暗示之保證，包括但不限於適銷性、特定用途適用性及無侵權之保證。
1. 物理與火災風險警告
咖啡烘焙涉及高溫運作、易燃物質（如銀皮、咖啡豆油脂）以及高功率加熱元件。使用或修改本軟體控制烘豆機硬體具有潛在風險，包括但不限於設備損壞、電氣故障、火災、財產損失或人身傷害（含燙傷或死亡）。
2. 開發者免責條款
在任何情況下，本軟體之開發者、貢獻者或版權所有者，均不對因下載、安裝、修改或使用本軟體所直接或間接導致之任何損害負責。此免責範圍涵蓋硬體燒毀、烘焙失敗（咖啡豆碳化或損毀）、營業中斷、財產損失或人身安全事故，即便開發者已被告知可能發生此類損害亦同。
3. 硬體安全與人工監督義務
• 獨立硬體保護：本軟體不應作為烘豆機唯一的溫度控制或安全保護機制。使用者必須確保硬體具備獨立的實體安全裝置（如機械式溫度保險絲 Thermal Fuse、過熱斷電開關、緊急停止按鈕等）。
• 嚴禁無人看管：烘豆機運作期間，使用者必須全程在場並保持高度警覺，嚴禁在無人看管的情況下執行自動烘焙程式。
4. 自行承擔風險與保固失效
刷寫第三方或自製韌體可能會導致原廠硬體保固失效，並可能違反當地電氣安全法規。使用者在下載、編譯或將本軟體燒錄至設備前，即表示已充分理解上述風險，並同意自行承擔所有法律與安全責任。

Disclaimer & Safety Warning
This firmware (hereinafter referred to as the "Software") is provided free of charge on an "AS IS" basis, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement.
1. Physical and Fire Hazard Warning
Coffee roasting involves high temperatures, combustible materials (such as chaff and coffee oils), and high-power heating elements. Operating or modifying hardware using this Software carries inherent risks, including but not limited to equipment failure, electrical malfunction, fire, property damage, or personal injury (including burns or death).
2. Limitation of Liability
In no event shall the authors, contributors, or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the Software or the use or other dealings in the Software. This includes, without limitation, hardware damage, ruined coffee batches, loss of profits, property damage, or bodily injury, even if advised of the possibility of such damages.
3. Hardware Safety & Mandatory Supervision
• Independent Hardware Protection: This Software must NOT be relied upon as the sole temperature control or safety mechanism. Users must ensure that the roasting hardware is equipped with independent, physical fail-safes (e.g., thermal fuses, high-limit cutoff switches, emergency stop buttons).
• Never Leave Unattended: Coffee roasting requires constant human supervision. Never leave a roaster operating unattended while running this Software.
4. Assumption of Risk & Warranty Voidance
Flashing custom or third-party firmware may void your manufacturer's warranty and may not comply with local electrical safety regulations. By downloading, compiling, or flashing this Software onto your device, you acknowledge that you have read and understood these risks and agree to assume full responsibility for all outcomes.
