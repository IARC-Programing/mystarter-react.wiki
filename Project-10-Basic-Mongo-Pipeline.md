บางส่วนของบทความนี้ใช้ AI GitHub Copitlot ช่วยเขียน

จากเดิมที่เรามีการทำ Routes ของ Order และ Product อยู่แล้ว ในโปรเจกต์ที่ 9 โดยเวลาที่เราเรียกใช้ Product ใน Order เราจะใช้การ join ข้อมูล ด้วยการใช้ populate ของ mongoose แต่ในโปรเจกต์นี้เราจะใช้การทำ join ข้อมูลด้วยการใช้ aggregation pipeline ของ MongoDB แทน การ Populate ก็สามารถทำได้ แต่การใช้ aggregation pipeline จะช่วยให้เราสามารถทำการ join ข้อมูลได้หลากหลายมากขึ้น จัดการข้อมูลได้หลากหลายรูปแบบมากขึ้น และในโค้ดส่วนใหญ่ของศูนย์วิจัยจะเป็นการใช้ aggregation pipeline ในการจัดการข้อมูลเป็นหลัก

การใช้ aggregation เป็นหลักการพื้นฐานของ mongodb เลย ในขณะที่เรื่องของ populate ในส่วนของ mongodb ไม่ได้มีในส่วนนี้ แต่เป็นการใช้งานผ่าน mongoose ซึ่งเป็น ORM Library ของ mongodb อีกที การเรียนรู้การใช้ aggregation pipeline จะทำให้เราเข้าใจการทำงานของ mongodb ได้มากขึ้น

# ทดลองการทำ aggregation pipeline ใน MongoDB

เราจะเริ่มจาก Pipeline ที่มีการใช้งานแบบง่ายๆ ก่อน ด้วยการ Lookup หรือ join ข้อมูลจาก Collection อื่น ๆ มาแสดงผล แบบธรรมดา ไม่มี Array

## การเตรียมโปรแกรม

1. เราจะเพิ่ม Field ของ ผู้สร้าง Order ใน Order โดยลิงค์มาจาก User โดยใช้ Field ชื่อ user ใน Order เราจะไปเพิ่มในโมเดลของ Order

```js
const mongoose = require('mongoose')

const Order = new mongoose.Schema(
  {
    date: Date,
    products: [
      {
        product: { type: mongoose.Types.ObjectId, ref: 'Product' },
        quantity: Number,
      },
    ],
    user: { type: mongoose.Types.ObjectId, ref: 'User' },
  },
  {
    timestamps: true,
  }
)

module.exports = mongoose.model('Order', Order)
```

2. ทำการแก้ไข Order หรือ สร้าง Order ใหม่ให้มี user ด้วย (จะทำบน UI ให้สมจริงก็ได้ แต่ในบทความนี้เราจะใช้ Postman ในการทดสอบ)

Order เดิม
![Order เดิม](https://github.com/IARC-Programing/mystarter-react/assets/32357242/dd9d5d02-b97b-457f-a8d2-f1086eefb6ec)

ทำการแก้ไข
![image](https://github.com/IARC-Programing/mystarter-react/assets/32357242/17ba3d9f-7d07-4f69-b78a-ce48d610176d)

ได้ออเดอร์ที่มี User อยู่ด้วย
![image](https://github.com/IARC-Programing/mystarter-react/assets/32357242/29f36eac-ee72-4399-9123-87bfc837498d)


