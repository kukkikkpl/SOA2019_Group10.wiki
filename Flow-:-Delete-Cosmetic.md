![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/FLOW-Delete%20cosmetic.png)

**Detailed Actions**

***
* Action go to app

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get all cosmetics      | GET/cosmetics | cosmetic | รายการเครื่องสำอางทั้งหมด | ไม่พบข้อมูล |
| get user information      | GET/user | user | ข้อมูลผู้ใช้งาน  | โปรดลองใหม่อีกครั้ง |
| get category      | GET/category | category | ประเภทเครื่องสำอางทั้งหมด | ไม่พบข้อมูล |

***
* Action click inventory

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get user cosmetics      | GET/user/cosmetic | cosmetic | รายการเครื่องสำอางของผู้ใช้ | แสดงข้อความว่าไม่พบรายการเครื่องสำอาง |
| get category      | GET/category | category | ประเภทเครื่องสำอางทั้งหมด | ไม่พบข้อมูล |


***
* Action click cosmetic image

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
|show cosmetic information |GET/user/cosmetic |cosmetic | แสดงข้อมูลของเครื่องสำอาง | โปรดลองใหม่อีกครั้ง |


***
* Action delete button

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |:-------------| -------------|-----|-----|
| delete selected cosmetic      | DELETE/user/cosmetic | cosmetic | ลบเรียบร้อยแล้ว | โปรดลองใหม่อีกครั้ง | 


***


1.เลือกที่ Tab Inventory 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Add01.PNG)
2.เลือกเครื่องสำอางที่ต้องการลบ
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Delete01.PNG)
3.หลังจากนั้นกดปุ่มลบ
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Delete02.PNG)