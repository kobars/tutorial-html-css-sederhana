# Latihan: Membuat Clone Website MANGA Plus

**Topik:** External CSS, CSS Reset, box model, font stack, linear-gradient, viewport units, utility classes, @keyframes, semantic HTML, position sticky, z-index, Flexbox, CSS Grid, float, clearfix, position relative/absolute, object-fit, box-shadow, rgba(), pseudo-class :hover, transition, responsive @media queries, CSS Specificity

**File yang dibuat:** `index.html`, `global.css`, `header.css`, `content.css`, `footer.css`

## Langkah

1. Buat folder `mangaplus-clone` dan 5 file kosong di dalamnya:

```
mangaplus-clone/
├── index.html
├── global.css
├── header.css
├── content.css
└── footer.css
```

2. Tulis skeleton HTML di `index.html`:

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>MANGA Plus by SHUEISHA - Updates</title>
    <link rel="stylesheet" href="global.css" />
    <link rel="stylesheet" href="header.css" />
    <link rel="stylesheet" href="content.css" />
    <link rel="stylesheet" href="footer.css" />
</head>

<body>
</body>

</html>
```

3. Buka file `global.css`. Kita akan menulis styling global langkah per langkah.

**3a.** Tambahkan komentar header file. Komentar ini menjelaskan tujuan file — memisahkan CSS ke beberapa file membuat kode lebih mudah diatur dan di-maintain:

```css
/* Global Styles */
/* File ini berisi seluruh styling yang bersifat global digunakan untuk semua elemen di semua halaman */
/* Pemisahan ini dilakukan supaya mudah untuk diatur, dimaintain dan juga menemukan style mana yang "menimpa" satu sama lain */
```

**3b.** Tambahkan **CSS Reset** menggunakan universal selector (`*`). Reset ini menghapus default margin dan padding browser dari semua elemen. Properti `box-sizing: border-box` mengubah perhitungan ukuran elemen sehingga padding dan border termasuk di dalam `width`/`height`:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

**3c.** Style elemen `body`. Kita menggunakan **font stack** — daftar font yang dicoba berurutan oleh browser. `linear-gradient` membuat background gradasi dari atas ke bawah, dan `min-height: 100vh` (viewport height) memastikan body minimal setinggi layar:

```css
body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Roboto",
        "Helvetica Neue", Arial, sans-serif;
    background: linear-gradient(to bottom, #1a1a1a 0%, #252525 100%);
    color: #333;
    line-height: 1.6;
    min-height: 100vh;
}
```

**3d.** Tambahkan **utility class** `.clearfix`. Teknik `overflow: hidden` memaksa parent element untuk memperhitungkan tinggi child element yang di-float — nanti akan dipakai di `.info-notice`:

```css
.clearfix {
    overflow: hidden;
}
```

**3e.** Tambahkan tiga utility class lainnya untuk pengaturan teks dan visibility:

```css
.text-uppercase {
    text-transform: uppercase;
}

.text-center {
    text-align: center;
}

.hidden {
    display: none;
}
```

**3f.** Terakhir, buat **CSS animation** menggunakan `@keyframes`. Animasi `fadeIn` mengubah opacity dari 0 (transparan) ke 1 (solid), yang nanti dipakai untuk efek muncul sidebar:

```css
@keyframes fadeIn {
    from {
        opacity: 0;
    }

    to {
        opacity: 1;
    }
}
```

4. Tambahkan HTML header di dalam `<body>` pada `index.html`. Kita akan membangunnya bagian per bagian.

**4a.** Mulai dengan elemen `<header>` dan div container. `<header>` adalah **semantic HTML** yang menandakan bagian atas halaman. Atribut `id="main-header"` nanti dipakai untuk styling yang membutuhkan specificity lebih tinggi:

```html
<header class="header" id="main-header">
    <div class="container">
```

**4b.** Di dalam `.container`, tambahkan div logo. Elemen `<img>` memuat logo dari URL external. Atribut `onerror` adalah inline JavaScript sebagai fallback — jika gambar gagal dimuat, gambar disembunyikan dan `<span>` teks ditampilkan:

```html
        <div class="logo">
            <img src="https://mangaplus.shueisha.co.jp/assets/logo.svg" alt="MANGA Plus"
                onerror="this.style.display='none'; this.nextElementSibling.style.display='block';" />
            <span class="logo-text">MANGA Plus</span>
        </div>
```

**4c.** Setelah logo, tambahkan navigasi `<nav>`. Link pertama mendapat class tambahan `active` untuk menandakan halaman aktif. Semua `href` menggunakan `#` karena ini hanya mockup:

```html
        <nav class="nav">
            <a href="#" class="nav-link active">Updates</a>
            <a href="#" class="nav-link">Featured</a>
            <a href="#" class="nav-link">Ranking</a>
            <a href="#" class="nav-link">Manga List</a>
            <a href="#" class="nav-link">Creators</a>
            <a href="#" class="nav-link">Favorites</a>
            <a href="#" class="nav-link">About Us</a>
        </nav>
```

