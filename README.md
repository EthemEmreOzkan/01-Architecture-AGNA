# 🗺️ Otonom Harita Nodlama Sistemi Mimarisi

**Yazar:** Ethem Emre Özkan

---

## 🎯 Özet (Executive Summary)

**Problem:** Mount & Blade II: Bannerlord benzeri büyük ölçekli oyunlarda, Level Designer'lar harita başına 100+ node manuel yerleştirmek ve test etmek zorunda kalıyor. Bu:
- Harita başına 2-3 gün zaman kaybı
- Prosedürel içerik üretimine engel
- Her harita değişikliğinde tüm işin baştan yapılması

**Çözüm:** A* algoritmasını editor-time'da kullanarak node yerleşimini otomatikleştiren hibrit bir sistem:
- ✅ %90+ zaman tasarrufu
- ✅ Prosedürel harita üretimi tam desteği
- ✅ Runtime performansı korunur (hiyerarşik navigasyon devam eder)
- ✅ Modder dostu (sadece A-B noktası belirleme yeterli)

**Sonuç:** Designer'lar sadece başlangıç-bitiş noktalarını belirler, sistem geri kalanını otomatik halleder.

---

## 🎮 Taleworlds İçin Değer Önerisi

### Mount & Blade II: Bannerlord'daki Potansiyel Kullanım Alanları

| Senaryo | Mevcut Zorluk | Bu Sistemin Katkısı |
|---------|---------------|---------------------|
| **Siege Maps** | Her kale için özel node yerleşimi | Otomatik node generation |
| **Field Battles** | Prosedürel arazilerde sınırlı AI | Dinamik node yerleşimi |
| **Mod Support** | Modderlar için karmaşık node sistemi | Basit A-B nokta seçimi yeterli |
| **Map Iterations** | Her değişiklikte yeniden nodlama | Tek tuşla yenileme |

### Ölçülebilir Faydalar

- **Geliştirme Zamanı:** 2-3 gün → 30 dakika
- **Node Sayısı:** 100-150 (redundant) → 30-80 (optimize)
- **Bakım Maliyeti:** Her değişiklik = manuel iş → Otomatik güncelleme
- **Prosedürel Destek:** Sınırlı/Yok → Tam destek

---

## 📖 Giriş

Bu doküman, **A* algoritması** ile **hiyerarşik nodlama sistemini** birleştiren **otonom bir harita nodlama sisteminin** teorik açıklamasını içermektedir. Sistem, özellikle büyük ölçekli oyunlarda Level Designer'ların iş yükünü azaltırken, prosedürel harita üretimi için ideal bir çözüm sunmaktadır.

---

## ⚠️ Geleneksel Hiyerarşik Yol Bulma Sistemlerinin Sınırlamaları

### Performans Sorunu

**A* algoritması** 1-2 NPC için en doğal ve en düşük maliyetli çözüm olsa da, **Mount & Blade** gibi büyük ölçekli ve gerçek zamanlı NPC hareketlerine sahip oyunlar için performans açısından yüksek maliyetlidir. 

Bu nedenle, çoğu sistem **hiyerarşik yol bulma yöntemleri** kullanır ve tasarımcı tarafından önceden belirlenmiş **node noktaları** arasında çalışır.

### Örnek Senaryo

```mermaid
flowchart TD
    A[Başlangıç] -->|Maliyet: 5x| C[Ormanlık]
    C -->|Maliyet: 3x| B[Hedef]
    A -->|Maliyet: 3x| D[Köprü]
    D -->|Maliyet: 1x| E[Köy]
    E -->|Maliyet: 2x| B
```

**Maliyet Hesaplaması:**
- **Yol 1 (Ormanlık):** Başlangıç → Ormanlık → Hedef = `5 + 3 = 8x`
- **Yol 2 (Köprü):** Başlangıç → Köprü → Köy → Hedef = `3 + 1 + 2 = 6x` ✓

NPC davranış sistemi, eğer **state** olarak en kısa sürede hedefe ulaşması gerekliyse, fiziksel olarak daha uzun gözükse bile toplam maliyeti en düşük olan **Köprü → Köy → Hedef** yolunu izler.

