#  แผนภาพการทำงานในการเพิ่มรายการ Wish list 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/FLOW-Add%20item%20to%20wishlist.png)

**Detailed Actions**

***
* Action go to app
  * Input ： อีเมลและรหัสผ่านของผู้ใช้งาน
  * Output ： รายการเครื่องสำอางทั้งหมด, ประเภทของเครื่องสำอางทั้งหมด


| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get all cosmetics      | GET/cosmetics | cosmetic |แสดงเครื่องสำอางทั้งหมด | แสดงข้อความโปรดลองอีกครั้ง |
| get user information      | GET/user | user |แสดงข้อมูลผู้ใช้ | แสดงข้อความโปรดลองอีกครั้ง |
| get category      | GET/category | category |แสดง category | แสดงข้อความโปรดลองอีกครั้ง |

***
* Action click Wishlist
  * Input ： ข้อมูลผู้ใช้งาน
  * Output ：รายการเครื่องสำอางที่ผู้ใช้ต้องการซื้อ, ประเภทของเครื่องสำอางทั้งหมด


| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get user wishlist      | GET/user/wishlist | wishlist |แสดงรายการ wishlist ของผู้ใช้ | แสดงข้อความโปรดลองอีกครั้ง |


***
* Action click add button
  * Input ： -
  * Output ：แบบฟอร์มและข้อมูลเครื่องสำอางที่ผู้ใช้เลือก


| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
|show form |- |- |- | - |


***
* Action click add button
  * Input ： ข้อมูลเครื่องสำอางที่ผู้ใช้เลือก
  * Output ：รายการเครื่องสำอางที่ผู้ใช้ต้องการซื้อที่มีการเพิ่มรายการที่ต้องการแล้ว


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