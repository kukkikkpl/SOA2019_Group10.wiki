# แผนภาพการทำงานในการลบรายการ wish list 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/FLOW-Delete%20item%20from%20wishlist.png)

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
* Action click cosmetic image

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
|show cosmetic information |GET/user/wishlist/cosmetic |cosmetic |


***
* Action click delete button

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |:-------------| -------------|-----|-----|
| delete selected cosmetic      | DELETE/user/wishlist/cosmetic | cosmetic |


***

## ขั้นตอนการทำงาน
1. กดที่รายการ Wish list 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Add01.PNG)

2. กดที่รายการเครื่องสำอางที่ต้องการลบออก
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Delete01.PNG)

2. กดปุ่ม Delete เพื่อลบรายการดังกล่าว
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Wishlist/Delete02.PNG)