1. **JavaScript** – 10 ta savol (3 ta oson, 4 ta o‘rtacha, 3 ta qiyin)
2. **Node.js** – 10 ta savol (3 ta oson, 4 ta o‘rtacha, 3 ta qiyin)
3. **TypeScript** – 10 ta savol (3 ta oson, 4 ta o‘rtacha, 3 ta qiyin)

Har bir bo‘limda kamida 2 tadan **kodlash topshirig‘i** bor. Savollar **tushunishni tekshirishga qaratilgan**, masalan, event loop, closure, typing, async ishlash va h.k.

---

## 🔹 **1. JavaScript Savollari**

### 🟢 Oson (3 ta)

1. Quyidagi kodni bajarganda `console.log` nima chiqadi?

   ```js
   var x = 10;
   function test() {
     console.log(x);
     var x = 20;
   }
   test();
   ```

   ❓ Nimaga shunday chiqadi?

2. `==` va `===` farqi nimada?

3. `let`, `const`, va `var` o‘rtasidagi farqlarni tushuntirib bering.

---

### 🟡 O‘rtacha (4 ta)

4. Quyidagi kodda nima chiqadi va nega?

   ```js
   console.log(1);
   setTimeout(() => console.log(2), 0);
   Promise.resolve().then(() => console.log(3));
   console.log(4);
   ```

   ❓ Bu kod `event loop` ni qanday tushuntiradi?

5. **Closure** nima? Quyidagi kod qanday ishlaydi?

   ```js
   function outer() {
     let count = 0;
     return function inner() {
       count++;
       console.log(count);
     };
   }
   const fn = outer();
   fn(); fn();
   ```

6. Spread (`...`) va rest operatorlari o‘rtasidagi farq?

7. `this` konteksti `arrow function` va oddiy functionda qanday farq qiladi?

---

### 🔴 Qiyin (3 ta)

8. Quyidagi kodni tahlil qiling, nima chiqadi?

   ```js
   function a() {
     for (var i = 0; i < 3; i++) {
       setTimeout(() => console.log(i), 100);
     }
   }
   a();
   ```

   ❓ Qanday qilib bu kodni `0 1 2` chiqadigan qilib tuzish mumkin?

9. Deep vs Shallow copy – farqi nima? `structuredClone`, `JSON.parse(JSON.stringify(...))` haqida nima deya olasiz?

10. `Function.prototype.bind` qanday ishlaydi? Ichki mexanizmini tushuntirib bering (mini kod yozing).

---

## 🔹 **2. Node.js Savollari**

### 🟢 Oson (3 ta)

1. `require` va `import` o‘rtasidagi farq nima?

2. `fs.readFile()` va `fs.readFileSync()` farqi?

3. Event loop Node.js’da qanday ishlaydi?

---

### 🟡 O‘rtacha (4 ta)

4. Quyidagi kod qanday ishlaydi va chiqadi?

   ```js
   const fs = require('fs');

   fs.readFile('file.txt', () => {
     console.log('File read');
   });

   setImmediate(() => console.log('Immediate'));
   process.nextTick(() => console.log('NextTick'));
   console.log('End');
   ```

5. Express.js’da middleware nima? O‘z misolingizni keltiring.

6. Node.js’da `cluster` moduli nima vazifani bajaradi?

7. `EventEmitter` dan foydalanib `custom event` yaratish misolini yozing.

---

### 🔴 Qiyin (3 ta)

8. Node.js’da `stream` nima? `Readable` va `Writable` streamni misol bilan tushuntiring.

9. Quyidagi kodda `uncaughtException` qanday ishlaydi?

   ```js
   process.on('uncaughtException', (err) => {
     console.error('Caught exception:', err);
   });

   throw new Error('Oops!');
   ```

10. Async/await va promise chaining – qaysi holatlarda biri ikkinchisidan afzal?

---

## 🔹 **3. TypeScript Savollari**