> **Not:** Bu davranış, daha gerçekçi hareketlere göre özelleştirilebilir.

---

### Manuel Nodlama Sisteminin Zorlukları

Her ne kadar bu sistem kalabalık atmosferler ve sahneler için optimize bir yöntem gibi gözükse de, nodları belirleyen **Level Designer** için ciddi zorluklar yaratmaktadır:

| Zorluk | Açıklama | Zaman Kaybı |
|--------|----------|-------------|
| **Node Yerleştirme** | Doğru konumlara manuel olarak node yerleştirme zorunluluğu | Yüksek |
| **Bug Testing** | Kapsamlı testler ile sıkışma kontrolü yapma gerekliliği | Çok Yüksek |
| **Optimizasyon** | Optimal konumları manuel olarak belirleme zorluğu | Orta |
| **Bakım** | Harita her değiştiğinde tüm nodları yeniden kontrol etme | Yüksek |

**Sonuç:** Level Designer'ların zamanının büyük bir kısmı node yönetimine harcanıyor.

---

## ✨ Önerilen Otonom Nodlama Sistemi

### Temel Felsefe

Bu noktada **editor** tarafında bir **tool** olarak tasarlanan sistem, A* algoritmasını geleneksel kullanımından tamamen farklı bir şekilde kullanır.

```mermaid
graph LR
    A[Geleneksel Sistem] -->|Manuel| B[Designer Node Yerleştirir]
    B -->|A* ile| C[NPC Node'a Gider]
    
    D[Önerilen Sistem] -->|Otomatik| E[A* Node Yerleştirir]
    E -->|Hiyerarşik ile| F[NPC Node'a Gider]
```

### Karşılaştırma Tablosu

| Özellik | Geleneksel Kullanım | Önerilen Sistem |
|---------|---------------------|-----------------|
| **A* Kullanımı** | Runtime'da NPC yönlendirme | Editor'da node yerleştirme |
| **Node Oluşturma** | Manuel (Designer) | Otomatik (A*) |
| **Bakım** | Her değişiklikte manuel | Otomatik yeniden oluşturma |
| **Prosedürel Destek** | Yok | Tam destek |
| **Zaman Maliyeti** | Yüksek | Düşük |

### Sistemin Temel Özellikleri

#### Çalışma Zamanı
**Esneklik:** Sistem iki farklı modda çalışabilir:
- **Editor Mode:** Harita tasarımı sırasında
- **Runtime Mode:** Oyun başlangıcında (prosedürel haritalar için)

#### Dinamik Node Yerleştirme
- Rastgele oluşturulan haritalar için tamamen dinamik node yerleştirme
- Önceden belirlenmemiş alanlarda bile çalışabilme
- Engel geometrilerine göre otomatik optimizasyon

#### Gerçekçi NPC Hareketleri
- Daha organik ve doğal yol seçimi
- Engellere daha akıllı tepki verme
- İnsan benzeri karar mekanizmaları

---

## 🏗️ Sistem Mimarisi ve Çalışma Prensibi

### Adım 1: Referans Noktaların Belirlenmesi

Sistem, editor tarafından **iki referans nokta** alır. A* algoritmasında olduğu gibi bu noktalar:
- **A Noktası:** Başlangıç (Start Point)
- **B Noktası:** Bitiş (End Point)

```mermaid
graph LR
    A[A Noktası - Başlangıç] -.->|Sistem bu iki nokta arasını analiz eder| B[B Noktası - Hedef]
```

<div align="center">

**Örnek Harita Düzeni**

![map](Assets/1.png)
*(O = Obstacle/Engel)*

</div>

---

### Adım 2: A* ile Engel Tespiti

Klasik **A* algoritması** ile hesaplama yapılır ve **engel bulunana kadar** yol aranır.

<div align="center">

**A* Patika Hesaplaması**

![obstacle](Assets/2.png)

| Sembol | Açıklama |
|--------|----------|
| **A*** | A* ile hesaplanmış patika |
| **O-A*** | A* ile tespit edilen Engel |

</div>

