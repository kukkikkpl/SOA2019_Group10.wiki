
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/FLOW-Add%20cosmetic.png)
**Detailed Actions**

***
* Action go to app

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------|-----|-----|-----|
| get all cosmetics      | GET /cosmetics | cosmetic | รายการเครื่องสำอางทั้งหมด | - |
| get user information      | GET /user/:id | user | ข้อมูลผู้ใช้งาน  | - |
| get category      | GET /category | category | ประเภทเครื่องสำอางทั้งหมด | - |

***
* Action click inventory

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------|-----|-----|-----|
| get user cosmetics      | GET /user/:id/cosmetic | cosmetic | รายการเครื่องสำอางของผู้ใช้ | แสดงข้อความว่าไม่พบรายการเครื่องสำอาง |
| get category      | GET /category | category | ประเภทเครื่องสำอางทั้งหมด | - |


***
* Action click add cosmetic

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------|-----|-----|-----|
|- |- |- |-|-|


***
* Action click add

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