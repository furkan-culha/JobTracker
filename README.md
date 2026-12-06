# 💼 Job Tracker App

## 📌 Proje Hakkında

**Job Tracker**, iş başvurularını tek bir platform üzerinden kolayca yönetmek ve takip etmek için geliştirilmiş bir web uygulamasıdır.

Kullanıcılar yeni iş başvuruları ekleyebilir, mevcut başvurularını düzenleyebilir, silebilir ve başvuru süreçlerini durumlarına göre takip edebilir. Modern dark tema arayüzü ve Redux Toolkit ile yönetilen state yapısı sayesinde kullanıcı dostu bir deneyim sunar.

---

## 📸 Ekran Görüntüsü

![Job Tracker Demo](./JobTracker.gif)

## ✨ Özellikler

- **Başvuru Ekleme:** Yeni iş başvuruları oluşturma.
- **Başvuru Düzenleme:** Mevcut başvuru bilgilerini güncelleme.
- **Başvuru Silme:** İstenmeyen başvuruları kaldırma.
- **Durum Takibi:** Başvuruları durumlarına göre takip etme.
- **Filtreleme:** Kabul Edildi, Beklemede ve Reddedildi durumlarına göre başvuruları listeleme.
- **API Entegrasyonu:** Axios kullanarak API üzerinden veri alışverişi yapma.
- **State Yönetimi:** Redux Toolkit ile merkezi state yönetimi.
- **Modern Arayüz:** SCSS Modules kullanılarak oluşturulmuş dark tema tasarımı.

## 🛠️ Kullanılan Teknolojiler

| Teknoloji | Kullanım Amacı |
|---|---|
| React.js | Kullanıcı arayüzü oluşturma |
| Redux Toolkit | Global state yönetimi |
| React Router DOM | Sayfa yönlendirmeleri |
| Axios | API istekleri ve veri alışverişi |
| SCSS Modules | Bileşen bazlı stil yönetimi |
| JSON Server | Yerel backend simülasyonu |

## 📂 Başvuru Durumları

Uygulamada iş başvuruları üç farklı durum üzerinden takip edilir:

- <badge color="success">Kabul Edildi</badge> Başvurunun olumlu sonuçlandığı durum.
- <badge color="warning">Beklemede</badge> Henüz sonuçlanmamış başvurular.
- <badge color="danger">Reddedildi</badge> Olumsuz sonuçlanan başvurular.

## 🧠 Kullanım

1. **Yeni Başvuru:** Yeni Başvuru sekmesinden iş başvurusu ekleyebilirsin.
2. **Düzenleme:** Başvuru kartlarındaki düzenleme butonuyla bilgileri güncelleyebilirsin.
3. **Silme:** Silme butonuyla başvuruları kaldırabilirsin.
4. **Filtreleme:** Başvurularını Kabul Edildi, Beklemede veya Reddedildi durumlarına göre görüntüleyebilirsin.

Tüm başvuru verileri yerel JSON Server üzerinde saklanır.

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler

- [Node.js](https://nodejs.org/)
- npm

### 1. Projeyi klonla

```bash
git clone https://github.com/furkan-culha/JobTracker.git
```

### 2. Proje klasörüne gir

```bash
cd JobTracker
```

### 3. Bağımlılıkları yükle

```bash
npm install
```

### 4. JSON Server'ı başlat

```bash
npx json-server --watch db.json --port 5000
```

### 5. React uygulamasını başlat

Yeni bir terminal açarak:

```bash
npm start
```

> **Not:** JSON Server komutundaki `db.json` dosya adının ve `npm start` komutunun projenin gerçek yapılandırmasıyla uyumlu olduğundan emin ol.

## ⚖️ Lisans ve Kullanım

Bu proje eğitim ve kişisel gelişim amacıyla geliştirilmiştir.