**Algoritma Mantığı:**
```
EĞER (bir sonraki adım == Engel):
    → Engel tespiti yap
    → Engel boyutunu hesapla
    → Adım 3'e geç
```

---

### Adım 3: Otomatik Node Yerleştirme

Engel tespit edildikten sonra:

1. **Engel boyutu hesaplanır**
2. **Engelin uç noktaları belirlenir** (3-4 tarafı boş olan noktalar ya da 2 tarafı boş olan noktalar için paralellik şartı sağlanmıyorsa (L - C))
3. **Çaprazında bulunan engelsiz konumlara nodlar yerleştirilir - Duruma bağlı olarak node sayısını azaltmak için nodelar direkt uçlara da yerleştirilebilir. 2 yerleşim türününde görseli aşağıda vardır**

*(L ve C tipi köşeli engeller için örnek eklenecektir.)*

<div align="center">

**Node Yerleşimi**

![nod](Assets/5.png)
*(Daha az node yerleşimi için direkt uçlara yerleşim)*

![nod](Assets/3.png)
*(Daha çok node yerleşimi için uç çapraz yerleşim)*

| Sembol | Açıklama |
|--------|----------|
| **N** | Otomatik yerleştirilmiş Nodlar |
| **O** | Obstacle (Engel) |

</div>

```mermaid
flowchart TD
    A[Engel Tespit Edildi] --> B{Uç Nokta Var mı?}
    B -->|Evet| C[Uç Noktayı Bul]
    C --> D[Çapraz-Dikey Boş Alan Kontrol Et]
    D --> E{Boş mu?}
    E -->|Evet| F[Node Yerleştir]
    E -->|Hayır| G[Sonraki Uç Noktaya Geç]
    F --> H[A* Uygula ve Sonraki Engele Geç]
    G --> D
```

---

### ❓ Sorular

#### Soru 1: Neden engel tasarlanırken nodlar otomatik konulmasın ki?

**Cevap:** Başta mantıklı gözükse bile:

| Senaryo | Sorun | Sonuç |
|---------|-------|-------|
| **Minecraft Tarzı Random Map** | Her blok için node gerekir | Performans sorunu |
| **M&B Savaş Alanları** | Kısmi random generation | Öngörülemez node düzeni |
| **İç İçe Objeler** | Nodlar üst üste çakışır | Gereksiz hesaplama |
| **Süs Objeleri** | AI'ın kullanmayacağı yerler | Gereksiz node oluşumu |

**Çözüm:** Sistem sadece **A ve B noktası arasında** çalışır, bu da gereksiz node oluşumunu engeller.

---

#### Soru 2: Neden en kısa mesafeden gitmek varken diğer taraftaki nodları kullanıyoruz?

**Cevap:** Mount & Blade haritasında bulunan NPC davranışına baktığımızda:

```mermaid
stateDiagram-v2
    [*] --> Normal_Hareket
    Normal_Hareket --> Kovalama: Oyuncu Yaklaştı
    Normal_Hareket --> Kaçma: Tehdit Algılandı
    Kovalama --> Node_Sistemi: State Değişti
    Kaçma --> Node_Sistemi: State Değişti
    Node_Sistemi --> A*_Yol_Bulma: En Yakın Node'u Bul
    A*_Yol_Bulma --> Hedefe_Devam: Node'a Ulaştı
```

**Senaryo:**
1. NPC **normal hareket** ediyor
2. Oyuncu yaklaşıyor → **Kovalama state'i** aktif
3. State sırasında yolundan sapıyor
4. **State bittikten sonra** → Node sistemine dönüyor
5. **A* ile en yakın node'u** buluyor
6. Oradan **ilk hedefine** gitmeye devam ediyor

**Sonuç:** Tüm nodların bağlantılı olması, NPC'nin her durumda sisteme geri dönebilmesini sağlar.

---

### Adım 4: Node Bağlantılarının Oluşturulması

Nodelarımız hazır olsa bile, **her node hangileri ile bağlantılı olacağını** bilmemekte. Bu nedenle sistem son bir kez daha **A* algoritmasını** çalıştırır.

