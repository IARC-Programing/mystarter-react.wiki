เราจะนำรถเข็น หรือ Cart ในโปรเจกต์สมมติที่เราสร้างขึ้น สร้างขึ้นเป็น Order ที่จะเก็บไว้บน Database

## สร้าง Model และ CRUD ของ Order

1. สร้าง Model ของ Order โดยมีลิสต์ของ Product และปริมาณเหมือนใน Cart ในกิจกรรมที่แล้ว โดยเข้าไปใน Backend/src/models แล้วสร้างเป็น Order.js โดยสร้างโมเดลที่ประกอบไปด้วย 
- date เก็บวันที่สั่งซื้อ มี Type เป็น Date
- products เป็น Array ของ Object มีส่วนประกอบเป็น product ที่เก็บ product id และ quantity ที่เก็บจำนวน รูปร่างจะเป็น
 ```js
   products: [
      {
        product: { type: mongoose.Types.ObjectId, ref: 'Product' },
        quantity: Number,
      },
    ],
 ```
<details>
<summary>เฉลย</summary>

```js
const mongoose = require('mongoose');

const Order = new mongoose.Schema(
  {
    date: Date,
    products: [
      {
        product: { type: mongoose.Types.ObjectId, ref: 'Product' },
        quantity: Number,
      },
    ],
  },
  {
    timestamps: true,
  },
);


module.exports = mongoose.model('Order',Order);

```
</details>

2. สร้าง routes สำหรับ order โดยสร้างในโฟลเดอร์ routes โดยเป็น routes ทั้วไป คล้ายๆ กับ routes ตัวอื่นๆ

<details>
   <summary>เฉลย</summary>

```js
const express = require('express');
const Order = require('../models/Order');

const router = express.Router();

router.get('/', async (req, res) => {
  try {
    const results = await Order.find({});
    res.status(200).json({ rows: results });
  } catch (error) {
    res.status(404).json({ err: error });
  }
});
router.get('/:id', async (req, res) => {
  try {
    const result = await Order.findById(req.params.id);
    res.status(200).json(result);
  } catch (error) {
    res.status(404).json({ err: error });
  }
});
router.put('/:id', async (req, res) => {
  try {
    await Order.findByIdAndUpdate(req.params.id, {
      $set: req.body,
    });
    res.json({ success: true });
  } catch (error) {
    res.status(400).json({ err: error });
  }
});
router.post('/', async (req, res) => {
  try {
    const newValue = new Order(req.body);
    await newValue.save({});
    res.json(newValue);
  } catch (error) {
    res.status(401).json({ err: error });
  }
});
router.delete('/:id', async (req, res) => {
  try {
    await Order.findByIdAndDelete(req?.params.id);
    res.status(204).send({ success: true });
  } catch (error) {
    res.status(400).json({ err: error });
  }
});

module.exports = router;

```
</details>

3. Import เข้าไปในไฟล์ index.js แล้วเขียน routes โยงไปที่ order 
```js
router.use('/order', orderRouter);
```
4. ทดสอบการเรียน API อาจผ่านทาง Postman หรือ อื่นๆ ว่า API สามารถทำงานได้ถูกต้อง

## การสร้าง Order จาก Frontend
ในหน้าของ Frontend ทำการสร้างปุ่มสำหรับการสร้าง Order จากสินค้าใน Cart

1. สร้างปุ่ม ซื้อสินค้า ขึ้นมา จากนั้นเมื่อกดปุ่ม สร้างฟังก์ชันสำหรับการโยน Payload ไปยัง Backend
ในส่วนของฟังก์ชันก่อน Return
```jsx
  const handlePurchase = () => {}
```
ในส่วนของ UI
```jsx
  <Button onClick={() => handlePurchase()}>สั่งซื้อ</Button>
```
2. เขียน Function `handlePurchase` เพื่อส่งข้อมูลผ่าน POST API ไปยัง Backend