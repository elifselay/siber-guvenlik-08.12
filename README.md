# Siber Güvenlik — 08.12 Mini SIEM Lab

**Öğrenci:** Elif Selay Yener — 2322120080

Derste okul laboratuvarında `mini_siem.py` ile ağ trafiği izlendi. Kurallara ve eşik değerlerine göre alarm üretildi, alarmlar `siem_alerts.log` dosyasına yazıldı.

**Ortam:** Windows 11 · Python 3.12 · TShark 4.6.9 · Npcap 1.89 · PyCharm

| Fotoğraf | Deney | Ne görülüyor? |
|---|---|---|
| `1_pcap_analizi_baslangic.jpg` | Deney 2 – PCAP analizi | `python mini_siem.py --pcap trafik.pcapng` komutuyla kayıtlı trafiğin analizi başlıyor |
| `2_canli_yakalama_ilk_deneme.jpg` | Deney 3 – Canlı yakalama | `--interface 5` ile canlı izleme: 116 paket, 0 alarm, 3 ARP IP |
| `3_wireshark_dns_filtresi.jpg` | Deney 4 – Wireshark | `trafik.pcapng` dosyasında `dns.flags.response == 0` filtresiyle DNS sorguları |
| `4_siem_raporu_ve_alarm_logu.jpg` | Deney 2 | SIEM raporu: 813 paket, 3 alarm, 13 ARP IP · `siem_alerts.log` içindeki 3 adet `[LOW] PLAINTEXT_HTTP` alarmı |
| `5_esik_degerleri_ve_canli_izleme.jpg` | Deney 5 – Eşik değerleri | Koddaki `WINDOW` ve `THRESHOLDS` ayarları · canlı izlemede üretilen alarmlar |
| `6_siem_alerts_log_incelemesi.jpg` | Deney 6 – Alarm logu incelemesi | Rapor: 964 paket, 5 alarm, 7 ARP IP · `Get-Content siem_alerts.log` ile alarm kayıtları: `[LOW] PLAINTEXT_HTTP`, `[MEDIUM] BROADCAST_ACTIVITY`, `[HIGH] HTTP_FLOOD_SUSPECT`; kişisel/hassas veri içermediği kontrol edildi |
| `7_lab_notlari.jpg` | Notlar | Deney özetleri ve 10 değerlendirme sorusunun cevapları |

Ham `trafik.pcapng` dosyası, okul ağına ait trafik içerdiği için yüklenmedi.
