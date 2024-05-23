## สร้าง Carts 
1. สร้าง State ของ Cart เอาไว้สำหรับเก็บสินค้าในตะกร้า
```jsx
const [cart,setCart] = useState([])
```
2.ในสินค้า เมื่อมีการกดปุ่ม เพิ่มลงตะกร้า ให้ push เข้าไปใน State ของ cart แล้วลองแสดง Log ออกมาดู
```jsx
     <Button
       size="sm"
       color="primary"
       onClick={() => {
          cart.push(each)
          setCart(cart)
          console.log(cart)
         }}
         >
          เพิ่ม
      </Button>
```
3. สร้างลิสต์ของสินค้าที่อยู่ในตะกร้าและสร้างปุ่มลบ โดยเราจะเอา Index ออกมาด้วย
```jsx
 <div>
          <div>สินค้าในตะกร้า</div>
          {_.map(cart, (each, index) => (
            <div>
              {each?.name}{' '}
              <Button color="danger" onClick={() => {}}>
                ลบ
              </Button>
            </div>
          ))}
        </div>
```
4. ลองสร้างฟังก์ชันจากการลบ โดยปกติ เราจะเอา Index ของ Array มาใช้ในการลบ โดยเราจะใช้ฟังก์ชัน splice ในการดึงข้อมูลใน index ใด index หนึ่งออกจาก Array [Document ของ Splice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice) โดยเราจะลบจาก Index ตัวนั้น และลบไป 1 ตัว
```jsx
  <Button  onClick={() => {
    cart.splice(index, 1);
    setCart(cart);
   console.log(cart);
}}>
        ลบ
  </Button>
```

จะเห็นว่าใน Console จะทำงานได้อย่างถูกต้อง แต่ใน UI จะไม่เป็นตามนั้น ดังนั้นเพราะการเปลี่ยนค่าแบบการใส่ใน Array ระบบจะไม่มองว่าค่ามันเปลี่ยน ถ้าสมมติมีการเปลี่ยน state จากเลข 1 เป็นเลข 2 ระบบจะ Detect ได้ว่า State มันเปลี่ยนไป แต่ถ้าเปลี่ยนจาก Array หนึ่งเช่น []  ไปเป็น Array อีกอันหนึ่ง เช่น [{}] ระบบ จะไม่ได้ Detect ว่ามันเปลี่ยน เราจะต้องทำ State ตัวหนึ่งมาเพื่อหลอกตัวระบบ

5. สร้าง state rerender ขึ้นมา โดยให้เป็น Boolean โดยเราจะใช้คำอะไรก็ได้ และค่ามันไม่ได้มีผล
```jsx
  const [rerender,setRerender] = useState(false)
```

6. ในทุกๆ ครั้งที่มีการเพิ่ม หรือ การลบ ให้มีการเปลี่ยน State Rerender เป็นตรงข้ามด้วย
```jsx
    <Button
      size="sm"
     color="primary"
     onClick={() => {
          cart.push(each)
          setCart(cart)
          console.log(cart)
          setRerender(!rerender)
  }}>
      เพิ่ม
    </Button>
``` 
และในปุ่มลบ
```jsx
   <Button
    onClick={() => {
    cart.splice(index, 1)
     setCart(cart)
     console.log(cart)
      setRerender(!rerender)
     }}
     >
         ลบ
    </Button>
``` 
7. จัด UI ต่างๆ ให้สวยงาม

