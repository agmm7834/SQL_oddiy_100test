# SQL Test - 100 Savol

## Ma'lumotlar turlari va jadval yaratish (1-15)

**1. SQLite da qaysi ma'lumot turi butun sonlarni saqlash uchun ishlatiladi?**
- A) INT
- B) NUMBER
- C) WHOLE
- D) INTEGER

**2. Quyidagi qaysi qiymat NULL hisoblanadi?**
- A) 0
- B) Bo'sh string ""
- C) Ma'lumot yo'qligi
- D) Bo'sh joy " "

**3. SQLite da qaysi ma'lumot turi matnli ma'lumotlarni saqlaydi?**
- A) STRING
- B) TEXT
- C) VARCHAR
- D) CHAR

**4. REAL ma'lumot turi qanday sonlarni saqlaydi?**
- A) Butun sonlar
- B) Musbat sonlar
- C) O'nli kasrli sonlar
- D) Manfiy sonlar

**5. Jadval yaratishda PRIMARY KEY nima uchun ishlatiladi?**
- A) Yozuvlarni noyob identifikatsiya qilish uchun
- B) Matnni saqlash uchun
- C) Sonlarni hisoblash uchun
- D) Ma'lumotni o'chirish uchun

**6. Quyidagi qaysi SQL buyrug'i yangi jadval yaratadi?**
- A) NEW TABLE
- B) MAKE TABLE
- C) INSERT TABLE
- D) CREATE TABLE

**7. UNIQUE cheklov nima qiladi?**
- A) Ustundagi qiymatlarni tartiblaydi
- B) Ustundagi qiymatlarni takrorlanishdan saqlaydi
- C) Ustundagi qiymatlarni o'chiradi
- D) Ustundagi qiymatlarni yangilaydi

**8. NOT NULL cheklov qanday ishlaydi?**
- A) Faqat NULL qiymatlarni qabul qiladi
- B) Ustun bo'sh qolishiga ruxsat bermaydi
- C) Sonlarni ruxsat bermaydi
- D) Matnni ruxsat bermaydi

**9. Quyidagi qaysi ma'lumot turi mavjud emas?**
- A) INTEGER
- B) TEXT
- C) BOOLEAN
- D) REAL

**10. PRIMARY KEY avtomatik qaysi cheklovni o'z ichiga oladi?**
- A) CHECK
- B) DEFAULT
- C) UNIQUE va NOT NULL
- D) FOREIGN KEY

**11. Jadval yaratishda nechta PRIMARY KEY bo'lishi mumkin?**
- A) Cheksiz
- B) 2 ta
- C) 1 ta
- D) 3 ta

**12. TEXT va INTEGER ma'lumot turlaridan qaysi biri katta hajmdagi matnni saqlashi mumkin?**
- A) INTEGER
- B) TEXT
- C) Ikkalasi ham
- D) Hech biri

**13. Quyidagi kodni nima uchun xato?**
```sql
CREATE TABLE users (
    id PRIMARY KEY,
    name TEXT
);
```
- A) name TEXT xato
- B) id uchun ma'lumot turi ko'rsatilmagan
- C) users nomi noto'g'ri
- D) PRIMARY KEY noto'g'ri yozilgan

**14. NULL qiymat qanday holatni ifodalaydi?**
- A) 0 qiymatini
- B) Ma'lumot yo'qligini
- C) Bo'sh stringni
- D) Manfiy qiymatni

**15. REAL ma'lumot turida qaysi qiymat saqlanishi mumkin?**
- A) 42
- B) 3.14159
- C) "text"
- D) NULL

## INSERT va SELECT (16-30)

**16. Ma'lumot qo'shish uchun qaysi buyruq ishlatiladi?**
- A) ADD
- B) PUT
- C) INSERT
- D) APPEND

**17. Quyidagi qaysi kod to'g'ri INSERT buyrug'i?**
- A) INSERT users VALUES (1, 'Ali');
- B) INSERT INTO users VALUES (1, 'Ali');
- C) INSERT TO users (1, 'Ali');
- D) ADD INTO users VALUES (1, 'Ali');

