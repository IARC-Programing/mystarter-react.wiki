## Routing with React
จริงๆ แล้ว React เป็นแบบ Single Page App คือทั้งแอพรันบนหน้าเดียว แต่เราก็ยังสามารถประยุกต์ใช้ React กับ Library ต่างๆ เพื่อให้มันสามารถที่จะทำ Virtual Link ภายในได้ โดยในที่นี้เราจะใช้ Library ของ [React-Router](https://reactrouter.com/en/main/start/tutorial)

1. ติดตั้ง React Router
```shell
npm install --save react-router react-router-dom
```
2. Import Component ของ React Router ไปที่ App.js โดยตัวสำคัญๆ จะมี BrowserRouter, Routes และ Route โดยเป็นลักษระของการเป็น context เป็นชั้นๆ ไป
```jsx
import { Routes, Route } from "react-router";
import { BrowserRouter } from "react-router-dom";

function App(){
...
return (
return (
    <div>
      ...
      <BrowserRouter basename='/'>
        <Routes>
          <Route path='/' element={<div>home</div>} />
          <Route path='/hi' element={<div>hi</div>} />
        </Routes>
      </BrowserRouter>
       ....
</div>
)
}
```

ลองดูผลการรัน ในหน้าแรกจะเห็นว่ามีคำว่า home ขึ้นมา ขณะที่เมื่อเราเปลี่ยนข้างบน Address bar ใส่ /hi เข้าไป มันจะเป็นคำว่า hi
![image](https://user-images.githubusercontent.com/32357242/234166112-3971c8a9-4296-4c37-b4ed-e71530f62413.png)

## ทำ React Router ให้เป็นตัวหลักของโปรเจกต์
3. สร้างโฟลเดอร์ views อยู่ใน frontend/src ทำหน้าที่เก็บ Logic ในหน้าต่างๆ เราจะสร้าง 3 หน้าใหญ่ๆ ก่อนคือ รายการพนักงาน เพิ่มพนักงาน และ รายละเอียดพนักงาน โดยตอนนี้เรามีรายการพนักงานกับเพิ่มพนักงานแล้ว แต่ยังอยู่ในหน้าเดียวกัน ส่วนรายละเอียดพนักงานไว้ทำทีหลัง  เราจะแยกออกมันเป็นหลายๆ หน้า 
4. ในโฟลเดอร์ views สร้างไฟล์ `UserList.js` ขึ้นมา (ชื่อไฟล์ตั้งเป็น Parcel Case) แล้วย้าย Logic จาก App.js ในส่วนของการแสดงตารางไปที่ UserList.js
<script src="https://gist.github.com/theethawat/3082cfa36ab25d218d7078f61dfd8f13.js"></script>