**4d.** Terakhir, tambahkan header actions berisi language selector dan tombol account, lalu tutup `.container` dan `<header>`:

```html
        <div class="header-actions">
            <select class="language-selector">
                <option>EN</option>
                <option>ES</option>
                <option>TH</option>
            </select>
            <button class="account-btn">Account</button>
        </div>
    </div>
</header>
```

5. Buka file `header.css`. Kita akan menulis styling header bertahap.

**5a.** Tambahkan komentar header file:

```css
/* Header Styles */
/* File ini berisi seluruh styling untuk header */
/* Pemisahan ini dilakukan supaya mudah untuk diatur, dimaintain dan juga menemukan style mana yang "menimpa" satu sama lain */
```

**5b.** Style `.header`. Properti `position: sticky` dengan `top: 0` membuat header "menempel" di atas saat di-scroll. `z-index: 1000` memastikan header selalu berada di layer paling atas. `box-shadow` menggunakan `rgba()` (red, green, blue, alpha) untuk bayangan semi-transparan:

```css
.header {
    background-color: #1a1a1a;
    color: #fff;
    padding: 0;
    position: sticky;
    top: 0;
    z-index: 1000;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}
```

**5c.** Tambahkan border bawah untuk `#main-header` menggunakan **ID selector**. Perhatikan kita menggunakan `#` (ID), bukan `.` (class) — ini penting untuk CSS Specificity yang dibahas di langkah 17:

```css
#main-header {
    border-bottom: 2px solid rgba(255, 51, 102, 0.3);
}
```

**5d.** Style container di dalam header menggunakan **Flexbox**. `display: flex` menyusun children secara horizontal. `align-items: center` rata tengah vertikal. `justify-content: space-between` mendistribusikan ruang kosong di antara children:

```css
.header .container {
    max-width: 1400px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 20px;
    height: 60px;
}
```

**5e.** Style logo dan gambar logo. `.logo` juga menggunakan flexbox untuk menyusun gambar dan teks secara horizontal:

```css
.logo {
    display: flex;
    align-items: center;
    font-size: 20px;
    font-weight: bold;
    color: #fff;
}

.logo img {
    height: 32px;
    margin-right: 10px;
}
```

**5f.** Style `.logo-text` — teks fallback yang awalnya tersembunyi (`display: none`). Teks ini hanya muncul ketika JavaScript `onerror` mengubahnya menjadi `display: block`:

```css
.logo-text {
    display: none;
    color: #ff3366;
    font-weight: 800;
    letter-spacing: -0.5px;
}
```

**5g.** Style navigasi. `gap: 25px` memberi jarak antar link tanpa perlu margin:

```css
.nav {
    display: flex;
    gap: 25px;
    align-items: center;
}
```

**5h.** Style `.nav-link`. Properti `transition` membuat perubahan properti `color` berlangsung halus selama 0.3 detik. `position: relative` disiapkan untuk kemungkinan positioning child element:

```css
.nav-link {
    color: #ccc;
    text-decoration: none;
    font-size: 14px;
    font-weight: 500;
    transition: color 0.3s ease;
    padding: 8px 0;
    position: relative;
}
```

**5i.** Tambahkan **pseudo-class** `:hover` untuk efek saat mouse hover, dan style untuk `.nav-link.active` dengan border bawah pink sebagai indikator halaman aktif:

```css
.nav-link:hover {
    color: #fff;
}

.nav-link.active {
    color: #fff;
    font-weight: 600;
    border-bottom: 3px solid #ff3366;
    border-radius: 2px 2px 0 0;
}
```

**5j.** Style `.header-actions` sebagai flex container:

```css
.header-actions {
    display: flex;
    align-items: center;
    gap: 15px;
}
```

**5k.** Style dropdown `.language-selector` beserta hover state-nya. `cursor: pointer` mengubah kursor menjadi bentuk tangan saat di-hover:

```css
.language-selector {
    background-color: #2a2a2a;
    color: #fff;
    border: 1px solid #404040;
    padding: 6px 12px;
    border-radius: 4px;
    font-size: 13px;
    cursor: pointer;
    transition: background-color 0.3s ease;
}

.language-selector:hover {
    background-color: #333;
}
```

**5l.** Style tombol `.account-btn`. Perhatikan `transition` yang menggunakan dua properti sekaligus: `background-color` dan `transform`. Hover state menggunakan `transform: translateY(-1px)` untuk efek tombol "terangkat" sedikit:

```css
.account-btn {
    background-color: #ff3366;
    color: #fff;
    border: none;
    padding: 8px 20px;
    border-radius: 4px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    transition: background-color 0.3s ease, transform 0.2s ease;
}

.account-btn:hover {
    background-color: #ff1a4d;
    transform: translateY(-1px);
}
```

6. Tambahkan HTML info-notice setelah `</header>`, masih di dalam `<body>` pada `index.html`:

```html
<main class="main-content">
    <div class="info-notice clearfix">
        <div class="notice-icon"></div>
        <div class="notice-text">
            <strong>New chapters every week!</strong> Check back regularly for the latest updates from your favorite
            series. Don't miss out on exciting new releases and ongoing stories.
        </div>
    </div>
```

