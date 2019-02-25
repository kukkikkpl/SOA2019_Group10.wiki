![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/FLOW-Edit%20cosmetic.png)

**Detailed Actions**

***
* Action go to app
  * Input ： อีเมลและรหัสผ่านของผู้ใช้งาน
  * Output ： รายการเครื่องสำอางทั้งหมด, ประเภทของเครื่องสำอางทั้งหมด


| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get all cosmetics      | GET /cosmetics | cosmetic | รายการเครื่องสำอางทั้งหมด | ไม่พบข้อมูล |
| get user information      | GET /user | user | ข้อมูลผู้ใช้งาน | โปรดลองใหม่อีกครั้ง |
| get category      | GET /category | category | ประเภทเครื่องสำอางทั้งหมด | ไม่พบข้อมูล |

***
* Action click "inventory"
  *Input ： ข้อมูลผู้ใช้งาน
  *Output ：รายการเครื่องสำอางของผู้ใช้, ประเภทของเครื่องสำอางทั้งหมด


| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get user cosmetic      | GET /user/cosmetic | user | รายการเครื่องสำอางของผู้ใช้ | แสดงข้อความว่าไม่พบรายการเครื่องสำอาง |
| get category      | GET /category | category | ประเภทเครื่องสำอางทั้งหมด | ไม่พบข้อมูล |


***
* Action click cosmetic image
  *Input ： ข้อมูลเครื่องสำอางที่ผู้ใช้เลือก
  *Output ：แบบฟอร์มและข้อมูลเครื่องสำอางที่ผู้ใช้เลือก


| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
|show cosmetic information |GET /user/cosmetic |user | แบบฟอร์มและข้อมูลเครื่องสำอางที่ผู้ใช้เลือก | แสดงข้อความไม่พบข้อมูลแสดงข้อมูลเครื่องสำอางที่ผู้ใช้เลือก |


***
* Action click "edit" button
  *Input ： ข้อมูลเครื่องสำอางที่ผู้ใช้กรอก ได้แก่ ชื่อเครื่องสำอาง รูปภาพ ประเภทเครื่องสำอาง วันที่ซื้อ ราคาที่ซื้อ วันเปิดใช้ วันหมดอายุ
  *Output ：รายการเครื่องสำอางของผู้ใช้ที่มีการแก้ไขข้อมูลแล้ว


| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| update selected cosmetic      | PUT /user/cosmetic | user | รายการเครื่องสำอางของผู้ใช้ | แสดงข้อความว่าไม่พบรายการเครื่องสำอาง |


***
1.เลือกที่ Tab Inventory 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Add01.PNG)
2.เลือกเครื่องสำอางที่ต้องแก้ใขข้อมูล
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Edit01.PNG)
3.แก้ขบข้อมูลตามต้องการหลังจากนั้นกดปุ่ม Edit
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Edit02.PNG)
 