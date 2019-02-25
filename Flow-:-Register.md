![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Risgister/FLOW-Register.png)

**Detailed Actions**

***
* Action go to app
  * Input ： -
  * Output ： รายการเครื่องสำอางทั้งหมด, ประเภทของเครื่องสำอางทั้งหมด

| Event         | Endpoint      | Service  |response (success) |response (fail) |
| ------------- |-------------| -------------|-----|-----|
| get all cosmetics      | GET /cosmetics | cosmetic |รายการเครื่องสำอางทั้งหมด|	ไม่พบข้อมูล|
| get category      | GET /category | category |ประเภทเครื่องสำอางทั้งหมด|	ไม่พบข้อมูล|

***
* Action click "register"
  * Input ： -
  * Output ： รายการเครื่องสำอางทั้งหมด, ประเภทของเครื่องสำอางทั้งหมด

| Event         | Endpoint      | Service  |response (success) |response (fail) |
| ------------- |-------------| -------------|-----|-----|
| show form      | - | - |- | - |


***
* Action click "register" button

| Event         | Endpoint      | Service  |response (success) |response (fail) |
| ------------- |-------------| -------------|-----|-----|
|save user |POST /user/：id |user |ข้อมูลผู้ใช้งาน|โปรดลองใหม่อีกครั้ง|
| show form      | - | - |-|-|


***
* Action click "login" button

| Event         | Endpoint      | Service  |response (success) |response (fail) |
| ------------- |-------------| -------------|-----|-----|
| get user information      | GET /user/:id | user |ข้อมูลผู้ใช้งาน|แสดงข้อความว่าไม่พบผู้ใช้งานนี้ในระบบ|

1. กดที่ปุ่ม Register
![Register01](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Risgister/01.PNG)
2. กรอกข้อมูลให้ควบถ้วน
![Register02](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Risgister/02.PNG)
3. หลังจากนั้นกดปุ่ม Register