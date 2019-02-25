![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Statements/FLOW-Search.png)

**Detailed Actions**

***
* Action go to app
  * Input ： อีเมลและรหัสผ่านของผู้ใช้งาน
  * Output ： รายการเครื่องสำอางทั้งหมด, ประเภทของเครื่องสำอางทั้งหมด

| Event      | Endpoint        | Service  |Response (Success)|Response (Fail)|
| ------------- | ------------- |-----|-----|-----|
| Get cosmetic    | GET/cosmetics | cosmetics  |รายการเครื่องสำอางทั้งหมด|	ไม่พบข้อมูล|
| Get category | GET/category | category |ประเภทเครื่องสำอางทั้งหมด|ไม่พบข้อมูล|

***
* Action click Statement
  * Input ： -
  * Output ：รายการเครื่องสำอางทั้งหมดตาม tag

| Event      | Endpoint        | Service  |Response (Success)|Response (Fail)|
| ------------- | ------------- |-----|-----|-----|
| Get search result | GET/cosmetic/search | search |รายการเครื่องสำอางของผู้ใช้ค้นหา|แสดงข้อมูลว่าไม่พบข้อมูลเครื่องสำอางที่ค้นหา|










1.ใส่หมวดหมู่ลงในช่วงค้าหา หรือ ชื่อสินค้า
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/SearchByTag/Search01.PNG)
2.หลังจากนั้นกด Enter
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/SearchByTag/Search02.PNG)