> **Catatan:** Tag `<main>` belum ditutup — dilanjutkan di langkah berikutnya.

7. Buka file `content.css`. Kita akan menulis styling content bertahap.

**7a.** Tambahkan komentar header file dan style `.main-content` — ini adalah wrapper utama untuk seluruh konten halaman:

```css
/* Content Styles */
/* File ini berisi seluruh styling untuk content */
/* Pemisahan ini dilakukan supaya mudah untuk diatur, dimaintain dan juga menemukan style mana yang "menimpa" satu sama lain */

.main-content {
    max-width: 1400px;
    margin: 0 auto;
    padding: 30px 20px;
}
```

**7b.** Style `.info-notice`. `border-bottom` menggunakan `rgba()` untuk warna semi-transparan. Pseudo-class `:hover` mengubah opacity border saat mouse di atasnya:

```css
.info-notice {
    background-color: #2a2a2a;
    padding: 12px 20px;
    margin-bottom: 25px;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
    border-bottom: 2px solid rgba(255, 51, 102, 0.3);
    transition: border-color 0.3s ease;
}

.info-notice:hover {
    border-bottom-color: rgba(255, 51, 102, 0.6);
}
```

**7c.** Style `.notice-icon` menggunakan **float**. `float: left` membuat ikon melayang ke kiri sehingga teks mengalir di sebelah kanannya. `border-radius: 50%` membuat elemen berbentuk lingkaran:

```css
.notice-icon {
    float: left;
    width: 18px;
    height: 18px;
    background-color: #ff3366;
    border-radius: 50%;
    margin-right: 12px;
    margin-top: 2px;
    position: relative;
}
```

**7d.** Style `.notice-text`. `overflow: hidden` pada elemen yang berdampingan dengan float membuat teks tidak wrap ke bawah ikon:

```css
.notice-text {
    color: #ccc;
    font-size: 13px;
    line-height: 1.5;
    overflow: hidden;
}

.notice-text strong {
    color: #fff;
    font-weight: 600;
    margin-right: 8px;
}
```

8. Tambahkan HTML manga-grid setelah `.info-notice`, masih di dalam `<main>` pada `index.html`. Kita akan membangunnya bagian per bagian.

**8a.** Buat `.content-wrapper` dan `.manga-grid`, lalu tambahkan **featured card** pertama. Card featured memiliki class tambahan `featured` yang nantinya membuat card ini memakan 2 kolom grid. Setiap card terdiri dari `.card-image` (gambar) dan `.card-overlay` (teks di atas gambar):

```html
    <div class="content-wrapper">
        <div class="manga-grid">
            <!-- Featured Card - Large -->
            <div class="manga-card featured">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100171/title_thumbnail_main/312232.jpg?hash=m_vhLi3GSUNLHNXwv1XUpA&expires=2145884400"
                        alt="Dandadan" />
                </div>
                <div class="card-overlay">
                    <span class="new-badge">NEW</span>
                    <h3 class="card-title">Dandadan</h3>
                    <p class="card-subtitle">Ch. 216</p>
                </div>
            </div>
```

**8b.** Sekarang tambahkan regular card. Setiap card mengikuti pola yang sama: `.manga-card` > `.card-image` > `img` + `.card-overlay`. Tambahkan tiga card berikut — perhatikan semuanya memiliki `<span class="new-badge">NEW</span>`:

```html
            <!-- Regular Cards -->
            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100328/title_thumbnail_portrait_list/357406.jpg?hash=-ThfCxlmR46hL4JZIldFHA&expires=2145884400"
                        alt="MAD" />
                </div>
                <div class="card-overlay">
                    <span class="new-badge">NEW</span>
                    <h3 class="card-title">MAD</h3>
                    <p class="card-subtitle">Ch. 036</p>
                </div>
            </div>

            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100274/title_thumbnail_portrait_list/401607.jpg?hash=0HsgO8u7g6CZPpuEB98p_g&expires=2145884400"
                        alt="Kagurabachi" />
                </div>
                <div class="card-overlay">
                    <span class="new-badge">NEW</span>
                    <h3 class="card-title">Kagurabachi</h3>
                    <p class="card-subtitle">Ch. 099</p>
                </div>
            </div>

            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100248/title_thumbnail_portrait_list/313420.jpg?hash=OncibJc7uVJuiTdPrOHeig&expires=2145884400"
                        alt="Nue's Exorcist" />
                </div>
                <div class="card-overlay">
                    <span class="new-badge">NEW</span>
                    <h3 class="card-title">Nue's Exorcist</h3>
                    <p class="card-subtitle">Ch. 121</p>
                </div>
            </div>
```

**8c.** Tambahkan dua card lagi dengan NEW badge:

