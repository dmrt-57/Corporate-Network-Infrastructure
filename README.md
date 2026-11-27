# Corporate Network Infrastructure

Cisco Packet Tracer kullanılarak tasarlanmış kurumsal ağ altyapısı projesi.

## Proje Hakkında

Bu projede, farklı departmanlara ayrılmış bir kurumsal ağ altyapısı oluşturulmuştur. VLAN yapılandırması, departmanlar arası iletişim, DHCP, DNS ve HTTP servisleri uygulanarak test edilmiştir.

## Ağ Topolojisi

![Network Topology](screenshots/01-network-topology.png)

## Kullanılan Teknolojiler

- Cisco Packet Tracer
- VLAN (Virtual LAN)
- Inter-VLAN Routing
- Router-on-a-Stick
- DHCP ve DHCP Relay
- DNS
- HTTP Server
- Cisco Router ve Catalyst 2960 Switch

## Ağ Yapılandırması

| Departman | VLAN | Ağ Adresi | Varsayılan Ağ Geçidi |
|---|---:|---|---|
| Yönetim | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Muhasebe | 20 | 192.168.20.0/24 | 192.168.20.1 |
| IT | 30 | 192.168.30.0/24 | 192.168.30.1 |

### Sunucu Bilgileri

- IP Adresi: 192.168.30.10
- Subnet Mask: 255.255.255.0
- Gateway: 192.168.30.1
- DNS: 192.168.30.10

## Gerçekleştirilen İşlemler

1. Kurumsal ağ topolojisinin oluşturulması
2. Yönetim, Muhasebe ve IT departmanları için VLAN yapılandırması
3. Switch portlarının VLAN'lara atanması
4. Router üzerinde Router-on-a-Stick yapılandırması
5. Switch ve router arasında trunk bağlantısının kurulması
6. DHCP havuzlarının oluşturulması
7. DHCP Relay yapılandırması
8. DNS servisinin yapılandırılması
9. HTTP servisinin etkinleştirilmesi
10. Farklı VLAN'lar arasında bağlantı testlerinin yapılması

## Test ve Doğrulama

- Farklı VLAN'lardaki bilgisayarlar arasında ping testleri gerçekleştirildi.
- DHCP üzerinden otomatik IP dağıtımı doğrulandı.
- DNS üzerinden `server.kurumsal.local` alan adı çözümlendi.
- HTTP sunucusuna farklı departmanlardan erişim sağlandı.
- Ağ geçitleri ve sunucu bağlantıları test edildi.

## Proje Görselleri

### VLAN Yapılandırması
![VLAN Configuration](screenshots/02-vlan-configuration.png)

### Router Arayüzleri
![Router Interfaces](screenshots/03-router-interface-status.png)

### Trunk Yapılandırması
![Trunk Configuration](screenshots/04-trunk-configuration.png)

### DHCP Yapılandırması
![DHCP Configuration](screenshots/05-dhcp-configuration.png)

### DNS Yapılandırması
![DNS Configuration](screenshots/06-dns-configuration.png)

### Bağlantı Testleri
![Ping Tests](screenshots/07-ping-connectivity-tests.png)

### HTTP Sunucu Testi
![HTTP Server Test](screenshots/08-http-server-test.png)

## Proje Dosyası

`Kurumsal_Network_Altyapisi.pkt` dosyası Cisco Packet Tracer ile açılabilir.

---

Bu proje, kurumsal ağ teknolojileri ve ağ yönetimi konularındaki uygulamalı çalışmalarım kapsamında hazırlanmıştır.
