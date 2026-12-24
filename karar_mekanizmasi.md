# Görev 3 — Karar Mekanizması Tasarlama

## Karar Aralıkları
- **Sistem 1 (Yüksek engelleme / agresif spam filtresi):**
  - Spam (doğrudan engelle): $\ge \%70$
  - İnsan kontrolü (karantina/inceleme): $\%40 - \%69$
  - Normal (gelen kutusu): $< \%40$
- **Sistem 2 (Düşük yanlış pozitif / korumalı filtre):**
  - Spam (doğrudan engelle): $\ge \%90$
  - İnsan kontrolü (karantina/inceleme): $\%55 - \%89$
  - Normal (gelen kutusu): $< \%55$

## E-Posta Skorları ve Karşılaştırmalı Sonuç Tablosu
| E-posta | Spam Skoru | Sistem 1 Kararı | Sistem 2 Kararı |
| :---: | :---: | :--- | :--- |
| **A** | %98 | Spam | Spam |
| **B** | %85 | Spam | İnsan kontrolü |
| **C** | %67 | İnsan kontrolü | İnsan kontrolü |
| **D** | %52 | İnsan kontrolü | Normal |
| **E** | %29 | Normal | Normal |
| **F** | %8 | Normal | Normal |

## Tercih ve Gerekçe
- **Tercih edilen sistem:** **Sistem 2**
- **Neden:** 0-2 veri setinde sistemin kesinliği (%65,22) görece düşüktür ve normal e-postaların %10'u yanlışlıkla spam'e düşmektedir. Sistem 2, yüksek güven (%90+) olmadan doğrudan engelleme yapmayarak kritik e-postaların kaybolma riskini azaltır; orta bandı (%55-%89) insan kontrolüne yönlendirir.
