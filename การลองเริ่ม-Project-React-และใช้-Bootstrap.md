## Install React with Create React App

1. ทดลองสร้าง React App ด้วยตนเอง ด้วยการใช้ create-react-app command ตาม [Document ของ Create-react-app](https://create-react-app.dev/docs/getting-started) แนะนำให้ใช้ตัว npx หรือ `npx create-react-app ....` จากนั้นระบบจะให้ไฟล์ประมาณนี้

   ```
   my-app/
     README.md
     node_modules/
     package.json
     public/
       index.html
       favicon.ico
     src/
       App.css
       App.js
       App.test.js
       index.css
       index.js
       logo.svg
   ```

   เราจะ Focus ไปที่ `src/` เป็นหลัก ในส่วนของ `public/` จะเป็นส่วนของการแสดงผล `node_modules/` เราก็จะไม่ยุ่ง มันเป็นไฟล์จาก Library ต่าง ๆ ที่เราเรียกเข้ามา แล้วตรงนี้มันหนักมาก ควรจะเขียน `.gitignore` โฟลเดอร์ `node_modules ` นี้ไว้

2. ทดลองลง CSS Library ถ้ามีตัวไหนที่ใช้อยู่ ก็ให้ลงตัวที่ตัวเองถนัด ถ้ายังตัวอื่นไม่ได้ แนะนำให้เริ่มที่ [bootstrap](https://getbootstrap.com) ก่อน โดยเปิด Command อีกตัวหนึ่ง ให้เข้ามาที่ Root ของ Project ที่มีอยู่ (ระดับเดียวกันกับ ไฟล์ `package.json`) จากนั้นเริ่มลง โดย

   ```
   npm install bootstrap@next
   ```

   จากนั้นใน index.js ลบ

   ```
   import './index.css';
   ```

   ออก แล้วเราจะ import ของเราไปแทน แต่เราจะไปทำในไฟล์ App.js แทน

3. Import CSS และวาง Layout ใน App.js import CSS ของเราเข้ามา โดยวิธีการ Import , Import Module ยึดวิธีจาก [Style Guideline Import](https://github.com/lvarayut/javascript-style-guide#modules) นี้ โดยนอกจากเราจะ Import Module ทีเ่ป็นไฟล์ js,jsx มาแล้ว เราก็สามารถ import CSS มาได้ด้วย เช่น

   ```
   import 'bootstrap/dist/css/bootstrap.min.css'
   ```

   แล้วลองไปเอา Component ใน Document ของ Bootstrap มาวาง เช่น Button ลอง Comment บรรทัด `import 'bootstrap/....'` ไว้แล้วลองเทียบดู แล้ว uncomment กลับมา