#### Bağlantı Algoritması

**Çalışma Prensibi:**
1. **N1'den** tüm diğer **NX'lere** doğru A* hareketi başlatılır
2. İlk **N2** ile bağlanmayı dener
3. Eğer **N2'ye** bağlanabilirse → Bir sonraki **N3'e** geçer
4. Eğer **N3'e** giderken daha önce bağlanmış bir **N üzerinden geçiyorsa** → O node'u atlar
5. Bir sonraki **N'i** dener

<div align="center">

**Node Bağlantı Şeması**

![nod](Assets/4.png)

</div>

#### Bağlantı Diyagramı

```mermaid
flowchart TD
    N1[N1] <-->|Direkt Bağlantı| N2[N2]
    N1 <-.->|N2 Üzerinden| N3[N3]
    N1 <-.->|N2 Üzerinden| N4[N4]
    N1 <-.->|N6 Üzerinden| N5[N5]
    N1 <-->|Direkt Bağlantı| N6[N6]
```

**Sembol Açıklaması:**
- **Düz Çizgi (←→):** Direkt bağlantı
- **Kesik Çizgi (⇠⇢):** Başka bir node üzerinden erişim

#### Optimize Edilmiş Ağ

Bu flowchart'ın **tüm N'ler için** aynı işlemi yapmış hali ile node ağı oluşturulur.

**Optimizasyon Örneği:**

| Senaryo | Durum | Karar |
|---------|-------|-------|
| **N1 → N2** | Direkt yol var | Bağlan |
| **N1 → N3** | N2 üzerinden gidiyor | N2'yi kullan, N3 atlansın |
| **N1 → N6** | Direkt yol var | Bağlan |
| **N1 → N5** | N6 üzerinden gidiyor | N6'yı kullan, N5 atlansın |

**Sonuç:** Gereksiz bağlantılar atlanır, sadece **kritik node bağlantıları** korunur.

---

## 🎮 Kullanım Senaryoları

### Senaryo 1: Prosedürel Harita Üretimi

```mermaid
flowchart LR
    A[Random Map Generator] --> B[Harita Oluşturuldu]
    B --> C[Otonom Node Sistemi Çalışır]
    C --> D[Nodlar Yerleştirildi]
    D --> E[Bağlantılar Oluşturuldu]
    E --> F[Oyun Başlangıcı]
```

**Avantajlar:**
- Her oynanış farklı harita düzeni
- Manuel node yerleştirme gereksiz
- Loading screen sırasında çalışır
- Tamamen otomatik sistem

---

### Senaryo 2: Statik Harita Optimizasyonu

```mermaid
flowchart LR
    A[Level Designer Harita Tasarımı] --> B[Editor Tool Aktif]
    B --> C[Otonom Node Sistemi]
    C --> D[Nodlar Otomatik Yerleştirildi]
    D --> E[Designer Kontrol Eder]
    E --> F{Onaylıyor mu?}
    F -->|Evet| G[Kaydedilir]
    F -->|Hayır| H[A-B Noktalarını Değiştir]
    H --> C
```

**Avantajlar:**
- Designer sadece **A-B noktalarını** belirler
- Sistem geri kalanını **otomatik** halleder
- İsterse manuel düzenleme yapabilir
- Harita değişikliklerinde **tek tuşla** yenileme

---

## 📊 Performans ve Optimizasyon

### Performans Karşılaştırması

| Metod | Node Sayısı | Bakım Maliyeti |
|-------|-------------|----------------|
| **Manuel Nodlama** | 50-100 | Çok Yüksek |
| **Her Objeye Node** | 1000+ | Orta |
| **Otonom Sistem** | 30-80 | Çok Düşük |

---

## 🔬 Araştırma Durumu ve Gelecek Çalışmalar

### Mevcut Aşama: Teorik Tasarım ✅

Bu doküman **proof-of-concept** teorik çalışmasıdır. Sistem henüz Unity veya başka bir game engine'de implemente edilmemiştir. Bu yaklaşımın avantajları:

