# Goranboy şəhər 4 nömrəli tam orta ümumtəhsil məktəbi - İnzibati heyət paneli

Məktəb rəhbərləri üçün idarəetmə paneli. Layihə statik saytdır (GitHub Pages), məlumatlar isə **Firebase (Firestore)** bazasında saxlanılır ki, bütün rəhbərlər eyni məlumatı görsün.

Fayllar:
- `index.html`: panelin özü
- `firebase-config.js`: Firebase bağlantı ayarları (siz dolduracaqsınız)
- `firestore.rules`: bazanın təhlükəsizlik qaydaları (Firebase-ə yapışdırılır)

## 1. Firebase qurulumu (bir dəfə, təxminən 15 dəqiqə)

1. https://console.firebase.google.com -> **Add project** -> ad verin (məs. `mekteb-paneli`), Google Analytics-i söndürün.
2. **Build -> Firestore Database -> Create database** -> **Production mode** -> region seçin (Avropa) -> **Enable**.
3. **Build -> Authentication -> Get started -> Sign-in method -> Email/Password -> Enable**.
4. **Authentication -> Users -> Add user** ilə 8 istifadəçi yaradın (e-poçt + şifrə, şifrə ən azı 6 simvol):

| Rəhbər | E-poçt (giriş adı bundan əvvəlki hissədir) |
|---|---|
| Direktor | direktor@mekteb.local |
| Təlim-tərbiyə müavini | muavin@mekteb.local |
| Psixoloq | psixoloq@mekteb.local |
| Təşkilatçı | teskilatci@mekteb.local |
| Təsərrüfat müdiri | teserrufat@mekteb.local |
| Uşaq birliyi rəhbəri | ubrehber@mekteb.local |
| Kargüzar | karguzar@mekteb.local |
| Kitabxanaçı | kitabxana@mekteb.local |

   Rəhbərlər panelə yalnız `direktor`, `muavin` kimi giriş adı və şifrə ilə daxil olurlar. Şifrəni siz təyin edib rəhbərə çatdırırsınız.
5. **Firestore Database -> Rules** sekmesində mövcud mətni silib `firestore.rules` faylının məzmununu yapışdırın -> **Publish**.
6. **Project settings (diş çarxı) -> General -> Your apps -> Web (`</>`)** -> tətbiqi qeydiyyatdan keçirin -> göstərilən `firebaseConfig` dəyərlərini `firebase-config.js` faylına köçürün.
7. **Authentication -> Settings -> Authorized domains -> Add domain**: `GITHUB_ADINIZ.github.io`

## 2. GitHub-a yerləşdirmə

1. github.com -> **New repository** (`mekteb-paneli`, Public) -> **uploading an existing file** -> `index.html`, `firebase-config.js`, `firestore.rules`, `README.md`, `.nojekyll` fayllarını yükləyin.
2. **Settings -> Pages -> Source: Deploy from a branch -> main / (root) -> Save**.
3. Panel `https://GITHUB_ADINIZ.github.io/mekteb-paneli/` ünvanında açılır.

## 3. İlk istifadə

1. `direktor` kimi daxil olun, **Şagirdlər** sekmesindən şagird siyahısını (`shagirdler.txt` və ya Excel) **bir dəfə** yükləyin. Siyahı bazada saxlanılır və hamı üçün görünür.
2. Hər rəhbər öz giriş adı və şifrəsi ilə daxil olur. Hər kəs yalnız öz bölmələrini görür.

## Təhlükəsizlik və məxfilik

- Repo ictimaidir, amma **şagird məlumatı repoda yoxdur**, yalnız Firebase bazasındadır. Baza daxil olmamış şəxs üçün bağlıdır.
- Firebase `apiKey` gizli açar deyil, kodda görünməsi normaldır. Qoruma Firebase Authentication və `firestore.rules` ilədir.
- Bölmələr arası ayrılıq panelin interfeysindədir. Daxil olmuş rəhbər texniki üsulla bazadakı başqa məlumatlara baxa bilər. Çox həssas məlumat üçün qaydalar sərtləşdirilməlidir.
- Məlumatlar Google serverlərində saxlanılır. Şagird şəxsi məlumatlarının bu cür saxlanılması üçün məktəb və təhsil idarəsinin qaydalarına baxın.
- `shagirdler.txt` / `shagirdler.xlsx` fayllarını repoya **yükləməyin**.

## Texniki qeyd

PDF, Excel və Firebase üçün kitabxanalar (`html2canvas`, `jsPDF`, `SheetJS`, Firebase SDK) CDN-dən yüklənir, internet lazımdır. `firebase-config.js` boş qalsa, panel yalnız həmin brauzerdə işləyən yerli rejimdə açılır.
