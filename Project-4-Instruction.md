- ทดลองสร้าง Express Backend โดยไม่ต้องยังเชื่อมต่อกับ Database
- ทดลองสร้าง API ที่มี GET/POST/PUT/DELETE แล้วลงทดสอบด้วย API Caller ไม่ว่าจะเป็น Postman, Insomnia, Swagger,etc.
- ลอง Follow จากบทความนี้ [สร้าง RESTful API ด้วย Express — Express 101](https://medium.com/@aofleejay/%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%87-restful-api-%E0%B8%94%E0%B9%89%E0%B8%A7%E0%B8%A2-express-express-101-ee37cc4952b4)
- ติดตั้ง Mongo DB Community Server ในเครื่อง มันจะมาพร้อม MongoDB Compass และอาจจะลง Studio3T เป็นหนึ่ง GUI Tools ที่ช่วยได้
- ลองทำ Backend Express ของเราให้เชื่อมต่อกับ MongoDB ได่้ โดยใช้ Mongoose ซึ่งเป็น ORM ตัวหนึ่งที่นิยมใน Node.js
- เปลี่ยนจากการ Fetch ข้อมูลบน JSON หรือเชื่อมต่อคุยกับ Backend เฉยๆ ให้ Backend คุยกับ MongoDB
- ลองฝึกการใช้การทำงานแบบ Asynchronous ใน JavaScript เช่นการใช้ async/await หรือการใช้ .then() หรือการใช้ Promise
- ฝึกการทำ Error Handling เพราะในการดึงข้อมูลกับ Database มันเป็น I/O อย่างหนึ่ง เราควรเข้าถึงมันแบบ asynchronous แล้วอะไรที่เราไม่แน่ใจผลมันแน่นอน รวมไปถึง Asynchronous เราก็ควรเขียน Error Handling ไม่ว่าจะในรูปของ try catch หรือ .then() .catch() ก็ตาม

### Information

- [สร้าง RESTful API ด้วย Express — Express 101](https://medium.com/@aofleejay/%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%87-restful-api-%E0%B8%94%E0%B9%89%E0%B8%A7%E0%B8%A2-express-express-101-ee37cc4952b4)
- [ทำ Backend API ด้วย Node.js และ MongoDB กันดีกว่า](https://devahoy.com/blog/2019/08/build-api-with-express-and-mongoose/)
- [MongoDB Official Website](https://www.mongodb.com/)
- [Mongoose Official Doc](https://mongoosejs.com/)
- [Download MongoDB Community Server](https://www.mongodb.com/try/download/community)
- [ExpressJS Official Doc](https://expressjs.com/)
