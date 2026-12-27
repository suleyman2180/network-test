# network-test — Teknik devir ve iş planı

27 Aralık 2026 · İncelemeye hazır · [İncelenen main sürümü](https://github.com/suleyman2180/network-test/commit/30d2376688f83530132a1a6013bd46a3d0272e3e) · Çalışma dalı `handoff/repo-review-20261227-7750`

## Mevcut durum ve kanıtlar

`internet.desktop` Linux masaüstünden terminal açıyor. `Exec` satırında Bash ile `ping -c 5 8.8.8.8` çalıştırılıyor, ardından `read` ile Enter bekleniyor. Sabit IP denemesi DNS çözümlemesini ölçmüyor. Son komutun sonucu ping sonucunu örtebilir. README yalnızca başlık içeriyor.

## İlk adım

`desktop-file-validate internet.desktop` çalıştır. `Exec` satırını ve kullanılan terminali kaydet. `command -v bash` ve `command -v ping` ile kurulum gereksinimlerini denetle.

## Öncelikli işler ve kabul ölçütleri

- [ ] **P1 — Sonucu koru** Ping bitince dönüş kodunu al, bekleme sonrasında bu kodla çık. Yanıt alındı, yanıt alınamadı ve araç bulunamadı durumlarını ayrı göster. ICMP cevabı yokken genel internet kesintisi ilan etme.

- [ ] **P2 — Beklemeyi sınırla** Desteklenen ping uygulamasına göre toplam süre sınırı tanımla. Paket kaybında sonuç ekranı belirlenen sürede görünmeli. Kullanıcı Enter ile terminali kapatabilmeli.

- [ ] **P3 — Kurulumu belgele** README içine bağımlılıkları, kullanıcıya özel uygulama dizinini, kaldırmayı ve dış hedefi yaz. Hedefi değiştirmek isteyenler için tek ayar noktası göster. Masaüstü menüsünden normal kullanıcıyla başlatılabilmeli.

## Doğrulama ve teslim

Gerçek ağa ihtiyaç duymadan geçici PATH içinde 0, 1 ve 2 döndüren sahte ping ile sonuçları sınayabilirsin. Ayrı olarak seçilen masaüstünde simgeyi, Türkçe karakterleri ve terminalin kapanışını doğrula.

Bu devirde yalnızca belge değişti. Bulgular seçili dosyaların statik incelemesine dayanıyor. Çalışma zamanı testleri yapılmadı. İşleri kapatırken denenen sürümü, ortamı ve beklenen sonuçla gerçekleşen sonucu kaydet.
