<!-- SECOURSES:START -->
<div align="center">

# Python ile Git Denemesi: numpy.isclose Ondalık Sayı Örneği

**Git ile sürüm takibini denemek için açılmış küçük bir Visual Studio Python projesi: 0.1 + 0.2 neden tam 0.3 değildir ve doğru karşılaştırma nasıl yapılır?**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Dosyalar%C4%B1%20al-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **Dr. Furkan Gözükara'nın ders materyalleri.** Dersleri izlemek ücretsizdir. Daha fazla dosya, uygulama ve destek Patreon'da: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Materyallerin kullanımı hakkında sorularınız için: [furkangozukara.com Hakkında sayfası](https://furkangozukara.com/about/).

Bu depo, Şubat 2025'te Git'te commit, birleştirme ve eşitleme adımlarını denemek için hazırlandı. İçinde tek dosyalık bir Python örneği var.

Örnek, ondalık sayıların bilgisayarda tam olarak saklanamadığını gösterir. `0.1 + 0.2 == 0.3` karşılaştırması bu yüzden yanlış sonuç verir; `numpy.isclose()` ise iki sayıyı belirli bir toleransla karşılaştırır.

## İçerik

- `PythonApplication1/PythonApplication1.py`: `==` ile `numpy.isclose()` karşılaştırması
- Göreli (`rtol`) ve mutlak (`atol`) tolerans değerlerini değiştirme örnekleri
- İki NumPy dizisini eleman eleman karşılaştırma
- `PythonApplication1.sln`: Visual Studio ile açılan proje dosyası

## 📖 furkangozukara.com sayfaları

- [Yazılım Mühendisliği Tam Ders](https://furkangozukara.com/playlists/yazlm-muhendisligi-tam-ders/): İyi bir yazılım programlamak sadece kodlama değil aynı zamanda bir mühendislik sürecidir.
- [Bilgisayar Becerileri Tüm Ders Videoları. Ücretsiz Microsoft Office Dersleri.](https://furkangozukara.com/playlists/bilgisayar-becerileri-tum-ders-videolar-ucretsiz-microsoft-office/): Bilgisayar Becerileri Tüm Ders Videoları. Ücretsiz Microsoft Office Dersleri.

## ❓ Sorular ve cevaplar

**Python'da 0.1 + 0.2 neden 0.3'e eşit çıkmıyor?**

Bilgisayar ondalık sayıları ikili sistemde yaklaşık olarak saklar. Toplamda çok küçük bir yuvarlama farkı kalır ve `==` bu farkı hata sayar.

**Ondalık sayılar Python'da nasıl karşılaştırılır?**

`numpy.isclose(a, b)` kullanın. `rtol` ve `atol` ile ne kadar farkı kabul edeceğinizi seçersiniz.

## 🔗 SECourses bağlantıları

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

<!-- SECOURSES:END -->
