# Görev 1 — Veri Analizi ve Olasılık

## Veri Seti (0-2 Aralığı)
- **Toplam e-posta ($N$):** 200
- **Gerçek spam ($P_{\text{gerçek}}$):** 40
- **Gerçek normal ($N_{\text{gerçek}}$):** $200 - 40 = 160$
- **Spam olarak işaretlenen ($\hat{P}$):** 46
- **Tespit edilemeyen gerçek spam ($FN$):** 10

## Temel Sınıf Sayımlarının Hesaplanması
1. **Doğru tespit edilen spam ($TP$):**
   $$TP = \text{Gerçek spam} - FN = 40 - 10 = 30$$
2. **Yanlışlıkla spam olarak işaretlenen normal e-posta ($FP$):**
   $$FP = \text{Spam olarak işaretlenen} - TP = 46 - 30 = 16$$
3. **Doğru sınıflandırılan normal e-posta ($TN$):**
   $$TN = \text{Gerçek normal} - FP = 160 - 16 = 144$$

## Dört Sınıflandırma Sonucu Tablosu
| Durum | Gerçek Spam (40) | Gerçek Normal (160) | Toplam |
| :--- | :---: | :---: | :---: |
| **Spam olarak işaretlenen** | $TP = 30$ | $FP = 16$ | 46 |
| **Normal olarak işaretlenen** | $FN = 10$ | $TN = 144$ | 154 |
| **Toplam** | **40** | **160** | **200** |

## Olasılık Hesaplamaları

### 1. Bir e-postanın gerçekten spam olma olasılığı — $P(\text{Spam})$
$$P(\text{Spam}) = \frac{40}{200} = 0{,}20 \quad (\%20)$$

### 2. Gerçek bir spam e-postanın sistem tarafından tespit edilme olasılığı (Duyarlılık / Recall) — $P(\text{Tahmin=Spam} \mid \text{Gerçek=Spam})$
$$P(\text{Tahmin=Spam} \mid \text{Gerçek=Spam}) = \frac{TP}{TP + FN} = \frac{30}{30 + 10} = \frac{30}{40} = 0{,}75 \quad (\%75)$$

### 3. Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (Kesinlik / Precision) — $P(\text{Gerçek=Spam} \mid \text{Tahmin=Spam})$
$$P(\text{Gerçek=Spam} \mid \text{Tahmin=Spam}) = \frac{TP}{TP + FP} = \frac{30}{30 + 16} = \frac{30}{46} \approx 0{,}6522 \quad (\%65{,}22)$$

### 4. Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı (FPR) — $P(\text{Tahmin=Spam} \mid \text{Gerçek=Normal})$
$$P(\text{Tahmin=Spam} \mid \text{Gerçek=Normal}) = \frac{FP}{FP + TN} = \frac{16}{16 + 144} = \frac{16}{160} = 0{,}10 \quad (\%10)$$
