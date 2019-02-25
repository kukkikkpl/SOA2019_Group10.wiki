![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/FLOW-Edit%20cosmetic.png)

**Detailed Actions**

***
* Action go to app

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get all cosmetics      | GET /cosmetics | cosmetic |
| get user information      | GET /user | user |
| get category      | GET /category | category |

***
* Action click "inventory"

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| get user cosmetic      | GET /user/cosmetic | user |
| get category      | GET /category | category |


***
* Action click cosmetic image

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
|show cosmetic information |GET /user/cosmetic |user |


***
* Action click "edit" button

| Event         | Endpoint      | Service  |  Response (Success) | Response (Fail) |
| ------------- |-------------| -------------|-----|-----|
| update selected cosmetic      | PUT /user/cosmetic | user |


***
1.เลือกที่ Tab Inventory 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Add01.PNG)
2.เลือกเครื่องสำอางที่ต้องแก้ใขข้อมูล
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Edit01.PNG)
3.แก้ขบข้อมูลตามต้องการหลังจากนั้นกดปุ่ม Edit
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Edit02.PNG)
 