**18. SELECT * FROM users; nima qiladi?**
- A) Bitta yozuvni ko'rsatadi
- B) Barcha ustunlar va yozuvlarni ko'rsatadi
- C) Faqat birinchi ustunni ko'rsatadi
- D) Jadvalni o'chiradi

**19. Faqat name ustunini tanlash uchun qanday yoziladi?**
- A) SELECT ALL FROM users;
- B) SELECT name FROM users;
- C) GET name FROM users;
- D) SHOW name FROM users;

**20. INSERT qilishda ustun nomlarini ko'rsatish nima uchun foydali?**
- A) Tezroq ishlaydi
- B) Barcha ustunlarga qiymat berish shart emas
- C) Ko'proq joy egallaydi
- D) Xatolik beradi

**21. Quyidagi INSERT buyrug'ida nima xato?**
```sql
INSERT INTO students (id, name) VALUES (1);
```
- A) students nomi
- B) Qiymatlar soni ustunlar soniga mos kelmaydi
- C) VALUES kalit so'zi
- D) Hech narsa xato emas

**22. Bir nechta qatorni bir vaqtda qo'shish uchun qanday yoziladi?**
- A) Har bir qator uchun alohida INSERT
- B) INSERT INTO table VALUES (1,'a'), (2,'b');
- C) INSERT MULTIPLE
- D) Imkoni yo'q

**23. SELECT COUNT(*) FROM users; nima qaytaradi?**
- A) Ustunlar sonini
- B) Yozuvlar sonini
- C) Jadval nomini
- D) Birinchi yozuvni

**24. Noyob qiymatlarni tanlash uchun qaysi kalit so'z ishlatiladi?**
- A) UNIQUE
- B) DIFFERENT
- C) DISTINCT
- D) SEPARATE

**25. SELECT name AS ism FROM users; buyrug'ida AS nima qiladi?**
- A) Ustunni o'chiradi
- B) Ustun nomini vaqtincha o'zgartiradi (alias)
- C) Yangi ustun yaratadi
- D) Ma'lumotni yangilaydi

**26. Quyidagi qaysi SELECT buyrug'i sintaksis jihatidan to'g'ri?**
- A) SELECT FROM users name;
- B) FROM users SELECT name;
- C) SELECT name FROM users;
- D) SELECT name users;

**27. INSERT INTO users VALUES (NULL, 'Ali'); buyrug'i qachon ishlaydi?**
- A) Hech qachon
- B) Birinchi ustun NULL qabul qilsa
- C) Har doim
- D) Faqat birinchi marta

**28. SELECT 2 + 2; nima qaytaradi?**
- A) "2 + 2"
- B) 4
- C) Xatolik
- D) NULL

**29. Jadvaldan barcha ma'lumotlarni o'chirib, yangi ma'lumot qo'shish uchun qaysi ketma-ketlik to'g'ri?**
- A) INSERT keyin DELETE
- B) DROP keyin CREATE
- C) DELETE keyin INSERT
- D) UPDATE keyin SELECT

**30. SELECT * FROM users WHERE id = 1; bu qanday so'rov?**
- A) Filtrlanmagan
- B) Filtrlangan
- C) Yangilash
- D) O'chirish

## WHERE, UPDATE, DELETE (31-45)

**31. WHERE nima uchun ishlatiladi?**
- A) Jadval yaratish
- B) Shartlarni qo'llash va filtrlash
- C) Ma'lumot qo'shish
- D) Ustun o'chirish

**32. UPDATE buyrug'i nimani bajaradi?**
- A) Jadval yaratadi
- B) Mavjud ma'lumotni yangilaydi
- C) Yangi ma'lumot qo'shadi
- D) Jadvalni o'chiradi

