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
4. ลองสร้างฟังก์ชันจากการลบ โดยปกติ เราจะเอา Index ของ Array มาใช้ในการลบ โดยเราจะใช้ฟังก์ชัน splice ในการดึงข้อมูลใน index ใด index หนึ่งออกจาก Array [Document ของ Splice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
```jsx
<Button color="danger" onClick={() => {
cart.splice(index, 1);
setCart(cart);
console.log(cart);

}}>
                ลบ
              </Button>
```
