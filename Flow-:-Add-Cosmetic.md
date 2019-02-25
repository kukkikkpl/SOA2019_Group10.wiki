
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/FLOW-Add%20cosmetic.png)
**Detailed Actions**

***
* Action go to app
  * Input ： อีเมลและรหัสผ่านของผู้ใช้งาน
  * Output ： รายการเครื่องสำอางทั้งหมด, ประเภทของเครื่องสำอางทั้งหมด

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------|-----|-----|-----|
| get all cosmetics      | GET /cosmetics | cosmetic | รายการเครื่องสำอางทั้งหมด | ไม่พบข้อมูล |
| get user information      | GET /user/:id | user | ข้อมูลผู้ใช้งาน  | โปรดลองใหม่อีกครั้ง |
| get category      | GET /category | category | ประเภทเครื่องสำอางทั้งหมด | ไม่พบข้อมูล |

***
* Action click inventory
  * Input ： ข้อมูลผู้ใช้งาน
  * Output ：รายการเครื่องสำอางของผู้ใช้, ประเภทของเครื่องสำอางทั้งหมด

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------|-----|-----|-----|
| get user cosmetics      | GET /user/:id/cosmetic | cosmetic | รายการเครื่องสำอางของผู้ใช้ | แสดงข้อความว่าไม่พบรายการเครื่องสำอาง |
| get category      | GET /category | category | ประเภทเครื่องสำอางทั้งหมด | ไม่พบข้อมูล |


***
* Action click add cosmetic
  * Input ： -
  * Output ：แบบฟอร์มเครื่องสำอาง

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------|-----|-----|-----|
|- |- |- |-|-|


***
* Action click add
  * Input ： ข้อมูลเครื่องสำอางที่ผู้ใช้กรอก ได้แก่ ชื่อเครื่องสำอาง รูปภาพ ประเภทเครื่องสำอาง วันที่ซื้อ ราคาที่ซื้อ วันเปิดใช้ วันหมดอายุ
  * Output ：รายการเครื่องสำอางของผู้ใช้ที่มีการเพิ่มข้อมูลแล้ว

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------|-----|-----|-----|
| save user cosmetic      | POST /user/:id/cosmetic/information | cosmetic | รายการเครื่องสำอางของผู้ใช้ที่เพิ่มรายการแล้ว | แสดงข้อความว่าไม่สำเร็จ |


***


1.เลือกที่ Tab Inventory
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Add01.PNG)
2.กดปุ่ม Add Cosmetic 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Add02.PNG)
3.กรอกรายละเอียดของเครื่องสำอาง และรูป 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Add03.PNG)
4.หลังจากนั้นกดปุ่ม Add