**33. DELETE FROM users; buyrug'i nima qiladi?**
- A) Jadvalning barcha ma'lumotlarini o'chiradi
- B) Jadval strukturasini o'chiradi
- C) Faqat birinchi yozuvni o'chiradi
- D) Hech narsani o'chirmaydi

**34. Quyidagi WHERE shartida qaysi operator ishlatilgan?**
```sql
SELECT * FROM users WHERE age >= 18;
```
- A) Teng
- B) Katta yoki teng
- C) Kichik yoki teng
- D) Teng emas

**35. UPDATE users SET name = 'Ali' WHERE id = 1; nima qiladi?**
- A) Barcha foydalanuvchilarning ismini o'zgartiradi
- B) id=1 bo'lgan foydalanuvchining ismini o'zgartiradi
- C) Yangi foydalanuvchi qo'shadi
- D) Jadvalni o'chiradi

**36. WHERE shartida AND operatori nima qiladi?**
- A) Biror shartni tekshiradi
- B) Ikki shartni ajratadi
- C) Ikkala shart ham to'g'ri bo'lishi kerak
- D) Bitta shart yetarli

**37. DELETE dan farqli ravishda DROP TABLE nima qiladi?**
- A) Faqat ma'lumotni o'chiradi
- B) Jadval strukturasini ham o'chiradi
- C) Hech nima qilmaydi
- D) Faqat bitta yozuvni o'chiradi

**38. WHERE age > 18 OR age < 10; qanday qiymatlarni tanlaydi?**
- A) 18 dan katta yoki 10 dan kichik
- B) 10 dan 18 gacha
- C) Faqat 18
- D) Hech qanday qiymat

**39. UPDATE buyrug'ida WHERE bo'lmasa nima bo'ladi?**
- A) Xatolik chiqadi
- B) Barcha qatorlar yangilanadi
- C) Hech narsa yangilanmaydi
- D) Faqat birinchi qator yangilanadi

**40. WHERE name LIKE 'A%' nima qiladi?**
- A) Faqat 'A' ni topadi
- B) 'A' harfi bilan boshlanadigan barcha nomlarni topadi
- C) 'A' harfi bilan tugagan nomlarni topadi
- D) 'A' yo'q nomlarni topadi

**41. DELETE FROM users WHERE id = 5; buyrug'ida nechta qator o'chiriladi?**
- A) Barcha qatorlar
- B) id=5 bo'lgan qator(lar)
- C) 5 ta qator
- D) Hech qanday qator

**42. WHERE age BETWEEN 18 AND 25; nima bildiradi?**
- A) 18 va 25 dan tashqari
- B) 18 dan 25 gacha (18 va 25 ham kiritilgan)
- C) Faqat 18
- D) Faqat 25

**43. UPDATE da SET so'zidan keyin nima keladi?**
- A) Jadval nomi
- B) Ustun = yangi_qiymat
- C) WHERE sharti
- D) SELECT buyrug'i

**44. WHERE name IS NULL; qanday qatorlarni topadi?**
- A) name = 0
- B) name = ""
- C) name ustuni NULL bo'lgan qatorlar
- D) Barcha qatorlar

**45. DELETE va DROP farqi nimada?**
- A) Farqi yo'q
- B) DELETE ma'lumotni, DROP strukturani o'chiradi
- C) DELETE tezroq
- D) DROP yangilash uchun

## LIMIT va ORDER BY (46-55)

**46. LIMIT 10 nima qiladi?**
- A) 10 ta jadval yaratadi
- B) Natijalarni 10 ta qatorga cheklaydi
- C) 10 ta ustun ko'rsatadi
- D) 10 marta takrorlaydi

**47. ORDER BY age ASC; qanday tartiblaydi?**
- A) Tasodifiy
- B) O'sish tartibida (kichikdan kattaga)
- C) Kamayish tartibida
- D) Tartiblamaydi

**48. ORDER BY age DESC; nima qiladi?**
- A) Yoshni o'chiradi
- B) Kamayish tartibida tartiblaydi (kattadan kichikka)
- C) O'sish tartibida tartiblaydi
- D) Avgustni ko'rsatadi

