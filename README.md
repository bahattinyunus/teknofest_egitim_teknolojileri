<!-- TEKNOFEST-REPOSITORY-NAME:START -->
> **Canonical repository:** `teknofest-egitim-teknolojileri-bilgeders`
<!-- TEKNOFEST-REPOSITORY-NAME:END -->

<p align="center">
  <a href="https://www.teknofest.org/">
    <img src="https://img.shields.io/badge/TEKNOFEST_PROJECT-ARAT_DYNAMICS-0B3D91?style=for-the-badge" alt="TEKNOFEST Project by Arat Dynamics" />
  </a>
</p>

﻿# <div align="center">🏛️ BİLGE DERS: ELITE - ANSİKLOPEDİK REHBER 🏛️</div>

<div align="center">
  <img src="https://img.shields.io/badge/VERSION-2.0.0_STABLE-blue?style=for-the-badge&logo=gitbook" alt="Version">
  <img src="https://img.shields.io/badge/ARCH-NEUROMORPHIC_MESH-orange?style=for-the-badge&logo=intel" alt="Arch">
  <img src="https://img.shields.io/badge/UX-HOLOGRAPHIC_XR-cyan?style=for-the-badge&logo=meta" alt="UX">
  <img src="https://img.shields.io/badge/LOCATION-OF__TRABZON-red?style=for-the-badge&logo=googlemaps" alt="Location">
</div>

---

## 📖 Giriş ve Vizyon: BİLGE DERS 5.0
**EdTech-Architect: Elite**, eğitimin dijital dönüşümünde "BİLGE DERS 5.0" evresini temsil eder. Bu evre, teknolojinin sadece bir araç değil, öğrencinin bilişsel süreçleriyle entegre bir "yardımcı beyin" olduğu süreci ifade eder. Sistem, öğrenmeyi pasif bir bilgi aktarımından, aktif bir "sinaptik inşaya" dönüştürür.

### Temel Hedefler
- **Bireysel Adaptasyon:** Müfredatın %100 oranında öğrenci potansiyeline göre şekillenmesi.
- **Mekansal Süreklilik:** Fiziksel sınıf sınırlarının XR ile ortadan kaldırılması.
- **Küresel Erişim:** İnternet erişimi kısıtlı bölgelerde bile kesintisiz, senkronize eğitim.

---

## 🧠 Bölüm 1: Teorik Temeller

### 1.1 Bilişsel Yük Teorisi (Cognitive Load Theory)
Sistem, John Sweller tarafından geliştirilen **Bilişsel Yük Teorisi**'ni temel alır. `SynapticEngine`, öğrencinin çalışma belleği üzerindeki "dışsal yükü" (extraneous load) azaltırken, "asli yükü" (germane load) maksimize eder.
- **Tespit:** Mikro-jest analizi ve puanlama dalgalanmaları üzerinden bilişsel yorgunluk tespiti.
- **Müdahale:** Zorluk seviyesinin dinamik olarak daraltılması veya genişletilmesi.

### 1.2 Nöromorfik Adaptasyon
Geleneksel Lineer Öğrenme yollarının aksine, sistemimiz her öğrenci için benzersiz bir **Öğrenme Grafiği** oluşturur. Bu grafik, yapay sinir ağları tarafından sürekli olarak "budanır" veya "filizlenir".

---

## ⚙️ Bölüm 2: Sinaptik Motor (Synaptic Engine) Teknik Analizi

`SynapticEngine` projenin beynidir. Sadece bir analiz aracı değil, kararlı bir karar verme merkezidir.

### 2.1 Matematiksel Model
Öğrenci performansı $P(t)$, aşağıdaki değişkenlerin bir fonksiyonu olarak modellenir:
$$P(t) = \int_{0}^{t} \left( \alpha \cdot I(s) - \beta \cdot D(s) \right) ds$$
- $I(s)$: Etkileşim kalitesi (Interaction quality)
- $D(s)$: Zorluk katsayısı (Difficulty coefficient)
- $\alpha, \beta$: Kişiselleştirilmiş öğrenme katsayıları.

### 2.2 Kod Yapısı ve Algoritmalar
- **Dynamic Curriculum Routing:** `Module_A1`'den `Module_X9`'a geçiş kararı, sadece doğru cevaplara değil, cevaplama süresindeki "jitter" (sapma) miktarına göre verilir.
- **Neuromorphic Index:** Öğrencinin konuyu kavrama derinliğini temsil eden 0.0-1.0 arası bir metrik.

---

## 🥽 Bölüm 3: Holografik Katman (Holographic Layer) & Mekansal UX

Eğitim materyalleri artık düz ekranlara hapsolmuş değildir.

### 3.1 XR Rendering Pipeline
Holografik katman, **Spatial Computing** prensiplerini kullanır.
- **Poly Count Management:** Cihazın işlem gücüne göre 2.4M poligondan 500K poligon düzeyine dinamik geçiş (LOD - Level of Detail).
- **Gesture Recognition:** Öğrencinin 3D modellerle (örneğin bir molekül yapısıyla) el hareketleriyle etkileşime girmesi sağlanır.

