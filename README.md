# Хаан Тариа — тооллого ба ирцийн программ

Ажилтнууд claude.ai эрхгүй, PIN кодоор нэвтэрдэг хувилбар. Firebase (үнэгүй Spark багц) дээр өгөгдөл хадгална, GitHub Pages дээр байрлана.

## Тохиргоо (нэг удаа, 15 орчим минут)

### 1. Firebase төсөл
1. https://console.firebase.google.com → **Create a project** → нэр: `khaan-taria` (Google Analytics хэрэггүй).
2. **Build → Firestore Database → Create database** → байршил `asia-east2` (Hong Kong) эсвэл ойрын → **Production mode**.
3. **Firestore → Rules** таб → `firestore.rules` файлын агуулгыг бүтнээр нь хуулж тавина → `ТАНЫ_GMAIL@gmail.com`-г өөрийн Gmail-ээр солино → **Publish**.
4. **Build → Authentication → Get started** → **Sign-in method**:
   - **Anonymous** → Enable → Save
   - **Google** → Enable → support email-ээ сонгоно → Save
5. **Authentication → Settings → Authorized domains → Add domain** → `odkhuu190819-dev.github.io`
6. **Project settings (араа) → Your apps → `</>` (Web)** → нэр `app` → Register. Гарч ирэх `firebaseConfig`-ийн утгуудыг `config.js` файлд хуулна.

### 2. GitHub Pages
1. https://github.com/new → нэр `khaan-taria-app` → **Public** → Create.
2. **Add file → Upload files** → `index.html`, `config.js` хоёрыг чирж оруулаад **Commit**.
3. **Settings → Pages → Branch: main / (root) → Save**. 1-2 минутын дараа: `https://odkhuu190819-dev.github.io/khaan-taria-app/`

### 3. Эхлэх
1. Холбоосоо нээгээд **Удирдагчаар Google-ээр нэвтрэх**.
2. **Ирц → Ажилтнууд ба чеклист**: ажилтан бүрийг нэмж PIN код өгнө.
3. **Ирц → QR код**: байршил бүрийн кодыг үүсгэж хэвлэнэ.
4. **Удирдлага**: BAAZ-ийн тооллогын загварыг оруулж тооллого эхлүүлнэ.
5. Ажилтан холбоосыг утсандаа нээгээд нэр + PIN-ээр нэг удаа нэвтэрнэ.

## Анхаарах
- Firebase-ийн үнэгүй хязгаар: өдөрт 50 000 унших, 20 000 бичих. 10 хүний тооллогод хангалттай.
- Сэлфи зураг жижигрүүлж Firestore-д хадгалагдана (Storage хэрэггүй, төлбөргүй).
- `config.js` дахь түлхүүрүүд нууц биш; хамгаалалтыг `firestore.rules` хийнэ.