```html
            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100185/title_thumbnail_portrait_list/311638.jpg?hash=PFXlTbkWx2dtFHwCaCKtaA&expires=2145884400"
                        alt="Akane-banashi" />
                </div>
                <div class="card-overlay">
                    <span class="new-badge">NEW</span>
                    <h3 class="card-title">Akane-banashi</h3>
                    <p class="card-subtitle">Ch. 181</p>
                </div>
            </div>

            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100005/title_thumbnail_portrait_list/311848.jpg?hash=h2hrMHKi-kJCkbbpuBQG0Q&expires=2145884400"
                        alt="Blue Exorcist" />
                </div>
                <div class="card-overlay">
                    <span class="new-badge">NEW</span>
                    <h3 class="card-title">Blue Exorcist</h3>
                    <p class="card-subtitle">Ch. 163</p>
                </div>
            </div>
```

**8d.** Tambahkan **banner card**. Card ini berbeda dari card biasa — memiliki class `banner` yang membuatnya memakan 3 kolom, dan TIDAK memiliki `.card-overlay`:

```html
            <div class="manga-card banner">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/top_banner/219693.jpg?hash=nbnl-faOj6IeDbQeTP2Asg&expires=2145884400"
                        alt="Live Updates" />
                </div>
            </div>
```

**8e.** Tambahkan tiga card lagi. Perhatikan bahwa card "Jujutsu Kaisen Modulo" masih memiliki NEW badge, sedangkan "Blue Box" dan "Kindergarten Wars" tidak — artinya `.card-overlay` mereka tidak memiliki `<span class="new-badge">`:

```html
            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100578/title_thumbnail_portrait_list/445822.jpg?hash=oBIN_7XC53SXQMzORl0ydQ&expires=2145884400"
                        alt="Jujutsu Kaisen Modulo" />
                </div>
                <div class="card-overlay">
                    <span class="new-badge">NEW</span>
                    <h3 class="card-title">Jujutsu Kaisen Modulo</h3>
                    <p class="card-subtitle">Ch. 009</p>
                </div>
            </div>

            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100157/title_thumbnail_portrait_list/311824.jpg?hash=OTZjVcorf8e8XMfat0p0bg&expires=2145884400"
                        alt="Blue Box" />
                </div>
                <div class="card-overlay">
                    <h3 class="card-title">Blue Box</h3>
                    <p class="card-subtitle">Ch. 185</p>
                </div>
            </div>

            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100246/title_thumbnail_portrait_list/312967.jpg?hash=uLJIKOxaqanhr2-4G5ySyA&expires=2145884400"
                        alt="Kindergarten Wars" />
                </div>
                <div class="card-overlay">
                    <h3 class="card-title">Kindergarten Wars</h3>
                    <p class="card-subtitle">Ch. 116</p>
                </div>
            </div>
```

**8f.** Tambahkan tiga card berikutnya (semua tanpa NEW badge):

```html
            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100127/title_thumbnail_portrait_list/313621.jpg?hash=0HpK9-UWS7urxNciRiGxQQ&expires=2145884400"
                        alt="Sakamoto Days" />
                </div>
                <div class="card-overlay">
                    <h3 class="card-title">Sakamoto Days</h3>
                    <p class="card-subtitle">Ch. 235</p>
                </div>
            </div>

            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100139/title_thumbnail_portrait_list/313939.jpg?hash=_7Q-7N6oXMrcA0Ze7HGTZQ&expires=2145884400"
                        alt="The Elusive Samurai" />
                </div>
                <div class="card-overlay">
                    <h3 class="card-title">The Elusive Samurai</h3>
                    <p class="card-subtitle">Ch. 225</p>
                </div>
            </div>

            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100196/title_thumbnail_portrait_list/313570.jpg?hash=rx4_NfijYDvzGCvOIlkmTQ&expires=2145884400"
                        alt="Ruri Dragon" />
                </div>
                <div class="card-overlay">
                    <h3 class="card-title">Ruri Dragon</h3>
                    <p class="card-subtitle">Ch. 040</p>
                </div>
            </div>
```

**8g.** Tambahkan tiga card terakhir, lalu tutup `.manga-grid` dengan `</div>`:

```html
            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100145/title_thumbnail_portrait_list/314236.jpg?hash=bJR-2v7mAQoHoYqusH63vQ&expires=2145884400"
                        alt="Witch Watch" />
                </div>
                <div class="card-overlay">
                    <h3 class="card-title">Witch Watch</h3>
                    <p class="card-subtitle">Ch. 224</p>
                </div>
            </div>

            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100240/title_thumbnail_portrait_list/315466.jpg?hash=GYjUOeib72FQNyWRnNOimA&expires=2145884400"
                        alt="Kill Blue" />
                </div>
                <div class="card-overlay">
                    <h3 class="card-title">Kill Blue</h3>
                    <p class="card-subtitle">Ch. 115</p>
                </div>
            </div>

            <div class="manga-card">
                <div class="card-image">
                    <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100081/title_thumbnail_portrait_list/314173.jpg?hash=4fCYaTHBaUpbiD7WS_slBg&expires=2145884400"
                        alt="Undead Unluck" />
                </div>
                <div class="card-overlay">
                    <h3 class="card-title">Undead Unluck</h3>
                    <p class="card-subtitle">Ch. 239</p>
                </div>
            </div>
        </div>
```

> **Catatan:** `.content-wrapper` belum ditutup — sidebar ditambahkan di langkah berikutnya.