### 🟢 Oson (3 ta)

1. TypeScriptda `interface` va `type` o‘rtasidagi farq nima?

2. Quyidagi kodda qanday xatolik bo‘ladi?

   ```ts
   let x: string = 5;
   ```

3. TypeScript transpilyatsiya (compile) jarayonini tushuntiring.

---

### 🟡 O‘rtacha (4 ta)

4. Quyidagi kod qanday xatolik beradi va nega?

   ```ts
   interface User {
     name: string;
     age?: number;
   }

   const getUserInfo = (user: User) => {
     return user.age.toFixed(2);
   };
   ```

5. Union va Intersection turlarni farqlang va misol keltiring.

6. Generic funksiyaga misol yozing:

   ```ts
   function identity<T>(arg: T): T;
   ```

7. `Partial<T>`, `Readonly<T>`, `Record<K, T>` kabi utility typelarga misol bering.

---

### 🔴 Qiyin (3 ta)

8. TypeScriptda `never` turi qachon ishlatiladi?

9. Advanced conditional type misolini yozing:

   ```ts
   type IsString<T> = T extends string ? true : false;
   ```

10. `keyof`, `infer`, va `extends` kalit so‘zlari yordamida `Mapped Type` yarating:

```ts
type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};
```

Albatta! Quyida siz so‘ragan texnologiyalar bo‘yicha 6 ta mavzu bo‘yicha **10 tadan intervyu savollari** berilgan. Har bir bo‘lim o‘z ichiga **oson, o‘rtacha va qiyin** savollarni oladi (3 oson, 4 o‘rtacha, 3 qiyin). Ba’zilarida **kodlash topshiriqlari** va **tushunishni tekshiruvchi savollar** ham mavjud.

---

## 🔹 **1. Docker (10 ta savol)**

### 🟢 Oson (3 ta)

1. Docker nima va nima uchun ishlatiladi?
2. `Dockerfile` nima?
3. `docker build` va `docker run` o‘rtasidagi farq?

---

### 🟡 O‘rtacha (4 ta)

4. Quyidagi `Dockerfile` nima qiladi?

   ```dockerfile
   FROM node:18
   WORKDIR /app
   COPY . .
   RUN npm install
   CMD ["node", "index.js"]
   ```

5. `docker-compose.yml` fayli nima uchun ishlatiladi?

6. `Volumes` nima va ular qanday yaratiladi?

7. Docker container va image o‘rtasidagi farq?

---

### 🔴 Qiyin (3 ta)

8. `multi-stage build` nima va qachon ishlatiladi?

9. Docker network turlari (bridge, host, overlay) farqi?

10. Docker security (isolation, user permissions) haqida qisqacha tushuntiring.

---

## 🔹 **2. NestJS (10 ta savol)**

### 🟢 Oson (3 ta)

1. NestJS nima? U qaysi frameworkga asoslangan?

2. NestJS’da `controller` va `service` farqi?

3. `@Injectable()` va `@Controller()` dekoretorlari nimani bildiradi?

---

### 🟡 O‘rtacha (4 ta)

4. Quyidagi controller nima qiladi?

   ```ts
   @Controller('users')
   export class UserController {
     @Get()
     findAll() {
       return 'All users';
     }
   }
   ```

5. Module va Dependency Injection qanday ishlaydi?

6. NestJS’da middleware qanday ishlaydi?

7. DTO (Data Transfer Object) nima? Misol bilan tushuntiring.

---

### 🔴 Qiyin (3 ta)

8. Guardlar (`@UseGuards`) qanday ishlaydi? AuthGuard misolini yozing.

9. NestJS’da `Interceptor` va `Pipe` farqi?

10. Custom Decorator yaratish usuli qanday?

---

## 🔹 **3. JWT – JSON Web Token (10 ta savol)**

### 🟢 Oson (3 ta)

1. JWT nima?

