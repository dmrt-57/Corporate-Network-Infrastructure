Corporate Network Infrastructure

Cisco Packet Tracer kullanılarak tasarlanan kurumsal ağ altyapısı projesi.

Proje Hakkında

Bu projede, farklı departmanlara ayrılmış bir şirket ağı tasarlanmış ve yapılandırılmıştır. Amaç; departmanlar arasında VLAN kullanarak ağ segmentasyonu sağlamak, farklı ağlar arasında iletişim kurmak ve merkezi sunucu üzerinden DHCP ve DNS hizmetlerini çalıştırmaktır.

Ağ Topolojisi

* 1 Router
* 1 Cisco 2960 Switch
* 6 istemci bilgisayar
* 1 Sunucu

VLAN Yapılandırması

VLAN	Departman	IP Ağı
10	Yönetim	192.168.10.0/24
20	Muhasebe	192.168.20.0/24
30	IT	192.168.30.0/24

Kullanılan Teknolojiler

* Cisco Packet Tracer
* VLAN
* Inter-VLAN Routing
* Router-on-a-Stick
* DHCP
* DHCP Relay (IP Helper)
* DNS
* HTTP Server
* Trunk bağlantısı
* IPv4 adresleme

IP Yapılandırması

Cihaz / Arayüz	IP Adresi
Router VLAN 10	192.168.10.1
Router VLAN 20	192.168.20.1
Router VLAN 30	192.168.30.1
Server	192.168.30.10

Uygulanan Yapılandırmalar

* Departmanlar için ayrı VLAN’lar oluşturuldu.
* Switch portları ilgili VLAN’lara atandı.
* Router üzerinde alt arayüzler oluşturularak VLAN’lar arası yönlendirme yapılandırıldı.
* Router ile switch arasında trunk bağlantısı kuruldu.
* DHCP sunucusu üzerinden istemcilere otomatik IP dağıtımı yapılandırıldı.
* DHCP Relay ile farklı VLAN’lardaki istemcilerin merkezi DHCP sunucusuna ulaşması sağlandı.
* DNS üzerinde server.kurumsal.local kaydı oluşturuldu.
* HTTP hizmeti etkinleştirildi.

Test ve Doğrulama

* Farklı VLAN’lardaki bilgisayarlar arasında ping testleri yapıldı.
* İstemcilerin DHCP üzerinden IP adresi aldığı doğrulandı.
* DNS isim çözümlemesi test edildi.
* Sunucuya IP adresi üzerinden erişim sağlandı.
* HTTP hizmetine istemci bilgisayarlardan erişim test edildi.

Proje Dosyası

Kurumsal_Network_Altyapisi.pkt

Geliştirme Ortamı

Cisco Packet Tracer

⸻

Bu proje, ağ teknolojileri ve kurumsal ağ yönetimi konularındaki uygulamalı çalışmalarım kapsamında hazırlanmıştır.