**49. SELECT * FROM users ORDER BY name LIMIT 5; qanday ishlaydi?**
- A) Birinchi 5 ta foydalanuvchini ko'rsatadi
- B) Nom bo'yicha tartiblangan birinchi 5 ta foydalanuvchini ko'rsatadi
- C) 5 ta tasodifiy foydalanuvchini ko'rsatadi
- D) Xatolik beradi

**50. LIMIT va OFFSET birgalikda qanday ishlatiladi?**
- A) LIMIT 10 OFFSET 5 - 5 ta qatorni o'tkazib, keyingi 10 ta ko'rsatadi
- B) LIMIT 10 OFFSET 5 - 10 ta o'tkazib, 5 ta ko'rsatadi
- C) Birgalikda ishlatilmaydi
- D) Bir xil vazifani bajaradi

**51. ORDER BY ning default (asosiy) tartibi qanday?**
- A) DESC
- B) ASC
- C) RANDOM
- D) NULL

**52. Bir nechta ustun bo'yicha tartiblash uchun qanday yoziladi?**
- A) ORDER BY age, name
- B) ORDER BY age AND name
- C) SORT BY age, name
- D) ORDER age, name

**53. LIMIT 1 odatda nima uchun ishlatiladi?**
- A) Barcha ma'lumotlarni ko'rsatish
- B) Faqat bitta (birinchi) natijani olish
- C) Oxirgi natijani olish
- D) Ma'lumotni o'chirish

**54. SELECT * FROM users ORDER BY age DESC LIMIT 3; nima qaytaradi?**
- A) Eng yosh 3 foydalanuvchini
- B) Eng katta (yoshi) 3 foydalanuvchini
- C) Tasodifiy 3 foydalanuvchini
- D) Birinchi 3 foydalanuvchini

**55. OFFSET 0 LIMIT 10 va faqat LIMIT 10 o'rtasida farq bormi?**
- A) Ha, katta farq bor
- B) Yo'q, bir xil natija
- C) OFFSET 0 xatolik beradi
- D) LIMIT 10 ishlamaydi

## CHECK va DEFAULT (56-65)

**56. CHECK cheklov nima uchun ishlatiladi?**
- A) Ma'lumotni tekshirish va shartga mos qiymatlarni qabul qilish
- B) Jadvalni o'chirish
- C) Ma'lumotni yangilash
- D) Jadval nomini tekshirish

**57. DEFAULT nima qiladi?**
- A) Qiymat berilmasa, avtomatik qiymat beradi
- B) Ma'lumotni o'chiradi
- C) Jadvalni yaratadi
- D) Shartni tekshiradi

**58. Quyidagi CHECK cheklov to'g'rimi?**
```sql
CREATE TABLE products (
    price REAL CHECK(price > 0)
);
```
- A) To'g'ri, narx musbat bo'lishi kerak
- B) Xato, CHECK ishlatilmaydi
- C) Xato, sintaksis noto'g'ri
- D) To'g'ri, lekin price manfiy bo'lishi mumkin

**59. DEFAULT 0 qachon qo'llaniladi?**
- A) Har doim
- B) Qiymat berilmaganda
- C) Qiymat berilganda
- D) Hech qachon

**60. CHECK va NOT NULL birgalikda ishlatilishi mumkinmi?**
- A) Yo'q, bitta cheklov
- B) Ha, ikkalasi ham qo'llanilishi mumkin
- C) Faqat CHECK ishlatiladi
- D) Faqat NOT NULL ishlatiladi

**61. Quyidagi jadvalda DEFAULT qiymat qanday ishlaydi?**
```sql
CREATE TABLE users (
    status TEXT DEFAULT 'active'
);
INSERT INTO users (id) VALUES (1);
```
- A) status NULL bo'ladi
- B) status 'active' bo'ladi
- C) Xatolik beradi
- D) status bo'sh qoladi