2. JWT tarkibi qanday 3 qismdan iborat?

3. JWT va Cookie bilan auth o‘rtasidagi farq?

---

### 🟡 O‘rtacha (4 ta)

4. JWT qanday yaratiladi? `jsonwebtoken` kutubxonasidan foydalanib misol yozing.

5. Token refresh mexanizmi qanday ishlaydi?

6. JWT ni qanday qilib HTTP so‘roviga qo‘shish mumkin?

7. JWT’ni qanday qilib himoya qilish mumkin? (masalan, expiration, signature)

---

### 🔴 Qiyin (3 ta)

8. JWT replay attack nima va unga qanday qarshi kurashiladi?

9. Stateless authentication JWT yordamida qanday amalga oshiriladi?

10. JWT blacklist (revocation) qilish usullari qanday?

---

## 🔹 **4. HTTP (10 ta savol)**

### 🟢 Oson (3 ta)

1. HTTP va HTTPS farqi?

2. GET va POST farqi?

3. HTTP status code 200, 404, 500 nimani bildiradi?

---

### 🟡 O‘rtacha (4 ta)

4. HTTP headers nima? Misollar keltiring.

5. Idempotent metodlar nima? (GET, PUT...)

6. Cookie va Session o‘rtasidagi farq?

7. CORS nima va qachon muammo bo‘ladi?

---

### 🔴 Qiyin (3 ta)

8. HTTP/1.1 va HTTP/2 farqlari?

9. REST API va GraphQL o‘rtasidagi farq?

10. Chunked transfer encoding nima?

---

## 🔹 **5. OSI Model (10 ta savol)**

### 🟢 Oson (3 ta)

1. OSI modeli nima?

2. OSI modelining nechta qavati bor?

3. Application layer vazifasi nima?

---

### 🟡 O‘rtacha (4 ta)

4. OSI modelining har bir qatlamini nomlab chiqing.

5. Transport layerda TCP va UDP o‘rtasidagi farq?

6. Data Link vs Network layer farqi?

7. OSI modelining qaysi qatlamida IP ishlaydi?

---

### 🔴 Qiyin (3 ta)

8. Encapsulation va de-encapsulation nima?

9. Layer 3 routing qanday ishlaydi?

10. OSI modelini HTTP va TCP/IP modeliga qanday moslashtirish mumkin?

---

## 🔹 **6. HTTP + OSI kombinatsiyasi (amaliy savollar)**

1. HTTP POST so‘rovi OSI modelining qaysi qatlamlaridan o‘tadi?

2. Quyidagi so‘rovda `Content-Type: application/json` header nima vazifa bajaradi?

3. Browser serverga so‘rov yuborayotganda qanday qatlamlar ishtirok etadi?

4. `TCP handshake` jarayoni qanday kechadi?

5. SSL/TLS qanday qatlamda ishlaydi?

6. DNS so‘rovi OSI modelining qaysi qatlamida amalga oshadi?

7. IP fragmentation qaysi qatlamda sodir bo‘ladi?

8. Serverdan javobda `Set-Cookie` header nima qiladi?

9. TCP va UDP portlar OSI modelining qaysi qatlamida?

10. HTTP persistent connections nima?

Ajoyib! Quyida **Node.js** bo‘yicha 10 ta **amaliy topshiriq** keltirildi. Ular avvalgi formatga muvofiq **oson**, **o‘rtacha**, va **qiyin** darajalarda taqsimlangan. Har bir topshiriq **qisqa, lekin biliming chuqurligini aniqlashga mo‘ljallangan** — masalan, stream, async, file, CRUD, module, event, va boshqalar bilan ishlash.

---

## 🟢 **Oson darajadagi Node.js topshiriqlari (3 ta)**

### 1. **Fayldan matn o‘qish (fs)**

`data.txt` nomli fayl mavjud. Shu fayldagi matnni o‘qib, `console.log`da chiqaring.

📌 Talablar:

