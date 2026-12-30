# Caspian Bank — DHCP/DNS proje doğrulama raporu

**Tarih:** 28 Aralık 2026  
**Ortam:** Cisco Packet Tracer 9.0, tamamen kurgusal laboratuvar  
**Ana proje:** Caspian-DHCP-DNS-15-Branch.pkt  
**RC3 SHA-256:** 3D35E7CE5B6E60408535297F06F352379B75293C6DFF2A3723887F50DD392DF0

## RC3 etiket ve içerik düzeltmesi — 29 Aralık 2026

Packet Tracer içinde 15 şube yönlendiricisi, 120 simülasyon nesnesi ve 147 fiziksel bağlantı yeniden sayıldı. Ana başlık, BR1–BR15 site aralığı (11–25), WAN port listesi ve BR9–BR15 OSPF/alt ağ açıklamaları güncellendi. DC-APP ve DR-APP index sayfalarında 15 şube metni API üzerinden okundu ve doğrulandı. IP adresleri ve yönlendirme yapılandırması değiştirilmedi. Topology.png doğrudan Packet Tracer'dan yeniden dışa aktarıldı. HQ statik yönetim adresi adres planında 10.1.99.22/24, gateway 10.1.99.1, VLAN 99.

Aşağıdaki test sonuçları belirtilen RC1/RC2 ve önceki sürümlere aittir; RC3 kapsamında tüm fonksiyonel testler henüz yeniden çalıştırılmadı. DAI negatif testi sınırlaması geçerlidir.
## Sonuç (RC2)

RC2 ana dosyası, doğrulanmış adayın birebir kopyasıdır. Genel ağ işlevleri ve DHCP snooping testleri başarılıdır. DAI negatif testi başarısız olduğundan tam güvenlik sertifikasyonu veya sıfır güvenlik açığı iddiası yapılmaz.

### Topoloji

- 15 şube, Bakü merkez, birincil veri merkezi, felaket kurtarma merkezi.
- 120 simülasyon nesnesi (116 ağ cihazı, 4 yardımcı nesne); 147 fiziksel bağlantı, yerel ağ envanterinden doğrulandı.
- 32 DHCP ağı, 33 DHCP istemcisi; çift IOS DHCP sunucusu ve ayrı DNS çözümleyicileri.
- Multi-area OSPFv2, 5 HSRP grubu, VLAN, erişim listeleri, SSHv2, DHCP snooping, DAI yapılandırması, port security, NTP, Syslog.

## Doğrulanan testler

| Test | Sonuç | Not |
|---|---|---|
| RC2 soğuk açılış | 33/33 | İlk otomatik geçiş: 33 eksik; 2: 33; 3: 26; 4: 18; 5: 12; 6: 0 eksik. Manuel renew yapılmadı. |
| RC2 soğuk DHCP seçenekleri | 33/33 | IP alt ağı, /24 maske, doğru gateway ve kabul edilen DNS adresi. |
| DC-only DHCP (RC2 oluşturulmadan hemen önce) | 33/33 | DR hizmeti geçici kapalı; 33 istemci primary .100-.169 aralığı ve 10.60.60.10 DNS aldı. |
| DNS A kayıtları (routed candidate) | 66/66 | 33 istemci app ve recovery kayıtlarını doğru çözdü; bazı ilk sorgular tekrarlandı. |
| 30 eşzamanlı şube ping akışı (routed candidate) | 30/30 | Sıcak tekrar: 15/15 izinli 4/4 yanıt, 15/15 engelli 0/4. İlk turda B7 3/4 idi. |
| HSRP (routed candidate, yeniden açılış sonrası) | 5/5 | D1 Active, D2 Standby. |
| HQ ACL kalıcılığı | Başarılı | Fiziksel Fa0/8-11 üzerindeki ACL110/120/130/140. Yeniden açılışta yeniden uygulama betiği kullanılmadı. |
| NTP (RC1) | 42/42 | Tek ölçümde senkronize. |
| Rogue DHCP (RC2 ayrı test kopyası) | Başarılı | Untrusted portta DHCP başarısız; aynı test portu geçici Trusted yapıldığında test havuzundan adres alındı. |
| DR-only DHCP (önceki sürüm) | 33/33 | RC2 üzerinde yeniden tam test edilmedi. |
| WAN failover (önceki sürüm) | 15/15 | Yedek ağ yolları yakınsama sonrası çalıştı. |
| SSH (önceki sürüm) | 15/15 izinli, 15/15 engelli | Yetkili IT yönetimi ve misafir izolasyonu. |
| Syslog (önceki sürüm) | 42/42 | İki collector üzerinde cihazlar gözlendi. |
| DAI anti-spoof | BAŞARISIZ / simülatör sınırlaması şüphesi | Yapılandırma aktif fakat sahte statik kaynak paketleri engellenmedi. |

