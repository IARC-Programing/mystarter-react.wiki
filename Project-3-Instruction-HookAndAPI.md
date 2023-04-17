# React Hook with useState and useEffect
React Hook หรือ React Functional Component เป็นอีกหนึ่งวิธีการเขียน React นอกจาก Class Component คือการมองมันเป็นฟังก์ชัน และมี Return ออกมาเป็น HTML หรือ JSX Component

1. ลองศึกษาการทำ React Hook ในด้านการใช้ useStage กับ useEffect โดยสามารถหาแหล่งเรียนรู้ได้ทั่วไป
2. ในโปรเจกต์ที่ทำอยู่ลองสร้างเป็นฟอร์มเล็กๆ ที่มีการเปลี่ยนค่าสเตจ ลองสร้างฟอร์มสำหรับการเก็บ searchTerm หรือ ข้อความเอาไว้ Search อะไรบางอย่าง โดยอาจจะเป็นการใช้ html form หรือ เอามาจาก component library ก็ได้
```jsx
import React, {useState} from "react";
import { Card, CardContent, Input } from "@mui/joy";

function App() {
  const [searchTerm, setSearchTerm] = useState("");
  return (
    <div>
      <Card>
        <CardContent>
          <div>Search Box</div>
          <Input
            placeholder='Input Some Search Word'
            onChange={(e) => setSearchTerm(e.target.value)}
          />
          <div>
            You Search <span className='text-blue-500'>{searchTerm}</span>
          </div>
        </CardContent>
      </Card>
    </div>
  );
}
}
```
ตัวอย่าง
![image](https://user-images.githubusercontent.com/32357242/232509247-d9671637-94ae-4b3c-ba1d-ecca290dd079.png)

3. ลองทดลองการใช้งาน useEffect เช่นการสั่งให้ทุกครั้งที่ตัวเลขเปลี่ยน มีการ Alert ขึ้นมาที่หน้าจอ โดยที่ไม่เขียนไว้ตอนที่ Set Data แต่ใช้หลักของ useEffect ตรวจจับเวลาตัวเลขเกิดการเปลี่ยนแปลง


```jsx
import React, {useState,useEffect} from "react";

  useEffect(() => {
    alert(`You Search ${searchTerm}`);

    return () => {};
  }, [searchTerm]);

```
ตัวอย่าง
![image](https://user-images.githubusercontent.com/32357242/232509930-1a2a15ff-2f49-46c9-ba72-aac58f205f00.png)

4. เอาการ Alert ออกเพื่อเตรียมทำส่วนต่อไป

### Information

- [Introducing to Hook Official Doc](https://reactjs.org/docs/hooks-intro.html)
- [React Hooks คืออะไร มาลองหัดใช้กันดีกว่า / Devahoy](https://devahoy.com/blog/2018/11/introduction-to-react-hooks)
- [useState และ useEffect ใน React / NeeMeOn Medium](https://medium.com/tencent-thailand/usestate-%E0%B9%81%E0%B8%A5%E0%B8%B0-useeffect%E0%B9%83%E0%B8%99-react-193c825584a1)

# Call APIs

- ลองตรวจเช็คความเข้าใจว่ารู้จักการใช้ npm หรือ node package manager แล้วยัง ลองลง package ที่ชื่อ **axios** ซึ่งเป็น HTTP Client สำหรับการยิง Request ต่างๆ
- ลองใช้ axios ในการเรียก API จาก OpenAPI ต่างๆ เช่น พวก Starwar API แล้วเก็บมาไว้ใน State โดยการเรียกต้องเรียกผ่าน useEffect เพื่อไม่ให้มันทำหลายครั้ง

  ```jsx
  const [data, setData] = useState();

  useEffect(() => {
    axios.get("https://swapi.dev/api/people/1/").then((response) => {
      setData(response.data);
    });
  }, []);
  ```

- ลองเก็บค่า basedURL ลงใน env ของ Frontend (สร้างเป็น .env ขึ้นมาบน Project Root) เช่นเก็บค่า `https://swapi.dev/api/` ไว้บน .env โดยมันจะต้องตั้งชื่อมีคำนำหน้าว่า REACT_APP เช่น `REACT_APP_API_URL=https://swapi.dev/api/` แล้วลองใช้ค่าจาก Environment Variable เช่น เรียกออกมาโดยการใช้ `process.env.REACT_APP_API_URL` แล้วมาต่อ String หรือ เอามาทำเป็น
- ลองทำ Error Handling ในการเรียก API เช่น การมี catch ต่อหลัง then หรือ การทำ async, await

  ```jsx
  useEffect(() => {
    const getData = async () => {
      try {
        const response = await axios.get("https://swapi.dev/api/people/1/");
        setData(response.data);
      } catch (err) {
        console.error(err.message);
      }
    };
  }, []);
  ```

- ปัญหาที่อาจจะเกิดขึ้นคือเรื่องของ CORS
- ลองหา Library ต่างๆ ที่ช่วยให้การทำงานสะดวกขึ้น เช่น `lodash` หรืออื่นๆ ตามความต้องการใน npm

### Information

- [Axios](https://github.com/axios/axios)
- [Node Package Manager / NPM](https://www.npmjs.com/)
- [Starwar API](https://swapi.dev/)
