# Görev 5 — Bireysel Değerlendirme

- **Hesaplamalar sırasında hangi sonuca ulaşmak sizi şaşırttı?**  
  Spam olarak işaretlenen e-postaların gerçekten spam olma olasılığının (%65,22), sezgisel olarak beklediğimden düşük çıkması şaşırtıcıydı; 46 uyarının 16'sının normal e-posta olması filtre gürültüsünü net biçimde gösterdi.
- **Yapay zekânın ürettiği hangi cevabı yetersiz buldunuz?**  
  Prompt deneyinde belirsiz e-postaya (S3) verilen tek kelimelik etiketler (özellikle P1 ve P2'nin kutupsal kararları) eksik gönderen/alan adı bilgisini hesaba katmadığı için yetersiz kaldı.
- **İnsan kontrolünün gerekli olduğu bir durum belirleyiniz.**  
  Güvenlik/hesap doğrulama içerikli ama bağlantı veya gönderen detayı net olmayan e-postalarda (S3) ve karar eşiğinin %55-%89 bandında kaldığı durumlarda insan incelemesi şarttır.
- **Sistemi geliştirme imkânınız olsaydı ilk olarak neyi değiştirirdiniz?**  
  Gönderen kimliği (SPF/DKIM/DMARC), URL/alan adı analizi ve eşik tabanlı karantina katmanını model skorunun önüne ekleyerek doğrudan engelleme eşiğini kalibre ederdim.