* `fs.readFile()` yoki `fs.promises.readFile` ishlatilishi kerak.

---

### 2. **Oddiy modul yaratish**

`math.js` degan modul yarating, u quyidagi funksiyalarni eksport qilsin:

* `add(a, b)`
* `multiply(a, b)`

Asosiy faylda shu modulni chaqirib, hisob-kitob qiling.

---

### 3. **Simple server yaratish**

`http` modulidan foydalangan holda quyidagicha javob beradigan server yarating:

* `/` ga so‘rov yuborilsa: `Hello World`
* `/about` ga so‘rov yuborilsa: `About Page`

---

## 🟡 **O‘rtacha darajadagi Node.js topshiriqlari (4 ta)**

### 4. **Stream orqali fayl nusxalash**

Katta hajmdagi `bigfile.txt` faylni `copy.txt` faylga **stream** yordamida nusxalang.

📌 Talablar:

* `fs.createReadStream()` va `fs.createWriteStream()` ishlatilishi kerak.

---

### 5. **EventEmitter dan foydalanish**

Oddiy `TaskManager` klass yarating. U:

* `addTask(name)` metodida `task-added` event emit qiladi.
* `on('task-added')` orqali yangi task nomi konsolga chiqariladi.

---

### 6. **JSON faylga yozish**

`todos.json` nomli faylga yangi todo qo‘shadigan funksiya yozing:

```js
addTodo({ id: 1, title: "Buy milk", done: false });
```

📌 Fayldan o‘qilsin, obyekt qo‘shilsin, qaytadan faylga yozilsin.

---

### 7. **POST orqali ma’lumot qabul qilish**

`Express.js` server yarating, u:

* `/todo` endpointida `POST` orqali yuborilgan JSON obyektni qabul qiladi.
* Konsolga chiqaradi.

---

## 🔴 **Qiyin darajadagi Node.js topshiriqlari (3 ta)**

### 8. **To‘liq TODO CRUD (Express + FS)**

RESTful API yarating (`/todos` endpoint), u:

* `GET /todos` – hamma todolarni ko‘rsatadi
* `POST /todos` – yangi todo qo‘shadi
* `PUT /todos/:id` – mavjud todo’ni yangilaydi
* `DELETE /todos/:id` – todo’ni o‘chiradi

📌 Barcha ma’lumot `todos.json` faylida saqlansin.

---

### 9. **Middleware yozing (Express)**

Custom middleware yozing, u:

* Har bir so‘rovni log qiladi (`method`, `url`, `timestamp`)
* Keyingi handlerga `next()` bilan o‘tkazadi

📌 Mustaqil modul sifatida yozilsin va app.js’ga ulangan bo‘lsin.

---

### 10. **Stream + Compression (gzip)**

Katta fayl (`large.txt`) ni:

* `gzip` orqali siqib
* `large.txt.gz` sifatida saqlang

📌 `zlib.createGzip()`, `fs.createReadStream()`, `fs.createWriteStream()` dan foydalaning.

---

## ✅ SQL TOPSHIRIQLARI

## 🧩 **Jadvallar: `users`, `orders`, `products`**

### 📄 **1. USERS**

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    age INT,
    country VARCHAR(50)
);

INSERT INTO users (id, name, age, country) VALUES
(1, 'Ali', 25, 'Uzbekistan'),
(2, 'Vali', 30, 'Kazakhstan'),
(3, 'Gulbahor', 22, 'Uzbekistan'),
(4, 'John', 40, 'USA'),
(5, 'Sara', 35, 'UK'),
(6, 'Akmal', 28, 'Uzbekistan'),
(7, 'Tom', 31, 'USA'),
(8, 'Jane', 26, 'Canada'),
(9, 'Bobur', 24, 'Uzbekistan'),
(10, 'Linda', 29, 'Germany');
```

---

### 📄 **2. PRODUCTS**

```sql
CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    category VARCHAR(50),
    price DECIMAL(10,2)
);

