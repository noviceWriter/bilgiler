# VTYS2 — Windows'ta Sıradaki Adımlar

**Kim için:** Ahmet Günsel (`251450061`)
**Durum:** 24 görüntünün **8'i tamam**, **16'sı kaldı**.
**Amaç:** Kalan 16 görüntüyü almak. Başka hiçbir şey yapmanıza gerek yok.

> SSMS'i **Türkçe** kullanıyorsunuz; aşağıdaki menü adları Türkçe yazıldı, parantez içinde İngilizcesi var.

---

## 0. Başlamadan: bu klasörde ne var

`resimler` klasöründe şu an 8 dosya var:

| Dosya | Durum |
|---|---|
| `gorunum-kapali.png` | Kullanılmadı, silebilirsiniz |
| `durum-tablosu.png` | **Geçersiz** — 10 satır, 5 olmalı |
| `siparis.png` | **Geçersiz** — 12 satır, 6 olmalı |
| `siparisdetay.png` | **Geçersiz** — 16 satır, 8 olmalı |
| `tablo çıktıları.png` | **Geçersiz** — 5 sorgu üst üste, veri iki kez eklenmiş |
| `AG061_vw_SiparisOzet.png` | **Geçersiz** — veri iki kez eklenmiş |
| `AG061_vw_BekleyenSiparisler.png` | **Geçersiz** — 8 satır, 4 olmalı |
| `AG061_vw_HizmetRaporu.png` | **Geçersiz** — sayılar iki katı |

Bu 7 geçersiz dosyayı **silmeyin**, karşılaştırma için dursun. Yeni görüntüleri aynı adla kaydettiğinizde üzerine yazılacak.

Kullanılan 9 dosya (`tablolar-part1`, `tablolar-part2`, `diagram`, `musteri`, `hizmet`, `durum-gecmisi`, `gorunum-acik`, `sakliYordamlar`, `tetikkleyici`) silinecek. Silinemezse elle silin.

---

## 1. SSMS'i açıp bağlanın

1. Başlat → **SQL Server Management Studio** (SSMS).
2. Açılışta **Sunucuya Bağlan** penceresi gelir. Gelmezse: **Nesne Gezgini** → **Bağlan** → **Veritabanı Altyapısı**.
3. Şu üç alanı doldurun:

| Alan | Değer |
|---|---|
| Sunucu türü | Veritabanı Altyapısı |
| Sunucu adı | `localhost\SQLEXPRESS` |
| Kimlik Doğrulama | Windows Kimlik Doğrulaması |

4. **Seçenekler >>** düğmesine tıklayın → **Bağlantı Özellikleri** sekmesi → **Sunucu sertifikasına güven** kutusunu işaretleyin.
5. **Bağlan**.

Bağlandıktan sonra soldaki **Nesne Gezgini**'nde **Veritabanları**'na sağ tıklayın → **Yenile**. `AG061_Camasirhane` görünmeli.

---

## 2. Veritabanını sıfırlayın (tek seferlik)

Veri iki kez eklenmiş durumda. Temiz başlangıç için 6 betiği **sırayla** çalıştırın.

Her betik için aynı üç hareket:

1. **Dosya → Aç → Dosya...** (`Ctrl+O`) → betiği seçin.
2. **F5** (veya üstteki **Yürüt** düğmesi).
3. Alt paneldeki **İletiler** sekmesinde kırmızı hata olmamalı.

| Sıra | Dosya | Beklenen |
|---|---|---|
| 1 | `01_veritabani_ve_tablolar.sql` | "Komutlar başarıyla tamamlandı" |
| 2 | `02_ornek_kayitlar.sql` | 6 müşteri, 5 hizmet, 5 durum, 6 sipariş, 8 detay, 10 geçmiş |
| 3 | `03_sorgular.sql` | 5 sonuç kümesi |
| 4 | `04_gorunumler.sql` | 3 görünüm |
| 5 | `05_sakli_yordamlar.sql` | 3 saklı yordam |
| 6 | `06_tetikleyiciler.sql` | 2 tetikleyici |

> `01` betiği veritabanını tamamen silip yeniden kurar. Kaydettiğiniz `AG061_Diyagram` da silinir — **sorun değil**, `02_diyagram.png` görüntüsü zaten alındı ve raporda duruyor. Yeniden oluşturmanıza gerek yok.

Çalıştırdıktan sonra **Nesne Gezgini**'nde **Veritabanları**'na sağ tık → **Yenile**.

---

## 3. Sayıları doğrulayın (30 saniye)

**Yeni Sorgu** (`Ctrl+N`) açın, aşağıdakini yapıştırıp **F5**:

