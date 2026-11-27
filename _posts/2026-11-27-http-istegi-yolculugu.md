---
layout: post
title: "Bir HTTP isteğinin yolculuğu"
date: 2026-11-27
---


Terminale `curl https://example.com` yazdım ve bu işlemi Wireshark ile izledim. Bilgisayar ilk olarak "example.com hangi IP'de?" diye sordu, DNS cevap verdi. Sonra TCP ile o IP adresinin 443 portuna bağlantı kurdu. TLS aşamasında karşı tarafla el sıkışıp şifreli anahtar oluşturdu. En son HTTP devreye girdi ve bu şifreli bağlantı üzerinden GET / isteğini gönderdi. Bu istek anahtar olmadan okunamaz.

## 0. Düzenek
Mac'te Wireshark ile Wi-Fi (en0) trafiğini izledim. Aynı siteye iki kez gittim: önce http (şifresiz), sonra https (S = Secure, şifreli). Çalıştırdığım iki komut:

```
curl -s http://example.com -o /dev/null
curl -s https://example.com -o /dev/null
```

## 1. DNS: "example.com nerede?"
`curl` bağlantı kurmak için ilk olarak example.com'un IP adresine ihtiyaç duyar. Wireshark görüntüleme filtresine `dns` yazınca iki paket gördüm: 936 numaralı pakette Mac (192.168.1.43) modeme (192.168.1.1) sorgu (query) gönderdi, 937 numaralı pakette cevap (response) geldi. DNS bunu UDP 53 portu üzerinden yapıyor. Cevap paketini seçince Wireshark, Domain Name System → Answers bölümünde iki IPv4 adresi (A kaydı) gösterir: 172.66.147.243 ve 104.20.23.154. Curl bu iki adresten 104.20.23.154'e bağlandı.

![DNS sorgu ve cevabı](/assets/img/http-yolculugu/1_dns.png)

## 2. TCP: üçlü el sıkışma
`curl`, sunucunun IP adresini öğrendikten sonra HTTP için 80, HTTPS için 443 numaralı porta bağlantı kurdu. HTTPS bağlantısını tek başına görmek için Wireshark'ta Conversation Filter kullandım (`tcp.stream eq 21`). Mac kendi tarafında rastgele bir port açtı (52983) ve sunucunun 443 portuna bağlandı:

- **1469 · SYN (Mac → Sunucu):** Mac bağlantıyı başlatır ve kendi başlangıç sıra numarasını gönderir (`Seq=0`).
- **1475 · SYN-ACK (Sunucu → Mac):** Sunucu Mac'in SYN paketini aldığını onaylar (`Ack=1`) ve kendi başlangıç sıra numarasını gönderir.
- **1476 · ACK (Mac → Sunucu):** Mac de sunucunun SYN paketini aldığını onaylar, böylece bağlantı kurulur.

Nmap ile yapılan SYN taramasında (`-sS`) açık porttan SYN-ACK gelince tarayan taraf son ACK'yı göndermez, bağlantı girişimine RST ile son verir.

![TCP el sıkışması ve TLS](/assets/img/http-yolculugu/2-3_tcp_tls.png)

## 3. TLS: şifreli tünel kuruluyor (sadece https)
Wireshark'ta `tls.handshake` filtresini uygulayınca TCP bağlantısından sonra Mac'imin gönderdiği Client Hello paketini gördüm (1477). Paketin ayrıntılarını açtığımda `server_name` alanında example.com yazıyordu; yukarıdaki görselde de Info sütununda `Client Hello (SNI=example.com)` olarak görünüyor. Burada dikkatimi çeken şey, HTTPS kullanmama rağmen site adını okuyabilmemdi. SNI denen bu alan, sunucuya hangi siteye bağlanmak istediğimi bildiriyordu.

Ardından sunucunun gönderdiği Server Hello paketini gördüm (1490). Aynı TCP akışındaki tüm paketleri gösterince devamında Application Data satırları çıktı (1492'den itibaren). TLS 1.3'te sunucunun sertifikası da şifreli gönderildiği için sertifikayı paketi açıp okuyamadım. İlk Application Data satırının da mutlaka sayfa içeriği anlamına gelmediğini öğrendim. TLS görüşmesinin son adımları da bu şekilde görünebiliyordu.

Dün Burp'ta Natas trafiğine bakarken CA sertifikasını tarayıcıya neden kurduğumu burada daha iyi anladım. Aynı siteyi Burp'un tarayıcısında açsaydım, Wireshark'ta şifreli gördüğüm HTTP isteğini Burp'ta düz okuyabilirdim. Çünkü tarayıcım Burp'un sunduğu sertifikaya güvenir ve Burp, example.com ile ayrı bir TLS bağlantısı kurar: tarayıcı ↔ Burp ve Burp ↔ example.com olmak üzere iki ayrı şifreli bağlantı olur, Burp ortada ikisini de açar.

## 4. HTTP: asıl istek
HTTP'de `http` filtresini açınca `GET /` isteğimi ve sunucudan gelen `200 OK` cevabını gördüm. Follow → HTTP Stream ile sunucunun gönderdiği HTML'yi de okuyabildim. Görselde kırmızı satırlar benim isteğim (`Host: example.com`, `User-Agent: curl/8.7.1`), mavi satırlar sunucunun cevabı (`Server: cloudflare` ve sayfanın HTML'i). Aynı ağı dinleyen biri de tam olarak bunu görür.

![http: istek ve cevap düz metin](/assets/img/http-yolculugu/4_http_duz.png)

Aynı isteği HTTPS ile yapınca Wireshark'ta sadece Application Data yazıyordu ve içeriği okuyamadım (TCP/TLS görselinde 1492'den sonraki satırlar). `GET /`, başlıklar ve HTML artık TLS tünelinin içinde.

## 🗡️ Saldırgan gözüyle
Http'de aynı ağı dinleyen biri her şeyi görür. Natas'ta Burp ile baktığım `Authorization: Basic …` satırı buna iyi bir örnek: şifre Base64 ile encode edilmiş, şifrelenmemiş. Encoding yapıldığını anladığı an bir saldırgan aynı çözüm yolu ile password'a ulaşabilir. Https'te şifre ve sayfa görünmez, ama site adı ve IP görünür: DNS sorguları (bu yakalamada apple, autodesk, deepl, icloud…) ve Client Hello'daki SNI, hangi sitelere girdiğimi sızdırır.

**ATT&CK:** [T1040 Network Sniffing](https://attack.mitre.org/techniques/T1040/) · Burp gibi araya girme: [T1557 Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/)

## 🛡️ Savunmacı gözüyle
Encryption ile şifre ve verileri gizlemek daha mantıklı: encoding bir güvenlik önlemi değil, sadece biçim değiştirme. Koruma HTTPS/TLS ile olur, anahtarsız geri açılamaz. Basic Auth gibi kimlik doğrulama (authentication) ancak HTTPS içinde gönderilirse güvenli olur; ikisi ayrı işler yapar, birlikte çalışır. Siteler her yerde HTTPS kullanmalı (HSTS ile tarayıcı http'ye hiç düşmez). Site adlarının DNS'ten sızmaması için DoH/DoT (şifreli DNS) kullanılabilir. Burp'ün sertifikası ise sadece test tarayıcısına kurulmalı; günlük kullanımda normal tarayıcı doğru seçim.

## Kısa özet (English)
When I typed `curl https://example.com`, my computer first asked DNS for the IP address of example.com. Then it connected to the server on port 443 and they did a TLS handshake. After that, everything was encrypted, so in Wireshark I could not read the page.

