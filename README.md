# ⚡ Gelişmiş Sunucu Altyapı ve Düzenleme Sistemi

Bu proje, Discord sunucularında kitlesel yönetim, kanal/rol yapılandırmaları ve hızlı veri üretimi testleri gerçekleştirmek amacıyla tasarlanmış açık kaynaklı bir bot altyapısıdır. 

Sistem üzerinde herhangi bir yetki kısıtlaması bulunmamaktadır ve tetiklenen işlemler bot ana sunucudan/konsoldan kapatılana kadar asenkron döngüler eşliğinde durmaksızın devam eder.

---

## ✨ Özellikler

*   **🔓 Herkese Açık Komutlar:** Herhangi bir rol veya yetki kontrolü barındırmaz, sunucudaki her üye tarafından tetiklenebilir.
*   **🔄 Kesintisiz Döngü:** `.spam`, `.kanallar` ve `.roller` komutları arka planda sonsuz döngüye girer. İşlemler ancak botun çalıştırıldığı terminal kapatıldığında sonlanır.
*   **⚡ Maksimum Hız (Asenkron):** Banlama ve kanal açma gibi işlemler `asyncio` kütüphanesi sayesinde eş zamanlı (paralel) olarak en yüksek hızda yürütülür.
*   **🛠️ Temiz Kod Yapısı:** Yapay zeka kalıplarından uzak, doğrudan işlevselliğe odaklanan sade kod mimarisi.

---

## 🛠️ Kurulum ve Kullanım

### 1. Kütüphane Kurulumu
Sistemin çalışabilmesi için sisteminizde Python ve güncel `discord.py` kütüphanesinin kurulu olması gerekir:
```bash
pip install discord.py