**62. CHECK(age >= 0 AND age <= 120) nimani ta'minlaydi?**
- A) Yosh har qanday bo'lishi mumkin
- B) Yosh 0 dan 120 gacha bo'lishi kerak
- C) Yosh faqat 0 yoki 120
- D) Yosh manfiy bo'lishi mumkin

**63. DEFAULT CURRENT_TIMESTAMP nima qiladi?**
- A) Hozirgi sanani va vaqtni avtomatik beradi
- B) Foydalanuvchi nomini beradi
- C) Tasodifiy son beradi
- D) NULL beradi

**64. CHECK cheklov buzilsa nima bo'ladi?**
- A) Ma'lumot saqlanadi
- B) Xatolik chiqadi va ma'lumot saqlanmaydi
- C) Ogohlantirish beradi, lekin saqlaydi
- D) DEFAULT qiymat beriladi

**65. Quyidagi CHECK cheklov mantiqan to'g'rimi?**
```sql
CHECK(price > 0 OR price = -1)
```
- A) Yo'q, mantiqsiz
- B) Ha, narx musbat yoki -1 (maxsus holat) bo'lishi mumkin
- C) Xato, OR ishlatilmaydi
- D) Ha, lekin ishlamaydi

## GROUP BY va HAVING (66-80)

**66. GROUP BY nima uchun ishlatiladi?**
- A) Qatorlarni guruhlash va har guruh uchun agregat hisoblash
- B) Jadvalni o'chirish
- C) Yangi ustun qo'shish
- D) Ma'lumotni yangilash

**67. COUNT(*) nima qiladi?**
- A) Ustunlar sonini sanaydi
- B) Qatorlar sonini sanaydi
- C) Qiymatlarni qo'shadi
- D) O'rtacha qiymatni topadi

**68. AVG(salary) qaysi agregat funktsiya?**
- A) Summani hisoblaydi
- B) O'rtacha qiymatni hisoblaydi
- C) Maksimumni topadi
- D) Minimumni topadi

**69. SUM(amount) nima qiladi?**
- A) Qatorlarni sanaydi
- B) Qiymatlarni qo'shib, summani hisoblaydi
- C) O'rtachani topadi
- D) Eng katta qiymatni topadi

**70. MAX(price) nimani qaytaradi?**
- A) Eng kichik qiymat
- B) Eng katta qiymat
- C) O'rtacha qiymat
- D) Barcha qiymatlar

**71. MIN(age) nimani topadi?**
- A) Eng katta yosh
- B) Eng kichik yosh
- C) O'rtacha yosh
- D) Yoshlar soni

**72. GROUP BY dan keyin HAVING nima uchun ishlatiladi?**
- A) Guruhlarni filtrlash
- B) Qatorlarni qo'shish
- C) Jadvalni yaratish
- D) Ma'lumotni o'chirish

**73. WHERE va HAVING o'rtasidagi asosiy farq nima?**
- A) Farqi yo'q
- B) WHERE - guruhlanishdan oldin, HAVING - guruhlanishdan keyin filtrlaydi
- C) HAVING tezroq
- D) WHERE guruhlar bilan ishlamaydi

**74. Quyidagi so'rov nima qiladi?**
```sql
SELECT city, COUNT(*) FROM users GROUP BY city;
```
- A) Barcha shaharlarni ko'rsatadi
- B) Har bir shahardagi foydalanuvchilar sonini ko'rsatadi
- C) Faqat bitta shaharni ko'rsatadi
- D) Xatolik beradi

**75. HAVING COUNT(*) > 5 nima bildiradi?**
- A) Barcha guruhlar
- B) 5 tadan ortiq elementli guruhlar
- C) 5 ta guruh
- D) Birinchi 5 ta guruh

**76. SELECT AVG(price), category FROM products GROUP BY category; to'g'rimi?**
- A) To'g'ri
- B) Xato, SELECT ro'yxatidagi barcha ustunlar GROUP BY da bo'lishi yoki agregat bo'lishi kerak
- C) Xato, AVG ishlatilmaydi
- D) To'g'ri, lekin ishlashi shart emas