## Rogue DHCP bağımsız kanıtı

RC2'nin ayrı disposable kopyasında BR1-Ganja-SW Fa0/6'ya Server0 bağlandı. VLAN10 test havuzu 10.11.10.240-244, test gateway ve DNS 10.11.10.250. BR1'in normal relay'leri sadece test süresince kaldırıldı. Snooping VLAN10/40 etkin, Fa0/6 untrusted, Fa0/5 trusted olarak doğrulandı. B1-STAFF adresi 0.0.0.0'a bırakıldı.

- Negatif: Fa0/6 untrusted, DHCP request failed, istemci 0.0.0.0.
- Pozitif kontrol: sadece ayrı test dosyasında Fa0/6 geçici trusted; istemci 10.11.10.243/24, gateway ve DNS 10.11.10.250 aldı.
- Geçici güven kaldırıldı, test portu kapatıldı ve normal relay'ler geri yüklendi. Bu test ayarlarının hiçbiri ana proje dosyasına aktarılmadı.

## DAI incelemesi ve onarım sınırı

- BR1-Ganja-SW VLAN 10/40 DAI configuration Enabled, operation Active.
- Fa0/1 ve test Fa0/6 Untrusted; router trunk Fa0/5 Trusted.
- DHCP snooping binding tablosunda meşru B1 staff/guest kayıtları var, statik test sunucusu 10.11.10.250 yok.
- Statik test sunucusundan gateway'e 4/4 ping yanıtı alındı. ARP temizlendi ve ek source MAC, destination MAC ve IP validation etkinleştirildi; üçü Enabled gösterildi. Tekrar 4/4 ping, DAI düşürme sayaçları sıfır.
- ARP access-list komutu ve IP Source Guard (ip verify source) seçili simulated 2960 tarafından reddedildi.
- Cisco gerçek Catalyst IOS belgelerine göre untrusted ARP paketleri geçerli IP/MAC binding'e göre doğrulanmalı ve geçersiz olanlar düşürülmelidir. Bu laboratuvarda gözlenen sonuç buna uymuyor. Cisco Community'de benzer Packet Tracer DAI davranışı rapor edilmiştir. Bu eski kullanıcı raporu tek başına 9.0 için resmi hata kaydı değildir; mevcut negatif testler bu lab'daki sınırlamayı gösterir.
- Sonuç: DAI yapılandırması korunur, ancak başarılı veri düzlemi koruması iddia edilmez. Ek doğrulama başarısız olduğu için ana dosyaya aktarılmadı. Gerçek IOS/CML üzerinde doğrulama gerekir.

## Kullanım ve sınırlar

1. Ana .pkt dosyasını Packet Tracer 9.0'da açın.
2. Yerel lab script izni kabul edilirse AutoLease yalnız DHCP istemcilerini yeniler; ACL/router/switch ayarlarını değiştirmez.
3. Büyük topolojide OSPF ve STP yakınsaması için birkaç dakika bekleyin. Soğuk açılış testinde 33/33 otomatik adres alındı.
4. İlk ARP ve DNS istekleri bazen zaman aşımına uğrar; sıcak tekrarlar ayrı raporlanmıştır.
5. Bu dosya bir eğitim simülasyonudur; gerçek ağ güvenlik denetimi değildir. GitHub/LinkedIn yayımlaması öncesinde kaynak/kurulum betikleri ve raporun uygunluğu ayrıca incelenmelidir.

## Kaynaklar

- Cisco Catalyst 2960 DAI configuration guide: https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_3_e/consolidated_guide/b_1523e_2960p_2960c_cg/b_1522e_2960_2960c_2960s_2960sf_2960p_cg_chapter_010110.html
- Cisco Community — similar Packet Tracer DAI behavior reported by users: https://community.cisco.com/t5/switching/home-lab-dynamic-arp-inspection-dai/m-p/4518508
- Cisco Networking Academy, Packet Tracer Switch Security Configuration: https://contenthub.netacad.com/courses/srwe-bridge/_common/11.6.1-packet-tracer---switch-security-configuration.pdf
