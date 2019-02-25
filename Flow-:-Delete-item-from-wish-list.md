# แผนภาพการทำงานในการลบรายการ wish list 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/FLOW-Delete%20item%20from%20wishlist.png)

**Detailed Actions**

***
* Action go to app

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get all cosmetics      | GET/cosmetics | cosmetic | รายการเครื่องสำอางทั้งหมด | ไม่พบข้อมูล |
| get user information      | GET/user | user | ข้อมูลผู้ใช้งาน  | โปรดลองใหม่อีกครั้ง |
| get category      | GET/category | category | ประเภทเครื่องสำอางทั้งหมด | ไม่พบข้อมูล |

***
* Action click Wishlist

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get user wishlist      | GET/user/wishlist | wishlist | แสดงรายการเครื่องสำอาง wishlist | ไม่พบเครื่องสำรอง |


***
* Action click cosmetic image

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
|show cosmetic information |GET/user/wishlist/cosmetic |cosmetic | แสดงข้อมูลของเครื่องสำอาง | โปรดลองใหม่อีกครั้ง |


***
* Action click delete button

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |:-------------| -------------|-----|-----|
| delete selected cosmetic      | DELETE/user/wishlist/cosmetic | cosmetic | ลบเรียบร้อยแล้ว | โปรดลองใหม่อีกครั้ง | 


***

## ขั้นตอนการทำงาน
1. กดที่รายการ Wish list 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Add01.PNG)

2. กดที่รายการเครื่องสำอางที่ต้องการลบออก
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Delete01.PNG)

2. กดปุ่ม Delete เพื่อลบรายการดังกล่าว
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Delete02.PNG)