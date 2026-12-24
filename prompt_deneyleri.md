# Görev 4 — Prompt Deneyi

## Kurgusal E-Postalar
1. **Açık Spam (S1):** *"TEBRİKLER! 50.000 TL kazandınız. Hemen şu linke tıklayıp kart bilgilerinizi girin: bit.ly/odul-al"*
2. **Açık Normal (S2):** *"Hocam merhaba, YZP105 dersi grup çalışması taslağını ekte paylaşıyorum. Müsait olduğunuzda geri dönüş rica ederim."*
3. **Belirsiz (S3):** *"Hesabınızda yeni bir oturum açıldı. Güvenlik doğrulaması için kurum portalından kontrol ediniz."*

## Promptlar
- **Basit Prompt (P1):** *"Bu e-posta spam mi normal mi? Kısa cevap ver."*
- **Geliştirilmiş Prompt (P2):** *"Sen bir e-posta güvenlik analistisin. E-postayı kimlik avı, aciliyet, bağlantı/ek ve bağlam açısından değerlendirip Spam, Normal veya Belirsiz olarak sınıflandır ve kısa gerekçe yaz."*
- **Düzeltilmiş Prompt (P3 — Belirsiz e-posta için):** *"E-posta kurumsal doğrulama içeriyorsa doğrudan Spam deme; sahte alan adı veya doğrudan şifre talebi yoksa 'Belirsiz - İnsan Kontrolü' etiketi ver ve hangi sinyalin eksik olduğunu belirt."*

## Karşılaştırmalı Sonuç Tablosu
| E-posta | P1 (Basit) Çıktısı | P2 (Geliştirilmiş) Çıktısı | Değerlendirme / Hata Notu |
| :--- | :--- | :--- | :--- |
| **S1 (Spam)** | Spam | Spam (aciliyet + ödül vaadi + şüpheli link) | İki prompt da doğru; P2 gerekçelendirme sağlıyor. |
| **S2 (Normal)** | Normal | Normal (ders/akademik bağlam) | İki prompt da tutarlı ve doğru. |
| **S3 (Belirsiz)** | Normal | Spam (yüksek risk varsayımı) | P1 aşırı iyimser, P2 aşırı agresif; bağlam eksikliği var. |

## P3 Deneyi (S3 Üzerinde)
- **Çıktı:** `Belirsiz - İnsan Kontrolü` (Gerekçe: Kurumsal güvenlik uyarısı bulunuyor ancak gönderen adresi ve yönlendirme URL'si metinde yer almadığından doğrudan engelleme riskli.)
