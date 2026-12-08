# Siber Güvenlik — 08.12 Mini SIEM Lab

**Öğrenci:** Elif Selay Yener — 2322120080

Derste okul laboratuvarında `mini_siem.py` ile ağ trafiği izlendi. Kurallara ve eşik değerlerine göre alarm üretildi, alarmlar `siem_alerts.log` dosyasına yazıldı.

**Ortam:** Windows 11 · Python 3.12.10 · TShark 4.6.9 · Npcap 1.89 · PyCharm (.venv)

## Deneylerde ne yaptım?

| Deney | Ne yaptım? | Sonuç |
|---|---|---|
| Deney 2 – PCAP analizi | `python mini_siem.py --pcap trafik.pcapng` ile kayıtlı trafiği analiz ettim | 813 paket, 13 ARP IP, 3 adet `[LOW] PLAINTEXT_HTTP` (M-SEARCH) alarmı (172.16.107.20, 172.16.107.44, 172.16.107.14) |
| Deney 3 – Canlı yakalama | `python mini_siem.py --interface 5` ile ağ kartından canlı trafik izledim | 4.699 paket, 13 ARP IP, 0 alarm |
| Deney 4 – Wireshark | `trafik.pcapng` dosyasını Wireshark'ta açtım, filtreler uyguladım (ör. `dns.flags.response == 0`) | Paketlerin No., Time, Source, Destination alanlarını inceledim |
| Deney 5 – Eşik değerleri | Koddaki `THRESHOLDS` değerlerini 3 ve 100 yapıp test ettim, sonra varsayılana geri aldım | Varsayılan ayarla: 813 paket, 3 alarm |
| Deney 6 – Alarm logu | `Get-Content siem_alerts.log` ile alarm kayıtlarını inceledim | LOW, MEDIUM ve HIGH seviyeli alarmlar; kişisel/hassas veri içermediğini kontrol ettim |

Ham `trafik.pcapng` dosyası okul ağına ait trafik içerdiği için yüklenmedi.

## Ekran görüntüleri

| Fotoğraf | Deney | Ne görülüyor? |
|---|---|---|
| `1_pcap_analizi_baslangic.jpg` | Deney 2 | `--pcap trafik.pcapng` komutuyla analizin başlaması |
| `2_canli_yakalama_ilk_deneme.jpg` | Deney 3 | `--interface 5` ile ilk canlı izleme denemesi (116 paket, 0 alarm) |
| `3_wireshark_dns_filtresi.jpg` | Deney 4 | `dns.flags.response == 0` filtresiyle DNS sorguları |
| `4_siem_raporu_ve_alarm_logu.jpg` | Deney 2 | SIEM raporu: 813 paket, 3 alarm, 13 ARP IP + `siem_alerts.log` |
| `5_esik_degerleri_ve_canli_izleme.jpg` | Deney 5 | Koddaki `WINDOW` ve `THRESHOLDS` ayarları ve canlı izlemede üretilen alarmlar |
| `6_siem_alerts_log_incelemesi.jpg` | Deney 6 | 964 paket, 5 alarm, 7 ARP IP · logdaki PLAINTEXT_HTTP, BROADCAST_ACTIVITY ve HTTP_FLOOD_SUSPECT alarmları |

## Değerlendirme soruları ve cevapları

**1) Wireshark ile Mini SIEM arasındaki fark nedir?**
Wireshark ağ paketlerini detaylı inceleyen bir paket analiz aracıdır. Mini SIEM ise gelen paketleri kurallara ve eşiklere göre değerlendirip alarm ve log üreten basit bir izleme/tespit mantığıdır.

**2) TShark ne işe yarar?**
Wireshark'ın komut satırı sürümüdür. Arayüz olmadan pcap/pcapng dosyalarını veya canlı trafiği okur, filtreler ve paket verilerini betiklerin işleyebileceği biçimde çıkarır.

**3) Sliding Time Window neden kullanılır?**
Belirli bir kayan zaman penceresindeki olayları sayarak, zamana yayılmış normal trafik ile kısa sürede yoğunlaşan tarama/taşma aktivitelerini ayırmak için kullanılır.

**4) SYN ve ACK bayraklarının anlamı nedir?**
SYN (Synchronize), TCP bağlantısı başlatma isteği bayrağıdır. ACK (Acknowledgment) ise gelen veri veya isteğin alındığını onaylayan bayraktır.

**5) ARP eşleşme değişimi kesin saldırı kanıtı mıdır?**
Hayır. ARP spoofing/poisoning işareti olabilir ama DHCP yenilemesi, ağ kartı değişimi veya cihazın yeniden bağlanması gibi normal ağ olaylarından da kaynaklanabilir.

**6) HTTP 401 yanıtı neden tek başına saldırı göstergesi değildir?**
401 Unauthorized, kimlik doğrulama gerektiğini veya başarısız olduğunu gösterir. Yanlış şifre veya süresi dolmuş oturum gibi zararsız durumlarda da görülür.

**7) HTTPS içindeki HTTP istekleri neden normal yakalamada okunamaz?**
TLS/SSL ile şifrelendiği için standart ağ yakalamasında içerik şifreli görünür; anahtar/çözme olmadan düz metin okunamaz.

**8) Eşik değerinin düşürülmesi hangi riski artırır?**
Normal trafiğin de sınırı aşmasını kolaylaştırarak yanlış pozitif (false positive) alarmları ve alarm yorgunluğunu artırır; bu da gerçek alarmların kaçırılma riskini yükseltir.

**9) SIEM, IDS ve SOC arasındaki fark nedir?**
IDS şüpheli aktiviteleri tespit eder. SIEM log ve alarmları toplar, saklar ve ilişkilendirir. SOC ise alarmları inceleyip müdahale eden güvenlik ekibi/merkezidir.

**10) Bir alarmı doğrulamak için hangi ek deliller gerekir?**
Kaynak/hedef IP ve MAC adresleri, zaman damgaları, ilgili paket kayıtları (pcap/Wireshark), firewall/DHCP/DNS/auth logları ve etkilenen cihazdaki bağlantı/süreç kayıtları birlikte incelenmelidir.
