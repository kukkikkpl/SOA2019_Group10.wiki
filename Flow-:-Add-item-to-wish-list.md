#  แผนภาพการทำงานในการเพิ่มรายการ Wish list 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/FLOW-Add%20item%20to%20wishlist.png)

**Detailed Actions**

***
* Action go to app

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get all cosmetics      | GET/cosmetics | cosmetic |แสดงเครื่องสำอางทั้งหมด | แสดงข้อความโปรดลองอีกครั้ง |
| get user information      | GET/user | user |แสดงข้อมูลผู้ใช้ | แสดงข้อความโปรดลองอีกครั้ง |
| get category      | GET/category | category |แสดง category | แสดงข้อความโปรดลองอีกครั้ง |

***
* Action click Wishlist

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get user wishlist      | GET/user/wishlist | wishlist |แสดงรายการ wishlist ของผู้ใช้ | แสดงข้อความโปรดลองอีกครั้ง |


***
* Action click add button

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
|show form |- |- |- | - |


***
* Action click add button

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |:-------------| -------------|-----|-----|
| save user wishlist      | POST/user/wishlist | wishlist |แสดงรายการ wishlist ของผู้ใช้ | แสดงข้อความโปรดลองอีกครั้ง |


***



## ขั้นตอนการทำงาน
1. กดที่รายการ Wish list
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Add01.PNG)

2. กดปุ่มเพิ่มเครื่องสำอาง (Add cosmetic)
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Add02.PNG)

3. กรอกรายละเอียด จากนั้นกดปุ่ม Add
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Add03.PNG)