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

Volunteer Efforts & Legal Disclaimer 
This codebase and firmware are volunteer efforts provided "AS IS", without warranty of any kind, express or implied. Please understand that you are using this software entirely at your own risk. 
The developer assumes no legal liability or responsibility for any direct, indirect, special, incidental, or consequential damages (including but not limited to hardware damage, property damage, data loss, or personal injury) resulting from the use, inability to use, or modification of this firmware. 
You are welcome to log issues against this codebase. The developer may review and address them as personal time permits, but there is absolutely no obligation to provide technical support, bug fixes, or updates. 

志願開發與免責聲明 
本專案的程式碼與韌體均為志願性質的開發成果，並按「現狀（AS IS）」提供，不附帶任何明示或暗示的擔保。請理解，您必須完全自行承擔使用此軟體的風險。 
對於因使用、無法使用或修改本韌體所導致的任何直接、間接、特殊、附帶或衍生性損害（包括但不限於硬體損壞、財產損失、資料遺失或人身傷害），開發者概不承擔任何法律責任。 
歡迎您在本專案中提交 Issue。開發者會在個人時間允許的情況下查看並處理，但不承擔任何提供技術支援、修復 Bug 或更新的義務。