**77. Agregat funktsiyasiz GROUP BY ma'nosi bormi?**
- A) Ha, ma'nosi katta
- B) Texnik jihatdan ishlaydi, lekin odatda agregat bilan ishlatiladi
- C) Yo'q, xatolik beradi
- D) Ha, lekin faqat COUNT bilan

**78. SELECT COUNT(DISTINCT city) FROM users; nima qiladi?**
- A) Barcha qatorlarni sanaydi
- B) Noyob shaharlar sonini sanaydi
- C) Har bir shahardagi foydalanuvchilarni sanaydi
- D) Xatolik beradi

**79. Quyidagi so'rov natijasi nima?**
```sql
SELECT department, MAX(salary) FROM employees GROUP BY department HAVING MAX(salary) > 50000;
```
- A) Barcha bo'limlar
- B) Maksimal maosh 50000 dan yuqori bo'lgan bo'limlar va ularning maksimal maoshlari
- C) Faqat maoshlar
- D) Xatolik

**80. GROUP BY da bir nechta ustun bo'yicha guruhlash mumkinmi?**
- A) Yo'q, faqat bitta ustun
- B) Ha, vergul bilan ajratib yoziladi
- C) Ha, lekin faqat 2 ta ustun
- D) Yo'q, xatolik beradi

## FOREIGN KEY va ON DELETE/UPDATE (81-90)

**81. FOREIGN KEY nima?**
- A) Birlamchi kalit
- B) Boshqa jadvaldagi PRIMARY KEY ga havola qiluvchi ustun
- C) Matn ma'lumoti
- D) Raqam ma'lumoti

**82. FOREIGN KEY nima uchun ishlatiladi?**
- A) Jadvallarni bog'lash va ma'lumotlar butunligini ta'minlash
- B) Jadvalni o'chirish
- C) Yangi jadval yaratish
- D) Ma'lumotni yangilash

**83. ON DELETE CASCADE nima qiladi?**
- A) O'chirish taqiqlanadi
- B) Asosiy qator o'chirilsa, bog'liq qatorlar ham o'chiriladi
- C) Hech narsa qilmaydi
- D) Faqat ogohlantirish beradi

**84. ON DELETE SET NULL nima demak?**
- A) O'chirish mumkin emas
- B) Asosiy qator o'chirilsa, tashqi kalitlar NULL ga aylanadi
- C) Barcha qatorlar o'chiriladi
- D) Hech narsa o'zgarmaydi

**85. ON UPDATE RESTRICT nima bildiradi?**
- A) Har qanday yangilashga ruxsat beradi
- B) Bog'liq qatorlar mavjud bo'lsa, yangilanishni taqiqlaydi
- C) Avtomatik yangilaydi
- D) NULL qiladi

**86. FOREIGN KEY cheklovi buzilsa nima bo'ladi?**
- A) Ma'lumot saqlanadi
- B) Xatolik chiqadi
- C) Ogohlantirish beradi
- D) Avtomatik tuzatadi

**87. ON DELETE NO ACTION va ON DELETE RESTRICT o'rtasidagi farq?**
- A) Katta farq bor
- B) Amalda bir xil, ikkalasi ham o'chirishni taqiqlaydi
- C) NO ACTION ruxsat beradi
- D) RESTRICT tezroq

**88. Quyidagi FOREIGN KEY to'g'ri yozilganmi?**
```sql
CREATE TABLE orders (
    user_id INTEGER,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```
- A) To'g'ri
- B) Xato, FOREIGN KEY sintaksisi noto'g'ri
- C) Xato, REFERENCES ishlamaydi
- D) To'g'ri, lekin ishlamaydi

**89. ON UPDATE CASCADE nima qiladi?**
- A) Yangilanish taqiqlanadi
- B) Asosiy kalitdagi qiymat o'zgarsa, tashqi kalitlar ham avtomatik yangilanadi
- C) Barcha qatorlar yangilanadi
- D) NULL qilinadi

