Quyida 250 ta demo interyu savollari 8 oylik reja bo'yicha:
Ogohlantirish real intervyuda bu yerda bo'lmagan savollar ham bo'lishi mumkin. Shuning uchun tashlab berilgan barcha intervyu savollariga jiddiy qarang faqat bu yerdagi 250 ta emas. Shuningdek Bazi Advanced(Qiyin) darajadagi savollarni bilishingiz shart emas(ammo bilsangiz "competition"da yaxshiroq), Junior postion uchun Oson va o'rtacha darajadagi savollar priritetda bo'lishi lozim.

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

Albatta, oxirgi ikkita savol o‘rniga yangi 3 ta backendga oid universal bonus savollar qo‘shaman:

---

### Yangi 3 ta bonus backend savollar:

1. **REST va GraphQL o‘rtasidagi asosiy farqlar va qaysi holatda qaysi biri yaxshiroq?**

2. **Node.js dagi event loop qanday ishlaydi va u backendda samaradorlikni qanday oshiradi?**

3. **Mikroxizmatlar (Microservices) arxitekturasi nima va monolit arxitekturadan qanday farq qiladi?**

---

1. REST API dizayni va uning asosiy prinsiplari nima?
2. Middleware nima va Node.js da qanday ishlaydi? Misol keltiring.
3. JWT (JSON Web Token) va Session o‘rtasidagi farq nima? Qachon qaysi birini tanlash ma'qul?
4. REST va GraphQL o‘rtasidagi asosiy farqlar va qaysi holatda qaysi biri yaxshiroq?
5. Node.js dagi event loop qanday ishlaydi va u backendda samaradorlikni qanday oshiradi?
6. Mikroxizmatlar (Microservices) arxitekturasi nima va monolit arxitekturadan qanday farq qiladi?

### 1. **NodeJS uchun Security Best Practices**

1. XSS (Cross-Site Scripting) hujumi nima va undan qanday himoyalanish mumkin?
2. CSRF (Cross-Site Request Forgery) hujumi qanday ishlaydi?
3. Helmet kutubxonasi nima va NodeJS da qanday ishlatiladi?
4. Rate limiting nima va uni Express.js da qanday amalga oshirish mumkin?
5. Input validation nima uchun zarur?
6. Environment variables xavfsizligini qanday ta’minlash mumkin?
7. SQL injection hujumidan qanday himoyalanish mumkin?
8. Secure headers nima va qaysilari eng muhim hisoblanadi?
9. HTTPS va SSL sertifikatlarini NodeJS da qanday o‘rnatish mumkin?
10. Password hashing uchun qaysi usullar va kutubxonalar tavsiya etiladi?

---

### 2. **Advanced Event Loop Understanding**

1. NodeJS event loop nima va qanday ishlaydi?
2. Event loopning asosiy bosqichlari qaysilar?
3. libuv kutubxonasi nima va uning vazifasi nima?
4. Macro task va Micro task farqi nimada?
5. setTimeout va process.nextTick o‘rtasidagi farq nima?
6. Event loopda “starvation” nima?
7. Promise nima va event loopga qanday ta’sir qiladi?
8. I/O operatsiyalar event loopda qanday bajariladi?
9. Blocking code event loopga qanday ta’sir qiladi?
10. NodeJS event loopni monitoring qilish uchun qanday vositalar mavjud?

---

### 3. **Streams bo‘yicha Deep Dive**

1. NodeJS streams qanday turlari mavjud?
2. Readable va Writable streamlar farqi nima?
3. Duplex va Transform streamlar nima uchun kerak?
4. Pipe metodi qanday ishlaydi?
5. Backpressure muammosi nima?
6. Backpressure qanday hal qilinadi?
7. Streamni qayerda ishlatish samaraliroq?
8. Streamlar bilan fayl o‘qish va yozishni qanday amalga oshirish mumkin?
9. Stream eventlari qanday va ularning vazifalari nimada?
10. Streamni qanday to‘xtatish yoki bekor qilish mumkin?

---

### 4. **Cluster Module va Load Balancing**

1. NodeJS cluster module nima?
2. Cluster qanday ishlaydi?
3. Cluster va PM2 o‘rtasidagi farq nima?
4. Nega ko‘p yadroli ishlov berish kerak?
5. Master va Worker jarayonlari nima?
6. Cluster da jarayonlar o‘rtasida qanday muloqot bo‘ladi?
7. Load balancing qanday amalga oshiriladi?
8. Cluster da xatolik yuz berganda nima sodir bo‘ladi?
9. PM2 nima va uni qanday ishlatish mumkin?
10. PM2 bilan jarayonlarni monitoring qilish usullari qanday?

---

### 5. **Memory Leak va Performance Tuning**

