# Görev 2 — Yapay Zekânın Hatalarını Bulma

Aşağıda yapay zekâ aracının sistem hakkındaki ifadeleri **0-2 veri seti** kullanılarak değerlendirilmiştir:

1. **"Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."**
   - **Değerlendirme:** Yanlış.
   - **Neden ve Düzeltme:** Toplam 200 e-postanın $TP + TN = 30 + 144 = 174$ tanesi doğru sınıflandırılmıştır (doğruluk: $\%87$). Kalan $FP + FN = 16 + 10 = 26$ e-posta hatalı sınıflandırılmıştır.

2. **"Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."**
   - **Değerlendirme:** Yanlış.
   - **Neden ve Düzeltme:** İlk ifade **Recall (Duyarlılık)**, ikinci ifade **Precision (Kesinlik)** metrikleridir; paydaları farklıdır. Veri setinde Recall $= 30/40 = 0{,}75$ $(\%75)$, Precision $= 30/46 \approx 0{,}6522$ $(\%65{,}22)$'dir.

3. **"Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."**
   - **Değerlendirme:** Yanlış.
   - **Neden ve Düzeltme:** Güven skoru bir olasılık/öngörü düzeyidir, sıfır hata garantisi vermez. Kalibrasyon bozukluğu, dağılım kayması veya uç örnekler nedeniyle yüksek güvenle bile yanlış sınıflandırma yapılabilir.

4. **"Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."**
   - **Değerlendirme:** Yanlış.
   - **Neden ve Düzeltme:** Yanlış pozitifler (FP) iş, sınav, fatura veya acil bildirimlerin kaçırılmasına yol açar. Bu veri setinde normal e-postaların $\%10$'u ($16/160$) yanlışlıkla spam olarak işaretlenmektedir.

5. **"Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."**
   - **Değerlendirme:** Yanlış.
   - **Neden ve Düzeltme:** Belirsiz skorlarda, yüksek riskli kararlarda ve periyodik denetimlerde insan onayı (human-in-the-loop) hatalı engellemeleri ve kaçırılan spamları azaltır.
