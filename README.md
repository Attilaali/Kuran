# Kuran Edu

Kur’an-ı Kerim'i ayet ayet okuma, dinleme, ezberleme ve ilerlemeyi takip etme uygulaması.

- 604 Mushaf sayfası ve 6.236 ayet (Uthmani metin).
- Türkçe ve İngilizce arayüz.
- Dört okuyucu, ayet tekrarı ve otomatik dinleme.
- Ezber planı, ilerleme haritası, tarayıcıda kalıcı ezber kayıtları, JSON içe/dışa aktarma.
- Mobil, tablet ve masaüstü uyumlu.

## GitHub Pages ile yayımlama

1. GitHub hesabınızda yeni bir repository oluşturun (adı: `kuran`).
2. ZIP dosyasını bilgisayarınıza indirip açın. ZIP dosyasının kendisini değil, içindeki dosyaları GitHub repository'nizin ana dizinine yükleyin. `index.html` doğrudan ana dizinde olmalıdır.
3. Dosyaları `main` dalına commit edin.
4. Repository > **Settings** > **Pages** bölümüne gidin.
5. **Build and deployment** altında **Source**: **Deploy from a branch** seçin.
6. Dal olarak `main`, klasör olarak `/(root)` seçin ve **Save** düğmesine basın.
7. GitHub Pages yayımlama işlemi tamamlandığında Settings > Pages bölümündeki bağlantıya tıklayın.

Örnek yayın adresi: https://KULLANICI_ADINIZ.github.io/kuran/

Bir derleme işlemi, Node.js, API anahtarı veya özel sunucu gerekmez. GitHub Pages kullanılabilirliği, depo görünürlüğü ve hesap planı için [GitHub resmi belgelerine](https://docs.github.com/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) bakın.

## Dosyalar

- `index.html`: Uygulamanın giriş sayfası.
- `style.css`: Duyarlı arayüz tasarımı.
- `attila-logo.webp`: Kullanıcının sağladığı uygulama logosu ve tarayıcı simgesi.
- `app.js`: Okuma, dinleme, ezber, plan ve ayar mantığı.
- `quran.json`: 604 sayfalık tam Kur’an metni ve ayet bilgileri.
- `SOURCES.txt`: Metin ve ses kaynaklarına ilişkin atıflar.
- `.nojekyll`: GitHub Pages'in statik içeriği doğrudan işlemesini sağlar.

## Yerel kullanım

ZIP'i açtıktan sonra bir yerel HTTP sunucusuyla çalıştırın. Python kuruluysa ana dizinde:

```bash
python -m http.server 8000
```

Tarayıcıda http://localhost:8000/ adresini açın. Dosya yöneticisinden index.html dosyasına çift tıklamak, tarayıcıların JSON dosyasına erişim kısıtlamaları nedeniyle çalışmayabilir.

## Notlar

Kur’an metni yerel JSON dosyasındadır, sesler internet üzerinden Islamic Network CDN'den oynatılır. Tarayıcının site verileri silinirse ezber kayıtları kaybolabilir; Ayarlar bölümünden ilerlemenizi dışa aktarabilirsiniz. Bu kayıtlar cihazlar arasında otomatik eşitlenmez. Ekran kilidinde çalma, tarayıcı ve işletim sisteminin desteğine bağlıdır.

Kur’an metni ve ses kayıtları için kaynak ve lisans bilgileri `SOURCES.txt` ve uygulamanın Kaynaklar bölümündedir. Metin ayet ayet sunulur; basılı Mushafın bire bir sayfa dizgisi değildir.