### 3.2 Immersive Presence (Sürükleyicilik)
Öğrenci, "Quantum Physics" modülüne girdiğinde, sadece videoları izlemekle kalmaz; atomların içinde dolaşarak de-Broglie dalga boylarını görsel olarak manipüle edebilir.

---

## 📡 Bölüm 4: Küresel Mesh Senkronizasyonu (Mesh Sync)

En büyük teknolojik engellerden biri olan "bağlantı sorunu" bu katman ile çözülür.

### 4.1 Offline-First Mimarisi
- **Local Cache Integration:** Öğrencinin tüm ilerlemesi yerel bir SQLite veya NoSQL önbelleğinde şifrelenmiş olarak tutulur.
- **P2P Propagation:** Bir cihaz internete bağlandığında, mesh ağındaki diğer cihazlara (LoRa veya Bluetooth üzerinden) "diff" paketlerini göndererek tüm ağı günceller.

### 4.2 Senkronizasyon Protokolü
1. **Nexus Handshake:** Sunucuyla güvenli bağlantı.
2. **Delta Extraction:** Sadece değişen verilerin (delta) paketlenmesi.
3. **Conflict Resolution:** Birden fazla cihazdan gelen verilerin zaman damgası (timestamp) bazlı çakışma yönetimi.

---

## 🗺️ Sistem Mimarisi (Genişletilmiş)

```mermaid
graph LR
    subgraph "Beyin Katmanı"
        SE[Synaptic Engine] --- DB[(Neuromorphic Data)]
        SE --> |Analiz| AP[Adaptive Path]
    end
    
    subgraph "Deneyim Katmanı"
        AP --> HL[Holographic Layer]
        HL --> |Girdi| UX[Spatial Interaction]
        UX --> SE
    end
    
    subgraph "Ağ Katmanı"
        SE <--> MS[Mesh Sync]
        MS <--> |LoRa/BLE| PEERS[Peer Nodes]
        MS <--> |Fiber/LTE| CLOUD[Nexus Cloud Service]
    end

    style SE fill:#1a1a1a,stroke:#00d2ff,color:#fff
    style HL fill:#1a1a1a,stroke:#00d2ff,color:#fff
    style MS fill:#1a1a1a,stroke:#ffcc00,color:#fff
    style CLOUD fill:#333,stroke:#fff,color:#fff
```

---

## 🚀 Başlangıç ve Kullanım

### Kurulum
```bash
git clone https://github.com/bahattinyunus/teknofest-egitim-teknolojileri-bilgeders.git
cd teknofest-egitim-teknolojileri-bilgeders
pip install -r requirements.txt # Varsa
```

### Komuta Merkezi Paneli
Sistemin çalışma mantığını test etmek için gelişmiş CLI dashboard'u başlatın:
```powershell
python dashboard.py
```

---

## ❓ Sıkça Sorulan Sorular (SSS)

**S: Synaptic Engine verilerimi nasıl saklıyor?**
C: Tüm veriler yerel cihazda AES-256 ile şifrelenir ve sadece anonimleştirilmiş metrikler Nexus bulutuna aktarılır.

**S: VR başlığım yoksa sistemi kullanabilir miyim?**
C: Evet. `HolographicLayer`, AR (Mobil) ve 2D Web Modu ile geriye dönük uyumludur.

---

## 👤 Geliştirici Bilgileri

<div align="center">
  <table style="border: none;">
    <tr>
      <td align="center">
        <img src="https://github.com/bahattinyunus.png" width="120px" style="border-radius: 50%; border: 4px solid #00d2ff;"><br>
        <h2 style="margin: 0;">Bahattin Yunus Çetin</h2>
        <p><b>Lead EdTech Architect & AI Engineer</b></p>
      </td>
    </tr>
  </table>

  <p>
    <a href="https://github.com/bahattinyunus"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
    <a href="https://linkedin.com/in/bahattinyunus"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  </p>
</div>

---
<div align="center">
  <sub>Elite EdTech Ecosystem © 2025. Tüm Hakları Saklıdır. // OF, TRABZON</sub>

</div>
<p align="center">
  <img src="https://img.shields.io/badge/Powered%20By-TEKNOFEST-red?style=for-the-badge&logo=rocket&logoColor=white" alt="TEKNOFEST Support">
</p>



<p align="center">
  <img src="https://img.shields.io/badge/TEKNOFEST-2026-0B3D91?style=for-the-badge&logoColor=white" alt="TEKNOFEST 2026" />
  <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-111827?style=for-the-badge" alt="Arat Dynamics Engineering" />
</p>

<h3 align="center">TEKNOFEST Projesi</h3>

<p align="center">
  <strong>İnovasyon · Mühendislik · Geleceğin Teknolojileri</strong><br/>
  <sub>Designed &amp; engineered by <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a></sub><br/>
  <sub>Bahattin Yunus ÇETİN</sub>
</p>

<p align="center">
  <a href="https://www.teknofest.org/">TEKNOFEST</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ARAT-DYNAMICS">Arat Dynamics</a>
</p>