1. Memory leak nima va NodeJS da qanday yuzaga keladi?
2. Heap snapshot nima va uni qanday olish mumkin?
3. Garbage collection NodeJS da qanday ishlaydi?
4. CPU profiling nima va qachon kerak bo‘ladi?
5. Performance monitoring uchun qaysi vositalar mavjud?
6. Memory leakni qanday aniqlash mumkin?
7. Event listenerlar bilan bog‘liq memory leak qanday yuzaga keladi?
8. Asinxron kodda memory leak paydo bo‘lishi mumkinmi?
9. Code profiling jarayoni qanday amalga oshiriladi?
10. NodeJS ilovasini optimallashtirish uchun qanday amaliy tavsiyalar mavjud?

---

### 6. **Advanced Error Handling and Logging**

1. Centralized logging nima va nima uchun kerak?
2. Winston kutubxonasi qanday ishlaydi?
3. Logger darajalari (levels) nimalar?
4. Error handlingda try-catch bloklarining o‘rni qanday?
5. Async funksiyalarda xatolarni qanday tutish mumkin?
6. Express.js da global error handler qanday yoziladi?
7. Monitoring vositalari (NewRelic, Datadog) nima uchun ishlatiladi?
8. Loglarda sensitive ma’lumotlarni qanday yashirish mumkin?
9. Log formatlari qanday bo‘lishi mumkin?
10. Error tracking va alerting qanday amalga oshiriladi?

---

### 7. **API Rate Limiting and Throttling**

1. API rate limiting nima?
2. Throttling va debouncing o‘rtasidagi farq nima?
3. Express.js da rate limitingni qanday joriy qilish mumkin?
4. Token bucket algoritmi qanday ishlaydi?
5. Leaky bucket algoritmi haqida qisqacha tushuncha bering.
6. Rate limiting uchun Redis qanday ishlatiladi?
7. API Gateway nima va uning vazifasi qanday?
8. Rate limiting bilan birga authentication qanday amalga oshiriladi?
9. IP manzillar bo‘yicha limit o‘rnatish mumkinmi?
10. Rate limiting foydalanuvchi tajribasiga qanday ta’sir qiladi?

---

### 8. **GraphQL Advanced Topics**

1. GraphQL subscriptions nima?
2. DataLoader kutubxonasi nima va nima uchun kerak?
3. Schema stitching nima?
4. GraphQL federation konsepti haqida tushuntiring.
5. Query va Mutation o‘rtasidagi farq nima?
6. Nima uchun GraphQL’da n+1 muammosi yuzaga keladi?
7. Subscriptions qanday ishlaydi?
8. GraphQL serverni qanday himoya qilish mumkin?
9. GraphQL da error handling qanday amalga oshiriladi?
10. REST va GraphQL o‘rtasidagi asosiy farqlar nimalar?

---

### 9. **Real-time Data Handling**

1. WebSocket nima?
2. Socket.io nima va qanday ishlaydi?
3. WebRTC texnologiyasi nima uchun ishlatiladi?
4. WebSocket fallback metodlari qaysilar?
5. Socket.io da room va namespace tushunchalari nima?
6. Real-time data handlingda scalabilitiy qanday ta’minlanadi?
7. Message brokerlar (RabbitMQ, Kafka) roli nima?
8. WebSocket bilan REST API farqi nimada?
9. Socket.io da authentication qanday amalga oshiriladi?
10. Real-time monitoring uchun qanday vositalar mavjud?

---

### 10. **Testing (batafsil)**

1. Unit test nima?
2. Integration test nima?
3. End-to-End (E2E) test nima?
4. Sinon.js nima uchun ishlatiladi?
5. Mocking va Stubbing o‘rtasidagi farq nima?
6. Jest da snapshot testing nima?
7. Test coverage nima va qanday o‘lchanadi?
8. Test driven development (TDD) nimadan iborat?
9. Continuous Integration (CI) da testlarning o‘rni qanday?
10. Testlarni avtomatlashtirish uchun qanday vositalar mavjud?

---

### 11. **DevOps va CI/CD Detallari**

1. Infrastructure as Code nima?
2. Terraform va Ansible o‘rtasidagi asosiy farq nima?
3. Kubernetes nima va qanday ishlaydi?
4. CI/CD jarayoni qanday tashkil qilinadi?
5. GitHub Actions nima va qanday ishlatiladi?
6. Docker imajlarini qanday yaratish mumkin?
7. Blue-Green deployment nima?
8. Canary deployment nima?
9. Monitoring va alerting jarayonlarini qanday tashkil qilish mumkin?
10. DevOpsda avtomatlashtirishning afzalliklari nimada?

---

### 12. **Microservices Architecture**

1. Microservices arxitekturasi nima?
2. Service Discovery nima va qanday ishlaydi?
3. API Gateway nima vazifani bajaradi?
4. Circuit Breaker pattern nima?
5. Event-driven microservices qanday ishlaydi?
6. Microservicesda data consistency qanday ta’minlanadi?
7. Saga pattern nima?
8. Microservices arxitekturasida loglarni qanday boshqarish mumkin?
9. Microservicesni test qilishda qanday qiyinchiliklar bo‘ladi?
10. Monolith va microservices arxitekturasi o‘rtasidagi farqlar nimalar?


