# HUMAN BODY 3D — Interaktiv anatomiya platformasi

## Ishga tushirish (VS Code)
1. ZIP arxivni oching va `HUMAN-BODY-3D` papkasini VS Code'da oching.
2. Node.js 18+ o'rnatilgan bo'lishi kerak.
3. Terminalda:
   ```bash
   npm install
   npm start
   ```
4. Brauzerda `http://localhost:3000` ni oching.

Rivojlantirish uchun: `npm run dev`

## Imkoniyatlar
- Erkak va ayol organizmi rejimlari, reproduktiv organlar alohida.
- Three.js yordamida sichqoncha bilan aylantiriladigan va yaqinlashtiriladigan 3D sxematik tana.
- 15 ta organ profili: nomi, lotincha nomi, tizimi, vazifalari, tuzilishi, joylashuvi va klinik umumiy izoh.
- Tizimlar bo'yicha filtr va organ qidiruvi.
- Anatomiyaga oid 5 savolli quiz.
- Eslatmalarni Express API orqali saqlash va o'chirish.
- Responsive dizayn, dark/light rejim.

## Texnik tarkib
- `server.js` — Express server va REST API.
- `data/organs.json` — anatomik ma'lumotlar.
- `data/notes.json` — eslatmalar.
- `public/index.html`, `styles.css`, `app.js` — frontend.

## Muhim cheklov
3D tana va organlar ushbu versiyada organlarni bosib tanlashni ko'rsatish uchun yaratilgan soddalashtirilgan sxematik model. U yuqori aniqlikdagi anatomik atlas, klinik 3D model yoki jarrohlik rejalashtirish vositasi emas. Shifokorlar uchun klinik maqsadda foydalanishdan oldin barcha matnlar mutaxassislar tomonidan tekshirilishi, manbalar qo'shilishi va litsenziyalangan yuqori aniqlikdagi 3D modellar bilan almashtirilishi kerak. Sayt tashxis yoki davolash tavsiyasi bermaydi.

## API
- `GET /api/health`
- `GET /api/organs`
- `GET /api/notes`
- `POST /api/notes` JSON: `{ "title": "...", "body": "...", "organId": "heart" }`
- `DELETE /api/notes/:id`

Ushbu demo server ommaviy joylashtirish uchun autentifikatsiya, xavfsizlik sozlamalari va doimiy ma'lumotlar bazasi bilan kuchaytirilishi kerak. Three.js CDN va Google Fonts uchun internet talab qilinadi.