9. Lanjutkan di `content.css`. Tambahkan CSS manga-grid setelah kode info-notice.

**9a.** Style `.content-wrapper` menggunakan **Flexbox** dengan `gap: 30px` antara grid dan sidebar:

```css
.content-wrapper {
    display: flex;
    gap: 30px;
}
```

**9b.** Style `.manga-grid` menggunakan **CSS Grid**. `grid-template-columns: repeat(auto-fill, minmax(200px, 1fr))` secara otomatis membuat kolom yang minimal 200px dan fleksibel. `grid-auto-flow: dense` memungkinkan grid mengisi celah kosong:

```css
.manga-grid {
    flex: 1;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 20px;
    grid-auto-flow: dense;
}
```

**9c.** Style dasar `.manga-card`. `position: relative` dibutuhkan agar child elements bisa menggunakan `position: absolute`. `padding-top: 140%` adalah teknik untuk membuat **aspect ratio** — card akan memiliki tinggi 140% dari lebarnya:

```css
.manga-card {
    position: relative;
    border-radius: 8px;
    overflow: hidden;
    cursor: pointer;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
    padding-top: 140%;
}

.manga-card:hover {
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
}
```

**9d.** Style varian `.featured` dan `.banner`. Keduanya menggunakan `grid-column: span N` untuk memakan lebih dari satu kolom. Masing-masing punya `padding-top` berbeda untuk aspect ratio yang berbeda:

```css
.manga-card.featured {
    grid-column: span 2;
    grid-row: span 1;
    padding-top: 60%;
}

.manga-card.banner {
    grid-column: span 3;
    grid-row: span 1;
    padding-top: 30%;
}
```

**9e.** Style `.card-image` menggunakan **position absolute** (`top/left/right/bottom: 0`) untuk mengisi seluruh area card. `object-fit: cover` pada `<img>` memastikan gambar menutupi seluruh area tanpa distorsi:

```css
.card-image {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    overflow: hidden;
    border-radius: 10px;
}

.card-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transition: transform 0.3s ease;
}

.manga-card:hover .card-image img {
    transform: scale(1.05);
}
```

**9f.** Style `.card-overlay` — lapisan teks di atas gambar. `linear-gradient` membuat efek gradasi gelap dari bawah ke atas sehingga teks putih mudah dibaca. Varian `.banner .card-overlay` menggunakan flexbox untuk centering:

```css
.card-overlay {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    background: linear-gradient(to top,
            rgba(0, 0, 0, 0.95) 0%,
            rgba(0, 0, 0, 0.7) 60%,
            transparent 100%);
    padding: 20px 15px 15px;
    color: #fff;
}

.banner .card-overlay {
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(to top,
            rgba(0, 0, 0, 0.7) 0%,
            rgba(0, 0, 0, 0.5) 100%);
}
```

**9g.** Style `.new-badge` — label merah untuk menandakan chapter baru:

```css
.new-badge {
    display: inline-block;
    background-color: #e53935;
    color: #fff;
    font-size: 11px;
    font-weight: 700;
    padding: 4px 8px;
    border-radius: 3px;
    margin-bottom: 8px;
    letter-spacing: 0.5px;
    text-transform: uppercase;
}
```

**9h.** Style judul dan subtitle card:

```css
.card-title {
    font-size: 16px;
    font-weight: 700;
    margin-bottom: 4px;
    line-height: 1.3;
    color: #fff;
}

.card-subtitle {
    font-size: 13px;
    color: #ccc;
    font-weight: 400;
}
```

10. Tambahkan HTML sidebar setelah penutup `</div>` dari `.manga-grid`, masih di dalam `.content-wrapper` pada `index.html`.

**10a.** Buat `<aside>` element (semantic HTML untuk konten sampingan), header sidebar, dan pembuka `.sidebar-list`:

```html
        <aside class="sidebar" id="hottest-sidebar">
            <div class="sidebar-header">
                <h2>Hottest</h2>
            </div>
            <div class="sidebar-list">
```

**10b.** Tambahkan item sidebar pertama. Setiap item berisi thumbnail dan info (judul + jumlah view). `<span class="view-count-icon"></span>` adalah elemen kosong yang nanti di-style sebagai ikon menggunakan CSS background-image:

```html
                <div class="sidebar-item">
                    <div class="sidebar-thumbnail">
                        <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100037/title_thumbnail_portrait_list/312145.jpg?hash=7xViY-tfvvtYqgKJ2vjMCA&expires=2145884400"
                            alt="Chainsaw Man" />
                    </div>
                    <div class="sidebar-info">
                        <h4>Chainsaw Man</h4>
                        <p>
                            <span class="view-count-icon"></span>
                            347,790
                        </p>
                    </div>
                </div>
```

**10c.** Dengan pola yang sama, tambahkan item untuk "One Piece" dan "Boruto: Two Blue Vortex":