```sql
USE AG061_Camasirhane;
SELECT 'Musteri' AS Tablo, COUNT(*) AS Satir FROM AG061_Musteri
UNION ALL SELECT 'Hizmet',        COUNT(*) FROM AG061_Hizmet
UNION ALL SELECT 'Durum',         COUNT(*) FROM AG061_Durum
UNION ALL SELECT 'Siparis',       COUNT(*) FROM AG061_Siparis
UNION ALL SELECT 'SiparisDetay',  COUNT(*) FROM AG061_SiparisDetay
UNION ALL SELECT 'DurumGecmisi',  COUNT(*) FROM AG061_DurumGecmisi;
```

**Sonuçlar** sekmesinde tam olarak şunu görmelisiniz:

| Tablo | Satir |
|---|---|
| Musteri | 6 |
| Hizmet | 5 |
| Durum | 5 |
| Siparis | 6 |
| SiparisDetay | 8 |
| DurumGecmisi | 10 |

Sayılar tutmuyorsa 2. adımı tekrar edin. **Tutmadan 4. adıma geçmeyin.**

---

## 4. Yeniden alınacak 6 görüntü

Her görüntü için: **Windows + Shift + S** → alanı seç → sağ alttaki bildirime tıkla → **kaydet** → `resimler` klasörüne aşağıdaki adla kaydet.

### 4.1 Tablo kayıtları (3 görüntü)

**Nesne Gezgini** → `AG061_Camasirhane` → **Tablolar** → ilgili tabloya sağ tık → **İlk 1000 Satırı Seç**.

| Dosya adı | Tablo | Sonuçta görünecek |
|---|---|---|
| `durum-tablosu.png` | `AG061_Durum` | **5** satır |
| `siparis.png` | `AG061_Siparis` | **6** satır |
| `siparisdetay.png` | `AG061_SiparisDetay` | **8** satır |

> Sonuç ızgarasında yatay kaydırma çubuğu kalmasın; sütun genişliklerini sürükleyerek ayarlayın.

### 4.2 Görünüm sonuçları (3 görüntü)

**Yeni Sorgu** açın, aşağıdaki üç bloğu **tek tek** çalıştırın (her birini fareyle seçip **F5**), her sonucu ayrı kaydedin:

```sql
USE AG061_Camasirhane;
GO
SELECT * FROM AG061_vw_SiparisOzet;
GO
```

→ `AG061_vw_SiparisOzet.png` — **6** sipariş satırı

```sql
SELECT * FROM AG061_vw_BekleyenSiparisler;
GO
```

→ `AG061_vw_BekleyenSiparisler.png` — **4** satır (teslim edilmemişler)

```sql
SELECT * FROM AG061_vw_HizmetRaporu;
GO
```

→ `AG061_vw_HizmetRaporu.png` — 5 satır, kullanım / adet / kazanç:

| Hizmet | Kullanım | Adet | Kazanç |
|---|---|---|---|
| Yıkama | 2 | 10 | 400,00 |
| Kuru Temizleme | 2 | 3 | 270,00 |
| Ütü | 2 | 14 | 350,00 |
| Yorgan Yıkama | 1 | 1 | 150,00 |
| Perde Yıkama | 1 | 3 | 210,00 |

---

## 5. Sorgu görüntüleri (5 görüntü)

`03_sorgular.sql` dosyasını **Dosya → Aç → Dosya** ile açın.

**Önemli:** Dosyayı olduğu gibi F5 ile çalıştırmayın. Her sorguyu **fareyle seçin** (boyayın), sonra **F5**. Böylece ekranda yalnızca o sorgunun sonucu görünür.

| Dosya adı | Kaçıncı sorgu | Sonuçta görünecek |
|---|---|---|
| `sorgu1.png` | 1. JOIN + `<>` | **4** satır: teslim edilmemiş siparişler, müşteri adı ve durumla |
| `sorgu2.png` | 2. Alt sorgu + `AVG` | **2** satır: Yorgan Yıkama 150,00 ve Kuru Temizleme 90,00 (pahalıdan ucuza) |
| `sorgu3.png` | 3. `GROUP BY` + `SUM` | **5** satır: müşteri başına sipariş sayısı ve toplam harcama |
| `sorgu4.png` | 4. `NOT IN` | **1** satır: Emre Yıldız |
| `sorgu5.png` | 5. JOIN + `IN` | **3** satır: Yorgan Yıkama / Kuru Temizleme detayları |

---

## 6. `07_test.sql` → 5 görüntü

`07_test.sql` dosyasını açın. **Bölüm bölüm** ilerleyin: ilgili satırları seçin → **F5** → görüntüyü alın → sonraki bölüme geçin.

### 6.1 Saklı yordamlar (2 görüntü)

```sql
EXEC AG061_sp_TumSiparisler;
GO
```

→ `AG061_sp_TumSiparisler.png` — bütün siparişler, yeniden eskiye

```sql
EXEC AG061_sp_MusteriSiparisleri N'05321112233';
GO
```

→ `AG061_sp_MusteriSiparisleri.png` — Ayşe Yılmaz'ın siparişleri

