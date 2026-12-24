# wa_bomber

Global numaralara (E.164) WhatsApp üzerinden toplu/yinelenen mesaj gönderen Node.js aracı. Azerbaycan yerel kısayolunu (`055…`, `050…`, `077…`, `070…` vb.) da kabul eder. Baileys (WebSocket) istemcisi kullanır; tarayıcı, Puppeteer veya Chrome gerektirmez.

## Gereksinimler

- Node.js **20+** (test edilen: v26.13.1)
- Bir WhatsApp hesabı (QR ile bir kez bağlanır)
- Hedef numaranın WhatsApp'ta kayıtlı olması

## Kurulum

```powershell
cd C:\Users\kamra\Downloads\BAL
npm init -y
npm i @whiskeysockets/baileys qrcode-terminal pino --prefix . --ignore-scripts
```

## Kullanım

```powershell
node wa_bomber.js <hedef> [adet]
```

`hedef` zorunludur. İlk çalıştırmada terminale QR basar:

1. WhatsApp → **Bağlı Cihazlar** → **Cihaz Bağla**
2. Ekranda **en son** görünen QR'ı okut
3. `session linked` → `target: +994551234567  count: 20` → `[+] 1/20 ...` → `done: 20 messages sent`

Oturum `./baileys_auth` klasöründe saklanır; sonraki çalıştırmalarda QR gerekmez.

### Argümanlar

| Argüman | Zorunlu | Varsayılan | Açıklama |
|---|---|---|---|
| `hedef` | Evet | — | AZ yerel (`055…`, `050…`, `077…`, `070…`) veya global E.164 (`+90…`, `+44…`, `+1…`, `+994…`) |
| `adet` | Hayır | `20` | Gönderilecek mesaj sayısı |

### Örnekler

```powershell
node wa_bomber.js 0551234567                 # AZ 055, 20 mesaj
node wa_bomber.js 0501234567 100             # AZ 050, 100 mesaj
node wa_bomber.js 0771234567 10              # AZ 077 (Nar)
node wa_bomber.js 0701234567 10              # AZ 070 (Nar)
node wa_bomber.js 0511234567 10              # AZ 051
node wa_bomber.js 0991234567 10              # AZ 099
node wa_bomber.js +994551234567 20           # ülke koduyla AZ
node wa_bomber.js 994501234567 10            # baştaki + olmadan AZ
node wa_bomber.js +905321234567 10           # Türkiye
node wa_bomber.js +447911123456 10           # Birleşik Krallık
node wa_bomber.js +14155550123 10            # ABD
node wa_bomber.js 0090501234567 10           # 00 ile global
```

> Yukarıdaki numaralar örnektir; kendi hedefini yaz.

## Yapılandırma

`wa_bomber.js` başındaki sabitler:

| Sabit | Varsayılan | Açıklama |
|---|---|---|
| `COUNT` | `20` | Varsayılan mesaj adedi (argümanla değiştirilebilir) |
| `MIN_DELAY_MS` / `MAX_DELAY_MS` | `150` / `450` | Dalgalar arası rastgele bekleme |
| `MAX_MESSAGES_PER_MIN` | `240` | Dakikalık üst sınır (throttle) |
| `BATCH` | `5` | Aynı anda gönderilen paralel mesaj sayısı |
| `MESSAGES` | 5 farklı şablon | Dönerli mesaj havuzu |

Hız için: `BATCH` ve `MAX_MESSAGES_PER_MIN` değerlerini **birlikte** artır. WhatsApp `rate-overlimit` döndürmeye başlarsa `BATCH` 3'e, tavan 120'ye çek.

## Numara doğrulama

`normalizeNumber()` sırasıyla:

