![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/FLOW-Delete%20cosmetic.png)

**Detailed Actions**

***
* Action go to app

| Event         | Endpoint      | Service  |
| ------------- |-------------| -------------|
| get all cosmetics      | GET/cosmetics | cosmetic |
| get user information      | GET/user | user |
| get category      | GET/category | category |

***
* Action click inventory

| Event         | Endpoint      | Service  |
| ------------- |-------------| -------------|
| get user cosmetics      | GET/user/cosmetic | cosmetic |
| get category      | GET/category | category |


***
* Action click cosmetic image

| Event         | Endpoint      | Service  |
| ------------- |-------------| -------------|
|show cosmetic information |GET/user/cosmetic |cosmetic |


***
* Action delete button

| Event         | Endpoint      | Service  |
| ------------- |:-------------| -------------|
| delete selected cosmetic      | DELETE/user/cosmetic | cosmetic |


***


1.เลือกที่ Tab Inventory 
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Add01.PNG)
2.เลือกเครื่องสำอางที่ต้องการลบ
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Delete01.PNG)
3.หลังจากนั้นกดปุ่มลบ
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/AddSub/Delete02.PNG)