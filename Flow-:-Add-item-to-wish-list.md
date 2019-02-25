#  แผนภาพการทำงานในการเพิ่มรายการ Wish list 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/FLOW-Add%20item%20to%20wishlist.png)

**Detailed Actions**

***
* Action go to app

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get all cosmetics      | GET/cosmetics | cosmetic |
| get user information      | GET/user | user |
| get category      | GET/category | category |

***
* Action click Wishlist

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get user wishlist      | GET/user/wishlist | wishlist |


***
* Action click add button

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
|show form |- |- |


***
* Action click add button

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |:-------------| -------------|-----|-----|
| save user wishlist      | POST/user/wishlist | wishlist |


***



## ขั้นตอนการทำงาน
1. กดที่รายการ Wish list
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Add01.PNG)

2. กดปุ่มเพิ่มเครื่องสำอาง (Add cosmetic)
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Add02.PNG)

3. กรอกรายละเอียด จากนั้นกดปุ่ม Add
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Add03.PNG)