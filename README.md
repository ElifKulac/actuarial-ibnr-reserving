# Aktüeryal Hasar Rezervi (IBNR) Modellemesi ve Veri Mühendisliği

Bu projede, 2019–2025 yılları arasını kapsayan 15.000+ satırlık ham kasko ve trafik hasar kayıtları üzerinden uçtan uca veri temizleme, kümülatif hasar üçgeni inşası ve **Chain-Ladder (Zincir Merdiven)** yöntemiyle IBNR (Gerçekleşmiş Ama Raporlanmamış Hasarlar) rezerv hesaplaması gerçekleştirilmiştir.

## Proje Aşamaları
1. **Veri Mühendisliği ve Temizliği (`02_veri_temizleme.ipynb`):**
   - Mükerrer kayıtların elenmesi ve branş metinlerinin standartlaştırılması.
   - Mantıksal tarih tutarsızlıklarının (`Bildirim < Kaza`, `Ödeme < Bildirim`) filtrelenmesi.
   - Negatif (rücu/iptal) kayıtların net hasar maliyetini korumak amacıyla korunması.
   - Gelişim faktörlerini bozacak 1.000.000 ₺ üzeri **14 adet büyük hasarın** ayrıştırılması.
2. **Hasar Üçgeni ve Chain-Ladder Modellemesi (`03_hasar_ucgeni_ve_ibnr.ipynb`):**
   - Tekil hasar kayıtlarının Kaza Yılı ve Gelişim Yılı bazında artımlı ve kümülatif üçgenlere dönüştürülmesi.
   - Yaş-yaş gelişim faktörlerinin (LDF) hesaplanması ve nihai hasar projeksiyonu.

## Temel Bulgular (2025 Kesit Tarihi İtibarıyla)
- **Gelişim Faktörleri (LDF):** `0->1: 1.9763` | `1->2: 1.0698` | `2->3: 1.0089` | `3->4: 1.0010`
- **Normal Hasarlar IBNR Rezervi:** 22,430,004 ₺ (Bunun 19.18 Milyon ₺'si 2025 kaza yılına aittir).
- **Portföy Genel Nihai Hasar Toplamı:** 333,325,763 ₺ (257.46 Milyon ₺ normal hasar + 75.86 Milyon ₺ büyük hasar).

## Kullanılan Teknolojiler
- Python (Pandas, NumPy), Jupyter Notebook