INSERT INTO products (id, name, category, price) VALUES
(1, 'Laptop', 'Electronics', 1200.00),
(2, 'Phone', 'Electronics', 800.00),
(3, 'Mouse', 'Accessories', 25.00),
(4, 'Keyboard', 'Accessories', 50.00),
(5, 'Monitor', 'Electronics', 300.00),
(6, 'Charger', 'Accessories', 20.00),
(7, 'Camera', 'Electronics', 500.00),
(8, 'Desk', 'Furniture', 150.00),
(9, 'Chair', 'Furniture', 100.00),
(10, 'USB Cable', 'Accessories', 10.00);
```

---

### 📄 **3. ORDERS**

```sql
CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    product_id INT,
    amount DECIMAL(10,2),
    quantity INT,
    created_at DATE,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);

INSERT INTO orders (id, user_id, product_id, amount, quantity, created_at) VALUES
(1, 1, 1, 1200.00, 1, '2025-08-01'),
(2, 2, 2, 800.00, 1, '2025-08-02'),
(3, 1, 3, 25.00, 1, '2025-08-03'),
(4, 3, 4, 50.00, 1, '2025-08-03'),
(5, 4, 5, 300.00, 1, '2025-08-04'),
(6, 5, 6, 20.00, 2, '2025-08-04'),
(7, 6, 7, 500.00, 1, '2025-08-05'),
(8, 7, 1, 1200.00, 1, '2025-08-06'),
(9, 8, 2, 800.00, 1, '2025-08-07'),
(10, 9, 3, 25.00, 1, '2025-08-07'),
(11, 10, 8, 150.00, 1, '2025-08-08'),
(12, 1, 9, 100.00, 2, '2025-08-08'),
(13, 3, 10, 10.00, 5, '2025-08-09'),
(14, 2, 3, 25.00, 3, '2025-08-09'),
(15, 7, 5, 300.00, 1, '2025-08-10'),
(16, 5, 4, 50.00, 2, '2025-08-11'),
(17, 6, 1, 1200.00, 1, '2025-08-11'),
(18, 8, 7, 500.00, 1, '2025-08-11'),
(19, 4, 6, 20.00, 3, '2025-08-12'),
(20, 9, 10, 10.00, 4, '2025-08-12');
```

---

### 🟢 Oson daraja (5 ta)

1. Barcha foydalanuvchilarni tanlang.
2. Yoshi 30 dan katta bo‘lgan foydalanuvchilarning ismi va yoshini ko‘rsating.
3. Orders jadvalidan eng katta miqdorni toping.
4. Har bir foydalanuvchi nechta buyurtma qilganini ko‘rsating.
5. Faqat "Uzbekistan" mamlakatidan bo‘lgan foydalanuvchilarning ismini ko‘rsating.

---

### 🟡 O‘rtacha daraja (5 ta)

6. Har bir foydalanuvchi jami qancha pul sarflaganini chiqaring.
7. Narxi eng arzon mahsulotni toping.
8. Hech qachon buyurtma qilmagan foydalanuvchilarni ko‘rsating.
9. Faqat 2025-08-03 sanasida qilingan buyurtmalarni toping.
10. Buyurtmalar bo‘yicha umumiy tushum (amount) qancha bo‘lganini chiqaring.

---

### 🔴 Qiyin daraja (5 ta)

11. Eng ko‘p buyurtma qilgan foydalanuvchini toping.
12. Har bir foydalanuvchining eng so‘nggi (oxirgi) buyurtmasini ko‘rsating.
13. Har bir mamlakatdan nechta foydalanuvchi buyurtma qilganini hisoblang.
14. Foydalanuvchilarni buyurtma soni bo‘yicha kamayish tartibida chiqaring.
15. Har bir foydalanuvchining har bir sanada nechta buyurtma qilganini chiqaring.

---


