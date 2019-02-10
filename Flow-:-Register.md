![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Risgister/FLOW-Register.png)

**Detailed Actions**

***
* Action go to app

| Event         | Endpoint      | Service  |
| ------------- |-------------| -------------|
| get all cosmetics      | GET /cosmetics | cosmetic |
| get category      | GET /category | category |

***
* Action click "register"

| Event         | Endpoint      | Service  |
| ------------- |-------------| -------------|
| show form      | - | - |


***
* Action click "register" button

| Event         | Endpoint      | Service  |
| ------------- |-------------| -------------|
|save user |POST /user |user |
| show form      | - | - |


***
* Action click "login" button

| Event         | Endpoint      | Service  |
| ------------- |-------------| -------------|
| get user information      | GET /user | user |

1. กดที่ปุ่ม Register
![Register01](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Risgister/01.PNG)
2. กรอกข้อมูลให้ควบถ้วน
![Register02](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Risgister/02.PNG)
3. หลังจากนั้นกดปุ่ม Register