1. Rakam dışı karakterleri siler (`+`, boşluk, tire)
2. `+` ile başlıyorsa doğrudan global E.164 kabul eder
3. `00` ile başlıyorsa atar, kalanı global kabul eder (`0044…` → `44…`)
4. `994` ile başlıyorsa AZ olarak işler
5. `0XX…` (10 hane) ise baştaki `0`'ı atıp `994` ekler → `994 + 9 hane`
6. 9 haneliyse AZ yerel kabul eder → `994 + 9 hane`
7. Bunların dışındaki 8–15 hane global E.164 sayılır (ör. `905321234567`, `447911123456`)

Azerbaycan için kabul edilen mobil prefix'ler: **10, 50, 51, 55, 70, 77, 99**.

Geçersiz numarada çıkış kodu `2` ile durur (`[x] invalid number: ...`).

## Nasıl çalışır

- `useMultiFileAuthState('./baileys_auth')` — oturum kimlik bilgileri diske yazılır, `creds.update` olayında kaydedilir.
- `fetchLatestBaileysVersion()` — WhatsApp Web protokol sürümü çekilir.
- `connection.update` — `qr` basılır, `open` gelince gönderim döngüsü başlar.
- `sock.onWhatsApp(DIGITS)` — numaranın WhatsApp'ta olup olmadığı kontrol edilir; yoksa çıkış kodu `3`.
- Döngü: `BATCH`'li dalgalar → `sock.sendMessage(chatId, { text })` → rastgele bekleme.
- `connection.close` — `loggedOut` (401) değilse 2 saniye sonra otomatik yeniden bağlanır.

Çıkış kodları: `0` tamam, `1` beklenmeyen hata, `2` geçersiz numara eksik/hatalı, `3` numara WhatsApp'ta değil, `4` oturum düşmüş.

## Sorun giderme

| Belirti | Sebep | Çözüm |
|---|---|---|
| `usage: node wa_bomber.js <number> [count]` | `hedef` verilmemiş | Numarayı argüman olarak ekle |
| QR sürekli yenileniyor | Eski QR okutuluyor | En son görüneni okut |
| `logged out; delete ./baileys_auth and relink` | Oturum düşmüş | `Remove-Item -Recurse -Force .\baileys_auth` → tekrar çalıştır, QR okut |
| `number is not on WhatsApp` | Numara kayıtlı değil veya hatalı | Numarayı doğrula |
| `connection closed (...)` tekrar tekrar | Ağ / WhatsApp engeli | İnternet ve proxy durumunu kontrol et |
| `rate-overlimit` satırları | Gönderim çok hızlı | `BATCH` ↓, `MAX_MESSAGES_PER_MIN` ↓, gecikme ↑ |
| Mesajlar `[-] send failed:` ile düşüyor | Oturum otomatik kapanmış olabilir | Script yeniden bağlanır; birkaç saniye sonra tekrar dene |

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `wa_bomber.js` | Ana araç (Baileys sürümü) |
| `wa_bomber_www_backup.js` | Eski puppeteer / whatsapp-web.js sürümü (yedek) |
| `baileys_auth/` | Oturum bilgileri (ilk QR sonrası oluşur) |
| `.wwebjs_auth/` | Eski sürümün oturum klasörü (kullanılmıyor, silinebilir) |
| `README.md` | Bu dosya |
| `package.json` / `package-lock.json` | Bağımlılıklar |
| `node_modules/` | Kurulu paketler |

## Notlar

- Mesajlar `@s.whatsapp.net` JID'sine gönderilir; hedef kişi kayıtlı değildir, WhatsApp mesajı normal bir sohbet olarak gösterir.
- Tek oturum tek gönderen kimliğidir. Ölçek için farklı WhatsApp hesaplarıyla birden fazla `baileys_auth` klasörü kullanılabilir.
- `MESSAGES` fonksiyonları her mesajda yeni kod/zaman üretir; aynı metni tekrar tekrar göndermek algoritmik spam tespitine daha çok takılır.
- Kodda kişisel numara gömülü değildir; hedef her çalıştırmada argümanla verilir.