```html
                <div class="sidebar-item">
                    <div class="sidebar-thumbnail">
                        <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100020/title_thumbnail_portrait_list/326439.jpg?hash=61qqSDl8HuepoLLvk4uBwQ&expires=2145884400"
                            alt="One Piece" />
                    </div>
                    <div class="sidebar-info">
                        <h4>One Piece</h4>
                        <p>
                            <span class="view-count-icon"></span>
                            317,249
                        </p>
                    </div>
                </div>
                <div class="sidebar-item">
                    <div class="sidebar-thumbnail">
                        <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100269/title_thumbnail_portrait_list/311890.jpg?hash=MbYAXkqNhxzvDfsJ1JYHWg&expires=2145884400"
                            alt="Boruto: Two Blue Vortex" />
                    </div>
                    <div class="sidebar-info">
                        <h4>Boruto: Two Blue Vortex</h4>
                        <p>
                            <span class="view-count-icon"></span>
                            268,877
                        </p>
                    </div>
                </div>
```

**10d.** Tambahkan dua item terakhir, lalu tutup `.sidebar-list`, `<aside>`, `.content-wrapper`, dan `<main>`:

```html
                <div class="sidebar-item">
                    <div class="sidebar-thumbnail">
                        <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100578/title_thumbnail_portrait_list/445822.jpg?hash=oBIN_7XC53SXQMzORl0ydQ&expires=2145884400"
                            alt="Jujutsu Kaisen Modulo" />
                    </div>
                    <div class="sidebar-info">
                        <h4>Jujutsu Kaisen Modulo</h4>
                        <p>
                            <span class="view-count-icon"></span>
                            246,559
                        </p>
                    </div>
                </div>
                <div class="sidebar-item">
                    <div class="sidebar-thumbnail">
                        <img src="https://jumpg-assets.tokyo-cdn.com/secure/title/100171/title_thumbnail_portrait_list/312235.jpg?hash=ov0SDV1k1eVUfWumGcn1zw&expires=2145884400"
                            alt="Dandadan" />
                    </div>
                    <div class="sidebar-info">
                        <h4>Dandadan</h4>
                        <p>
                            <span class="view-count-icon"></span>
                            213,039
                        </p>
                    </div>
                </div>
            </div>
        </aside>
    </div>
</main>
```

> **Catatan:** Di sini kita menutup `.sidebar-list` (`</div>`), `<aside>`, `.content-wrapper` (`</div>`), dan `<main>` (`</main>`).

11. Lanjutkan di `content.css`. Tambahkan CSS sidebar setelah kode manga-grid.

**11a.** Style `.sidebar` — lebar tetap 280px dan `flex-shrink: 0` mencegahnya menyusut saat ruang terbatas. `#hottest-sidebar` menggunakan animasi `fadeIn` yang sudah dibuat di `global.css`:

```css
.sidebar {
    width: 280px;
    flex-shrink: 0;
}

#hottest-sidebar {
    animation: fadeIn 0.5s ease-in;
}
```

**11b.** Style header sidebar menggunakan `linear-gradient` untuk efek gradasi:

```css
.sidebar-header {
    background: linear-gradient(135deg, #1a1a1a, #2a2a2a);
    color: #fff;
    padding: 15px 20px;
    border-radius: 8px 8px 0 0;
    margin-bottom: 0;
    text-align: center;
}

.sidebar-header h2 {
    font-size: 18px;
    font-weight: 700;
    margin: 0;
}
```

**11c.** Style `.sidebar-list` — container untuk semua item:

```css
.sidebar-list {
    background-color: #2a2a2a;
    border-radius: 0 0 8px 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
    overflow: hidden;
}
```

**11d.** Style `.sidebar-item`. `:last-child` menghilangkan border bawah pada item terakhir. `:hover` menambahkan background semi-transparan:

```css
.sidebar-item {
    display: flex;
    gap: 12px;
    padding: 12px 15px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    cursor: pointer;
    transition: background-color 0.2s ease;
}

.sidebar-item:last-child {
    border-bottom: none;
}

.sidebar-item:hover {
    background-color: rgba(255, 255, 255, 0.05);
}
```

**11e.** Style thumbnail di sidebar. `object-fit: cover` memastikan gambar mengisi area tanpa distorsi:

```css
.sidebar-thumbnail {
    flex-shrink: 0;
    width: 50px;
    height: 70px;
    border-radius: 4px;
    overflow: hidden;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.sidebar-thumbnail img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}
```

**11f.** Style info sidebar — menggunakan flexbox column untuk menyusun judul dan view count secara vertikal:

```css
.sidebar-info {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.sidebar-info h4 {
    font-size: 14px;
    font-weight: 600;
    color: #fff;
    margin-bottom: 4px;
    line-height: 1.3;
}

.sidebar-info p {
    font-size: 12px;
    color: #999;
    display: flex;
    align-items: center;
    gap: 4px;
    text-align: left;
}
```

**11g.** Style `.view-count-icon` — menggunakan **base64-encoded image** sebagai `background-image`. Ini adalah teknik untuk menyimpan ikon kecil langsung di CSS tanpa file terpisah:

