![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Statements/FLOW-View%20statement.png)
**Detailed Actions**

***
* Action go to app
  * Input ： อีเมลและรหัสผ่านของผู้ใช้งาน
  * Output ： รายการเครื่องสำอางทั้งหมด, ประเภทของเครื่องสำอางทั้งหมด


| Event      | Endpoint        | Service  | response (success) | response (fail) |
| ------------- | ------------- |-----|-----|-----|
| Get cosmetic    | GET/cosmetics | cosmetics  | แสดงรายการเครื่องสำอางทั้งหมด| ไม่พบข้อมูล |
| Get user     | GET/user/:id | user  | ข้อมูลผู้ใช้งาน| โปรดลองใหม่อีกครั้ง |
| Get category | GET/category | category | ประเภทเครื่องสำอางทั้งหมด| ไม่พบข้อมูล |

***
* Action click Statement
  * Input ： -
  * Output ：ข้อมูลต่างของเครื่องสำอาค์ ชื่อเครื่องสำอาง รูปภาพ ประเภทเครื่องสำอาง วันที่ซื้อ ราคาที่ซื้อ วันเปิดใช้ วันหมดอายุ


| Event      | Endpoint        | Service  | response (success) | response (fail) |
| ------------- | ------------- |-----|-----|-----|
| Get user Statement | GET/user/:id/statement | statement |แสดงข้อมูลรายการเครื่องสำอางที่บันทึกไว้ |แสดงข้อความว่าไม่พบรายการเครื่องสำอางที่บันทึกไว้ |

1. เลือกดูรายการค่าใช้จ่าย (Statement)
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Statements/Statement01.PNG)
2. แสดงรายการค่าใช้จ่ายที่ได้บันทึกไว้
![](https://github.com/kukkikkpl/SOA2019_Group10/blob/master/Flow/Statements/Statement02.PNG)