### 6.2 Durum güncelleme + tetikleyici (2 görüntü)

```sql
EXEC AG061_sp_DurumGuncelle 3, 3;
GO
```

→ `AG061_sp_DurumGuncelle.png` — **İletiler** sekmesinde "Sipariş durumu güncellendi." ve "(1 satır etkilendi)" görünsün

```sql
SELECT * FROM AG061_DurumGecmisi WHERE AG061_SiparisId = 3;
GO
```

→ `AG061_trg_DurumGecmisiKaydet.png` — 3 numaralı sipariş için **yeni bir satır**: eski durum 2 → yeni durum 3. Tetikleyici kendiliğinden yazdı, bunu göstermek istiyoruz.

### 6.3 Silme kontrolü (1 görüntü)

```sql
DELETE FROM AG061_Siparis WHERE AG061_SiparisId = 2;
GO
```

→ `AG061_trg_SiparisSilmeKontrol.png` — **İletiler** sekmesinde kırmızı hata görünsün:
`Msg 50000 ... Teslim edilmemiş sipariş silinemez!`

Sonra dosyanın son bloğunu çalıştırın (6 numaralı sipariş teslim edilmiş, silinir):

```sql
DELETE FROM AG061_Siparis WHERE AG061_SiparisId = 6;
SELECT * FROM AG061_Siparis;
GO
```

Bunun görüntüsü **gerekmiyor**, sadece hatasız çalıştığını görün.

---

## 7. Son kontrol

`vtys\rapor\ekran\` klasöründe **24 PNG** olmalı. PowerShell'de:

```powershell
(Get-ChildItem vtys\rapor\ekran\*.png).Count
```

`24` çıkmalı. Eksik varsa hangi dosyanın eksik olduğunu bu komut söyler:

```powershell
$beklenen = @('01_tablolar','02_diyagram','03_musteri_kayitlar','04_hizmet_kayitlar',
'05_durum_kayitlar','06_siparis_kayitlar','07_siparisdetay_kayitlar','08_durumgecmisi_kayitlar',
'09_gorunumler','10_sakli_yordamlar','11_tetikleyiciler','sorgu1','sorgu2','sorgu3','sorgu4','sorgu5',
'AG061_vw_SiparisOzet','AG061_vw_BekleyenSiparisler','AG061_vw_HizmetRaporu',
'AG061_sp_TumSiparisler','AG061_sp_MusteriSiparisleri','AG061_sp_DurumGuncelle',
'AG061_trg_DurumGecmisiKaydet','AG061_trg_SiparisSilmeKontrol')
$beklenen | Where-Object { -not (Test-Path "vtys\rapor\ekran\$_.png") }
```

Hiçbir şey yazmıyorsa tamamdır.

---

## 8. Teslim

**Yol 1 — Git (tercih edilen):**

```powershell
git add vtys/rapor/ekran
git commit -m "VTYS2 ekran goruntuleri tamam"
git push
```

**Yol 2 — Zip:** `vtys\rapor\ekran` klasörünü sıkıştırıp verin.

Görüntüler gelince sıradaki iş bende: `rapor_uret.py` → `pdf_yap.mjs` → PDF sayfa sayfa kontrol → commit.

---

## 9. Takılırsanız

| Sorun | Çözüm |
|---|---|
| "Sunucuya bağlanılamıyor" | Sunucu adı `localhost\SQLEXPRESS` olmalı; Hizmetler'de `SQL Server (SQLEXPRESS)` çalışıyor mu bakın |
| "Oturum açma başarısız" | Kimlik Doğrulama **Windows Kimlik Doğrulaması** seçili mi |
| "Bu ada sahip nesne zaten var" | Betiği ikinci kez çalıştırdınız; 2. adımı baştan yapın |
| Türkçe karakterler `?` görünüyor | Dosyayı **Dosya → Aç → Dosya → Aç** → **Kaynak Kod (Metin) Düzenleyicisi** ile açın |
| Sayılar 10 / 12 / 16 çıkıyor | `02` betiği iki kez çalışmış; 2. adımı baştan yapın |
| `07_test.sql` sonrası veriler değişti | 2. adımı baştan yapın, her şey ilk hâline döner |

---

## 10. Özet akış

```
SSMS aç → bağlan (localhost\SQLEXPRESS, Windows Kimlik Doğrulaması)
  → 01 → 02 → 03 → 04 → 05 → 06 çalıştır
  → sayıları doğrula (6 / 5 / 5 / 6 / 8 / 10)
  → 6 görüntü: durum-tablosu, siparis, siparisdetay, AG061_vw_* (3)
  → 5 görüntü: sorgu1–sorgu5
  → 07_test.sql bölüm bölüm → 5 görüntü: AG061_sp_* (3), AG061_trg_* (2)
  → 24 dosya vtys\rapor\ekran\ içinde
  → commit + push (veya zip)
```