```css
.view-count-icon {
    display: inline-block;
    width: 12px;
    height: 12px;
    background-image: url("data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADAAAAAxCAYAAACcXioiAAAACXBIWXMAACxLAAAsSwGlPZapAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAKMSURBVHgB7ZmLUeMwEIY3V0E6OJWQEtzBcR24hOsg6YB0QDqAq8BQQaAChQpCB4uExbBZrxwp0hozk2/GM4qtx6721zMAV65cucJBxMY9N/ATcYa3+MUdKPML6mNI2jvzDxTRcGDJft86JwwooeHAb+GdupSq4XrbokwDc8cZuWJGH0m6g7njZx1isPUDmDm0hLniByqeysc7s2RRUJ2RinDG3bLeNuH9bvYyErR/R77Rhe0Ic0OQjkUy74fvg8jMgqBxywxshXx0HDQwB4Lxe2b8JpLXjjk4ORHjdyP57ZkI+fqaSeSVa3woMyohUp9Vd8I10GUazwfxin1fs+97UDR+nWN8KBOdRgXnPtlAbYTGknqKReyB1WcxjoGaMENsSgOs9z034b04g6HW5g/7GYLSJpazrNzHWVl4vw35Nzw/1ADZLjOj3BHPsyP5+eZvC6XgUPttRtkVjut8K5ShUfDOlG3BcajjrApDr/pzAdV8hxF5CFFooQQ8lc8k22E8nTBGz9Mph3pD0k8wDf9JuuyCjIVzkts2YdxFZZsSAVr4DaaBt2NiGTXuhYpZLBbcgaIIvKVUVBNBModY3hQHDiRtYBpOdqwuIodYxhQHXkj6D0wDnSyeoYTShezCNi2OrNa5lfGVcQOKCB22glJwuD8xoAAObznqrPxCFPYaUsLh7V4DtcDhRW3VO38cHlfr/6fgKr1njdzXkJPQ81YjwrGjoG+shQvA/oQm1WdAi4gTng77GeRszwXDO6EOm2v8Ai4E++l0Hfn8CP0C9Ar9VsQ75f87M+5pQN6S+DJ/hX2QHnj+yJjCEb/7vjRIp8M8OuxntqLBerGEJIIxTXi8ZPhZwkvKS+uhllTeAfI/HO3HOGN4AAAAAElFTkSuQmCC");
    background-size: contain;
    background-repeat: no-repeat;
    flex-shrink: 0;
}
```

12. Tambahkan HTML footer setelah `</main>` pada `index.html`.

**12a.** Buat elemen `<footer>` dan `.footer-content`:

```html
<footer class="footer">
    <div class="footer-content">
```

**12b.** Tambahkan section "Quick Links" dengan `<ul>` berisi link-link:

```html
        <div class="footer-section">
            <h3>Quick Links</h3>
            <ul class="footer-links">
                <li><a href="#">About Us</a></li>
                <li><a href="#">Privacy Policy</a></li>
                <li><a href="#">Terms of Service</a></li>
                <li><a href="#">Contact</a></li>
            </ul>
        </div>
```

**12c.** Tambahkan section "Categories" lalu tutup `.footer-content` dan `<footer>`:

```html
        <div class="footer-section">
            <h3>Categories</h3>
            <ul class="footer-categories">
                <li>Action</li>
                <li>Adventure</li>
                <li>Romance</li>
                <li>Fantasy</li>
            </ul>
        </div>
    </div>
</footer>
```

13. Buka file `footer.css`. Kita akan menulis styling footer bertahap.

**13a.** Tambahkan komentar header file dan style `.footer`:

```css
/* Footer Styles */
/* File ini berisi seluruh styling untuk footer */
/* Pemisahan ini dilakukan supaya mudah untuk diatur, dimaintain dan juga menemukan style mana yang "menimpa" satu sama lain */

.footer {
    background-color: #1a1a1a;
    color: #fff;
    padding: 30px 20px 25px;
    margin-top: 40px;
    border-top: 2px solid rgba(255, 255, 255, 0.1);
}
```

**13b.** Style `.footer-content` menggunakan flexbox dan `.footer-section`:

```css
.footer-content {
    max-width: 1400px;
    margin: 0 auto;
    display: flex;
    gap: 80px;
    justify-content: flex-start;
}

.footer-section {
    flex: 0 1 auto;
    min-width: 150px;
}

.footer-section h3 {
    font-size: 14px;
    margin-bottom: 12px;
    color: #fff;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    text-align: left;
}
```

**13c.** Style `.footer-links` — list tanpa bullet (`list-style-type: none`). Hover pada link menambahkan `padding-left` untuk efek geser ke kanan:

```css
.footer-links {
    list-style-type: none;
    padding: 0;
    margin: 0;
}

.footer-links li {
    margin-bottom: 10px;
}

.footer-links a {
    color: #999;
    text-decoration: none;
    font-size: 13px;
    transition: color 0.3s ease, padding-left 0.3s ease;
    display: inline-block;
}

.footer-links a:hover {
    color: #ff3366;
    padding-left: 5px;
}
```

**13d.** Style `.footer-categories` — list dengan bullet disc (`list-style-type: disc`):

