# EMRE Evden Eve Taşımacılık Web Sitesi

Modern ve responsive evden eve taşımacılık firması web sitesi.

## 🚀 Render'a Deploy Etme

### Adımlar:

1. **GitHub'a Yükleme:**
   - Bu projeyi bir GitHub repository'sine yükleyin
   - Tüm dosyaları (index.html, asset klasörü, render.yaml) commit edin

2. **Render'da Yeni Site Oluşturma:**
   - [Render Dashboard](https://dashboard.render.com)'a giriş yapın
   - "New +" butonuna tıklayın
   - "Static Site" seçeneğini seçin
   - GitHub repository'nizi bağlayın

3. **Ayarlar:**
   - **Name:** emre-evdeneve-tasimacilik (veya istediğiniz isim)
   - **Build Command:** Boş bırakın (statik site)
   - **Publish Directory:** `.` (nokta)
   - **Environment:** Static Site

4. **Deploy:**
   - "Create Static Site" butonuna tıklayın
   - Render otomatik olarak deploy edecek

## 📁 Dosya Yapısı

```
.
├── index.html          # Ana HTML dosyası
├── asset/              # Resim klasörü
│   ├── 1.jpeg
│   ├── 2.jpeg
│   └── ...
├── render.yaml         # Render yapılandırma dosyası
└── README.md          # Bu dosya
```

## 🛠️ Teknolojiler

- **HTML5** - Yapı
- **Tailwind CSS** - Stil (CDN)
- **Font Awesome** - İkonlar (CDN)
- **Vanilla JavaScript** - İnteraktivite

## ✨ Özellikler

- ✅ Tam responsive tasarım
- ✅ Modern animasyonlar
- ✅ SEO optimize
- ✅ Hızlı yükleme
- ✅ Mobil uyumlu
- ✅ Gradient renkler ve animasyonlar

## 📝 Notlar

- Tüm CDN linkler internet bağlantısı gerektirir
- Resimler `asset/` klasöründe bulunmalıdır
- Render otomatik olarak HTTPS sağlar

## 🔗 Özelleştirme

- Telefon numarasını değiştirmek için `index.html` içinde `tel:` linklerini güncelleyin
- E-posta adresini değiştirmek için `mailto:` linklerini güncelleyin
- Renkleri değiştirmek için CSS gradient değerlerini düzenleyin