**90. FOREIGN KEY bo'lmagan jadvallarda muammo bormi?**
- A) Ha, jadval yaratilmaydi
- B) Yo'q, lekin ma'lumotlar butunligini qo'lda ta'minlash kerak
- C) Ha, xatolik chiqadi
- D) Yo'q, FOREIGN KEY shart

## JOIN (91-100)

**91. INNER JOIN nima qiladi?**
- A) Barcha qatorlarni ko'rsatadi
- B) Faqat ikkala jadvalda ham mos qatorlar bo'lgan ma'lumotlarni qaytaradi
- C) Birinchi jadvalning barcha qatorlarini ko'rsatadi
- D) Ikkinchi jadvalning barcha qatorlarini ko'rsatadi

**92. LEFT JOIN nima qiladi?**
- A) O'ng jadvalning barcha qatorlari
- B) Chap jadvalning barcha qatorlari va o'ng jadvaldagi mos qatorlar
- C) Faqat mos qatorlar
- D) Hech qanday qator

**93. RIGHT JOIN va LEFT JOIN o'rtasidagi farq?**
- A) Farqi yo'q
- B) RIGHT JOIN o'ng jadvalni, LEFT JOIN chap jadvalni "asosiy" deb hisoblaydi
- C) RIGHT JOIN tezroq
- D) LEFT JOIN ko'proq qator qaytaradi

**94. Quyidagi INNER JOIN to'g'rimi?**
```sql
SELECT users.name, orders.amount 
FROM users 
INNER JOIN orders ON users.id = orders.user_id;
```
- A) To'g'ri
- B) Xato, ON shartida ustunlar noto'g'ri
- C) Xato, INNER JOIN sintaksisi noto'g'ri
- D) Xato, SELECT da jadval nomlari kerak emas

**95. LEFT JOIN da o'ng jadvaldan mos qator topilmasa nima bo'ladi?**
- A) Qator ko'rsatilmaydi
- B) O'ng jadvaldagi ustunlar uchun NULL qiymat qaytariladi
- C) Xatolik chiqadi
- D) Bo'sh string qaytariladi

**96. JOIN siz bir nechta jadvaldan ma'lumot olish mumkinmi?**
- A) Ha, doim
- B) Yo'q, JOIN kerak
- C) Ha, lekin murakkab va samarasiz (Kartezian ko'paytma)
- D) Faqat 2 ta jadval uchun

**97. INNER JOIN va WHERE bir xil ishni qila oladimi?**
- A) Yo'q, hech qachon
- B) Ba'zi hollarda, lekin JOIN aniqroq va samaraliroq
- C) Ha, har doim bir xil
- D) Yo'q, JOIN faqat o'chirish uchun

**98. Quyidagi LEFT JOIN nima qaytaradi?**
```sql
SELECT * FROM students LEFT JOIN grades ON students.id = grades.student_id;
```
- A) Faqat bahosi bor talabalar
- B) Barcha talabalar, bahosi bo'lmasa NULL
- C) Faqat baholar
- D) Hech narsa

**99. JOIN da ON va WHERE farqi nimada?**
- A) Farqi yo'q
- B) ON - jadvallarni qanday bog'lashni, WHERE - natijalarni qanday filtrlashni bildiradi
- C) WHERE ishlatilmaydi
- D) ON faqat INNER JOIN da

**100. Bir jadvalning o'ziga JOIN qilish (self-join) mumkinmi?**
- A) Yo'q, xatolik
- B) Ha, mumkin (masalan: xodimlar va ularning rahbarlari)
- C) Faqat LEFT JOIN da
- D) Faqat RIGHT JOIN da

---


**Eslatma:** Test savollari SQL (SQLite) asosida tuzilgan bo'lib, ma'lumotlar bazasi bilan ishlashning asosiy ko'nikmalarini tekshiradi. Har bir savol amaliy bilimlarni mustahkamlash uchun mo'ljallangan.
