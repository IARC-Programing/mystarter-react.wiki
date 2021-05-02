## Language Guideline

ภาษาที่เขียนอยู่นี้คือ ภาษา JavaScript เป็นภาษาที่ค่อนข้าง Dynamic ไม่ได้มี Type ที่ตายตัวมาก แต่ถ้าไม่เข้าใจ หรืออยากรู้ต้องวางแบบไหน แนะนำให้ไปดู [Style Guideline](https://github.com/lvarayut/javascript-style-guide) ซึ่งไม่ต้องเอาตามอย่างนั้นเป๊ะก็ได้ ตอนนี้ก็ยังทำไม่ได้ แต่ถ้าไม่รู้จะเขียนยังไง ก็ลองตามนี้

การเขียน JavaScript มีหลายยุคและมีหลายแบบ เช่น

- **Common JS** พวกเป็นการเขียน

```
const express = require('express');
const app = express();
app.use('','');

module.exports = app;
```

อาจจะเห็นพวกใน Server

- **Vanilla JS** เช่นการเขียนแบบ JavaScript in HTML, JavaScript พื้นฐาน ที่ทุกคนน่าจะเคยเขียน เช่น

```
var s = getElementById('test1').style;
```

- **ES6 Module** ปัจจุบันนิยมเขียนตัวนี้ และ React ก็จะใช้ตัวนี้ และเราก็จะใช้ตัวนี้เป็นหลัก

```
import Express from 'express';
const app = Express();
export default app;
```
