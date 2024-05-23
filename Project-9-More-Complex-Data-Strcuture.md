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
```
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


module.exports = mongoose.model('Order');

```

</details>

2. 