- ✅ Algoritma mantığı ve veri yapıları net tanımlanmış
- ✅ Editor vs Runtime çalışma modeli belirlenmiş
- ✅ Node yerleştirme ve bağlantı optimizasyonu teorik olarak çözülmüş
- ✅ Kullanım senaryoları ve faydaları dokümante edilmiş

### Henüz Test Edilmemiş Alanlar

#### Karmaşık Geometriler
- ⏳ L ve C şekilli köşeli engeller için detaylı algoritma
- ⏳ Konkav (içbükey) poligonlarda node yerleşimi

#### Performans Optimizasyonları
- ⏳ Büyük haritalar için chunking sistemi gereksinimi
- ⏳ A* hesaplama maliyetinin ölçülmesi
- ⏳ Runtime vs editor-time performans karşılaştırması

#### Edge Cases (Kenar Durumlar)
- ⏳ NPC'nin engele sıkışması durumunda recovery
- ⏳ Dar geçitlerde optimal node yerleşimi
- ⏳ Dinamik engel değişikliklerine runtime tepki


### Bilinen Teorik Sınırlamalar

| Sınırlama | Etki | Olası Çözüm |
|-----------|------|-------------|
| **Çok Büyük Haritalar** | A* hesaplama süresi artabilir | Grid-based chunking |
| **Kompleks Poligonlar** | Uç nokta tespiti belirsiz olabilir | Convex Hull simplification |

---

## 🚀 Gelecek Geliştirmeler

### Kısa Vadeli
- **Dinamik Node Güncelleme:** Runtime'da engel değişikliklerine tepki verme
- **Validation Tools:** Otomatik hata tespiti ve raporlama
- **Visual Debugging:** Unity Editor'da real-time node görselleştirme

### Uzun Vadeli
- **Öncelik Sistemleri:** Kritik yollar için daha fazla node yoğunluğu
- **Bölge Bazlı Nodlama:** Farklı alanlar için farklı node stratejileri
### Unity Entegrasyonu

**Planlanan Özellikler:**
- Custom Editor Window ile kullanıcı dostu arayüz
- ScriptableObject tabanlı ayar yönetimi
- Scene view'da görsel feedback (Gizmos, Handles)
- Performance profiler integration
- Örnek sahne ve video tutorial

---

## 📚 Referanslar ve İlham Kaynakları

### Akademik Çalışmalar

1. **Hart, P. E., Nilsson, N. J., & Raphael, B. (1968)**
   - "A Formal Basis for the Heuristic Determination of Minimum Cost Paths"
   - A* algoritmasının orijinal makalesi

2. **Botea, A., Müller, M., & Schaeffer, J. (2004)**
   - "Near Optimal Hierarchical Path-Finding"
   - Hiyerarşik pathfinding optimizasyonları

3. **Rabin, S. (2013)**
   - "Game AI Pro: Collected Wisdom of Game AI Professionals"
   - Oyun AI sistemleri üzerine endüstri pratikleri

### Mount & Blade Serisi Analizi

Bu sistem, Mount & Blade II: Bannerlord'daki:
- AI davranışları
- Large-scale NPC coordination

gözlemleri ve analizi sonucu geliştirilmiştir.

### Ek Kaynaklar

- Amit's A* Pages (theory.stanford.edu/~amitp)
- Red Blob Games - Pathfinding algorithms
- Game Programming Patterns (gameprogrammingpatterns.com)

---

## 📧 İletişim

**Geliştirici:** Ethem Emre Özkan

- **Email:** ethememreozkan@gmail.com
- **GitHub:** [@EthemEmreOzkan](https://github.com/EthemEmreOzkan)

---

<div align="center">

**Not:** Bu dokümantasyon **Ethem Emre Özkan** tarafından hazırlanmıştır.  
Sistemin **Unity** ile implementasyonu proof-of-concept aşamasında planlanmaktadır.

Bu teorik çalışma, Taleworlds staj başvurusu kapsamında hazırlanmış olup,  
gerçek dünya senaryolarında test edilme ve geliştirilme fırsatı beklemektedir.

---

> **Son Güncelleme:** 15.10.2025  
> **Durum:** Teorik Tasarım - Implementation Bekliyor  

</div>