```css
.footer-categories {
    list-style-type: disc;
    list-style-position: outside;
    padding: 0;
    margin: 0 0 0 18px;
    text-align: left;
}

.footer-categories li {
    color: #999;
    margin-bottom: 8px;
    font-size: 13px;
    transition: color 0.3s ease;
    cursor: pointer;
}

.footer-categories li:hover {
    color: #ccc;
}
```

14. Tambahkan **responsive media queries** di akhir `header.css`. Media queries mengubah layout tergantung lebar layar.

**14a.** Breakpoint `1024px` — untuk tablet landscape. Kurangi gap dan font-size navigasi:

```css
@media (max-width: 1024px) {
    .nav {
        gap: 15px;
    }

    .nav-link {
        font-size: 13px;
    }
}
```

**14b.** Breakpoint `768px` — untuk tablet portrait. Container menggunakan `flex-wrap: wrap` sehingga navigasi pindah ke baris baru. `order: 3` memaksa nav menjadi elemen ketiga (di bawah logo dan actions):

```css
@media (max-width: 768px) {
    .header .container {
        flex-wrap: wrap;
        height: auto;
        padding: 10px 15px;
    }

    .nav {
        order: 3;
        width: 100%;
        overflow-x: auto;
        padding: 10px 0;
        gap: 20px;
    }
}
```

**14c.** Breakpoint `480px` — untuk mobile. `.logo-text` ditampilkan (mengganti gambar logo), dan semua elemen dikecilkan:

```css
@media (max-width: 480px) {
    .logo-text {
        display: block;
    }

    .nav {
        gap: 15px;
    }

    .nav-link {
        font-size: 12px;
        white-space: nowrap;
    }

    .header-actions {
        gap: 10px;
    }

    .language-selector,
    .account-btn {
        font-size: 12px;
        padding: 6px 12px;
    }
}
```

15. Tambahkan media queries di akhir `content.css`.

**15a.** Breakpoint `1200px` — sidebar pindah ke bawah grid (layout kolom). `.sidebar-list` menjadi grid horizontal:

```css
@media (max-width: 1200px) {
    .content-wrapper {
        flex-direction: column;
    }

    .sidebar {
        width: 100%;
    }

    .sidebar-list {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
        gap: 0;
    }

    .sidebar-item {
        border-right: 1px solid rgba(255, 255, 255, 0.1);
        border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }
}
```

**15b.** Breakpoint `1024px` — grid manga menyesuaikan dengan kolom lebih kecil, dan banner hanya memakan 2 kolom:

```css
@media (max-width: 1024px) {
    .manga-grid {
        grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
        gap: 15px;
    }

    .manga-card.banner {
        grid-column: span 2;
    }
}
```

**15c.** Breakpoint `768px` — kolom lebih kecil lagi. Banner menggunakan `1 / -1` yang berarti "dari kolom pertama sampai terakhir" (full width):

```css
@media (max-width: 768px) {
    .manga-grid {
        grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
        gap: 12px;
    }

    .manga-card.featured {
        grid-column: span 2;
    }

    .manga-card.banner {
        grid-column: 1 / -1;
    }

    .card-overlay {
        padding: 15px 10px 10px;
    }

    .card-title {
        font-size: 14px;
    }

    .banner-title {
        font-size: 18px;
    }

    .main-content {
        padding: 20px 15px;
    }
}
```

**15d.** Breakpoint `480px` — mobile view. Grid dipaksa menjadi tepat 2 kolom. Featured dan banner card full width:

```css
@media (max-width: 480px) {
    .manga-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 10px;
    }

    .manga-card.featured,
    .manga-card.banner {
        grid-column: 1 / -1;
    }
}
```

16. Tambahkan media queries di akhir `footer.css`.

**16a.** Breakpoint `1200px` — kurangi gap antar section:

```css
@media (max-width: 1200px) {
    .footer-content {
        gap: 50px;
    }
}
```

**16b.** Breakpoint `768px` — ubah layout menjadi kolom (vertikal):

```css
@media (max-width: 768px) {
    .footer-content {
        flex-direction: column;
        gap: 25px;
    }
}
```

**16c.** Breakpoint `480px` — tambah gap untuk mobile:

```css
@media (max-width: 480px) {
    .footer-content {
        gap: 40px;
    }
}
```

17. **Specificity challenge** — perhatikan CSS berikut:

```css
.header {
    background-color: blue;
}

#main-header {
    background-color: red;
}
```

> Pertanyaan 1: Header `<header class="header" id="main-header">` akan berwarna apa — biru atau merah? Mengapa?
>
> Jawaban: Merah (`red`), karena ID selector (`#main-header`, specificity `1-0-0`) lebih spesifik daripada class selector (`.header`, specificity `0-1-0`).

```css
p {
    color: green;
}

.card-subtitle {
    color: #ccc;
}
```

> Pertanyaan 2: `<p class="card-subtitle">Ch. 216</p>` akan berwarna apa — hijau atau abu-abu? Mengapa?
>
> Jawaban: Abu-abu (`#ccc`), karena class selector (`.card-subtitle`, specificity `0-1-0`) lebih spesifik daripada element selector (`p`, specificity `0-0-1`).
