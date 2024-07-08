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

## เริ่มการทำ aggregation pipeline อย่างง่าย

โดย Pipeline แรกที่เราจะทำนั้นคือ Pipeline `$lookup` ซึ่งเป็นการ join ข้อมูลจาก Collection อื่น ๆ มาแสดงผล ในที่นี้เราจะ join ข้อมูลของ User มาแสดงผลใน Order โดยใช้ Field user ใน Order และ \_id ใน User

Pipeline ทั้งหมดของ Mongodb ที่ใช้งานได้ สามารถดูได้ที่ (Aggregate Pipeline Official Reference)[https://www.mongodb.com/docs/manual/reference/operator/aggregation-pipeline/]

1. เข้าไปใน ไฟล์ `order.routes.js` ในโฟลเดอร์ `routes` และเพิ่ม Pipeline เข้าไป โดยสร้างเป็นตัวแปรใหม่ขึ้นมาด้านบนของไฟล์

```js
const pipeline = [
  {
    $lookup: {
      from: 'users',
      localField: 'user',
      foreignField: '_id',
      as: 'user',
    },
  },
]
```

ที่ใช้อยู่นั้นคือ [Pipeline Lookup](https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/#mongodb-pipeline-pipe.-lookup) ซึ่งจะเป็น Lookup แบบง่าย มันจะมีการกำหนดอยู่ว่า forms คือ Collection ที่เราจะ join มา และ localField คือ Field ของ Collection ที่เราจะ join มา และ foreignField คือ Field ของ Collection ที่เราจะ join มา และ as คือ Field ที่จะเก็บข้อมูลที่ join มา โดยชื่อ collections ใน form จะต้องเป็นพหูพจน์เสมอ (เติม s หรือ es)

2. ทำการเพิ่ม Pipeline ที่เราสร้างขึ้นมาในการ Query ข้อมูล แทนที่เราจะใช้ `Order.find().populate('user')` และเปลี่ยนเป็นการใช้ `Order.aggregate(pipeline)` ลองรันแล้วดูผลลัพธ์ที่ได้

```js
router.get('/', async (req, res) => {
  try {
    const orders = await Order.aggregate(pipeline)
    return res.json(orders)
  } catch (error) {
    return res.status(500).json({ error: error.message })
  }
})
```

![image](https://github.com/IARC-Programing/mystarter-react/assets/32357242/060a82f0-bb57-4ea3-af25-0d59a1afb0bc)


3. เราจะเห็นว่าข้อมูลของ User ถูก join มาแล้ว แต่ข้อมูลของ User ถูกเก็บไว้ใน Array ทำให้เราต้องเข้าไปเลือกข้อมูลใน Array อีกที ซึ่งเราจะทำการแก้ไข Pipeline ให้เป็นแบบนี้

```js
const pipeline = [
  {
    $lookup: {
      from: 'users',
      localField: 'user',
      foreignField: '_id',
      as: 'user',
    },
  },
  {
    $set: {
      user: { $arrayElemAt: ['$user', 0] },
    },
  },
]
```

สำหรับการ set มีความหมายตามตัว คือ เราจะ set ค่าของ user ให้เป็นค่าของ user ใน Array ที่เรา join มา โดยใช้ `$arrayElemAt` ซึ่งเป็นการเลือกข้อมูลใน Array โดยใช้ Index ของ Array นั้น ๆ ในที่นี้เราใช้ 0 คือ Index แรก และเราจะได้ผลลัพธ์ที่ดีขึ้น

4. เพื่อให้ได้ข้อมูลอยู่ใน Rows เหมือนเดิม เราจะปรับการ Return ออกเป็น

```js
router.get('/', async (req, res) => {
  try {
    const orders = await Order.aggregate(pipeline)
    return res.json({ rows: orders })
  } catch (error) {
    return res.status(500).json({ error: error.message })
  }
})
```

จะเห็นว่าเราก็จะสามารถ Lookup ข้อมูลในเบื้องต้นได้แล้ว
