# Монгол Хувцас — Үндэсний хувцасны SPA онлайн дэлгүүр

Монгол үндэсний хувцасны танилцуулга, каталог, хайлт/ангилал, дэлгэрэнгүй мэдээлэл, сагс болон захиалгын демо урсгалтай Single Page Application.

## Ашигласан технологи
- HTML5, JavaScript ES Modules
- Bulma CSS + SCSS
- JSON өгөгдлийн сан
- Hash-based SPA Router
- localStorage (сагсны мэдээлэл)
- Font Awesome дүрс

## Ажиллуулах
1. VS Code дээр `mnhuvtsas` хавтсыг нээнэ.
2. Terminal дээр `npm install` ажиллуулна.
3. `npm run sass` командаар SCSS-ийг CSS болгон хөрвүүлнэ.
4. `src/index.html` файлыг Live Server-ээр нээнэ.
   - Эсвэл `src` хавтсанд `python -m http.server 8000` ажиллуулаад `http://localhost:8000` хаягаар орно.

## Үндсэн боломжууд
- Нүүр хуудас, онцлох бүтээгдэхүүн
- Бүтээгдэхүүний каталог, нэр/нутаг дэвсгэрээр хайлт
- Ангиллаар шүүх (дээл, гутал, малгай, дагалдах)
- Бүтээгдэхүүний дэлгэрэнгүй хуудас
- Сагсанд нэмэх, тоо ширхэг өөрчлөх, устгах, хоослох
- Демо захиалга баталгаажуулах
- Сагсны төлөвийг localStorage-д хадгалах
- Хуудас солиход бүтэн дахин ачаалахгүй SPA routing
- Дээд хэсэгт системийн огноо/цаг болон GitHub хэрэглэгчийн нэршил харуулах

## GitHub
Эхний ажлын баримтад ашигласан GitHub хэрэглэгчийн профайл: https://github.com/orgilid
Шинэ repository-г GitHub дээр `mongol-khuvtsas-spa` нэрээр үүсгээд дараах командаар холбоно:

```bash
git init
git add .
git commit -m "Монгол үндэсний хувцасны SPA"
git branch -M main
git remote add origin https://github.com/orgilid/mongol-khuvtsas-spa.git
git push -u origin main
```

> Анхаарах нь: repository-г GitHub дээр үүсгэж push хийсний дараа дээрх repository URL бодитоор нээгдэнэ. Одоогоор профайлын холбоосыг өгсөн.
