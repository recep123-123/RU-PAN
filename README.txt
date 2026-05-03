OMNINOMICS Trade Engine v5.0.0
================================

Vercel uyumlu paket. Önceki versiyonlardan (v4.7.x) gelen tüm yazılımsal ve
trade stratejisi sorunları düzeltilmiş halidir.

İçerik
------
- index.html
- api/market.js
- api/liquidity.js
- api/attention.js
- vercel.json
- README.txt

Yükleme
-------
1. Bu paketi GitHub repo'ya yükle (root'a koy).
2. Vercel'e gir, "Add New > Project".
3. GitHub repo'yu seç.
4. "Framework Preset" = Other.
5. Build/Output ayarına dokunma.
6. Deploy.


v5.0.0 değişiklikleri
=====================

Trade stratejisi düzeltmeleri (kritik)
--------------------------------------
1. Look-ahead bias düzeltildi: backtest'te sinyal bar i'de oluşur, entry bar i+1
   open'da olur. Önceki versiyon sinyali ürettiği barın kapanışında giriyor,
   sonuçları sistematik olarak şişiriyordu.
2. TP'ler S/R direnç/destek bantlarıyla cap'lendi: TP fiyatı en yakın direnç
   bandının ATR×0.3 altına/üstüne çekiliyor. Winner'lar artık dirençten
   dönmeden çıkış alıyor.
3. VWAP session-reset: 1d/4h'da daily, 1h/15m/5m'de daily reset uygulanır.
   Önceki kümülatif VWAP yanıltıcıydı.
4. Slope ATR-relative: dirPressure'da slope volatilite ile normalize edildi.
   Yüksek-volatilite altcoinlerde false-positive azaldı.
5. decide() simetrik: STRONG_LONG ve STRONG_SHORT eşikleri eşitlendi
   (harmony >= 63 her ikisi için). BREAKDOWN zorunluluğu kaldırıldı.
6. Real liquidity skoru: orderbook depth verisi (bid/ask USD, spread bps,
   imbalance) Field Model'e entegre edildi. Eski "liqPressure" yeniden
   adlandırıldı: "volumeFlow" (dürüstlük adına).
7. Resonance n>=10 zorunluluğu: tek bir benzer geçmiş örneği için bias
   üretilmez. Confidence interval eklendi.
8. BTC context tam aktarımı: BTC entropy/state/funding altcoin analizine
   girer; BTC kaos/breakdown'da altcoin sinyalleri otomatik downgrade.
9. Position sizing limits: tek pozisyon hesabın max %25'ini geçemez,
   portföy total risk max %4 ile sınırlı.
10. Fakeout follow-through: 2 bar onay bekler, anlık spike'lar fakeout
    sayılmaz.
11. DISTRIBUTION state aktif: high entropy + falling momentum + high volume
    durumunda dağıtım fazı tanınır.
12. Funding rate Field Model'e entegre: extreme funding (>%0.1) sinyal
    yönüne karşıt etki yapar (long crowding dipte short fırsatı, vb.).

Yazılımsal düzeltmeler
----------------------
1. getDerivatives çift tanımı kaldırıldı, tek versiyon.
2. Vercel API'lerde paralel mirror fetch (Promise.any) — eski sıralı
   fallback worst-case 48s sürüyordu, şimdi 5s per-request.
3. Page dispatch ternary zinciri lookup map'e dönüştürüldü.
4. runBt incremental indicator hesabı: O(n²) → O(n).
5. CSP meta tag eklendi (XSS koruma).
6. setInterval ayarlardan dinamik güncelleniyor (refreshSec değişikliğinde
   eski interval iptal edilir).
7. AbortController: TF değişiminde önceki refresh iptal edilir.
8. alert() yerine toast component.
9. Vercel.json cache çelişkisi çözüldü.
10. Form input'larında scroll/değer korunması.

Geriye uyumluluk
----------------
- Mevcut localStorage anahtarları korunur (omni_v2_terminal, omni_paper,
  omni_signal_journal, omni_notes_v2, omni_api_keys).
- Tüm 58 sayfa erişilebilir durumda.
- Settings'teki coin listesi, ağırlıklar, risk parametreleri bozulmaz.
