# BSAT Kulüp Sunucusu

Ad Soyad: irem çağla gümüşsoy
Port: 8370

Bu depo, Bilişim Sistemleri Altyapı ve Teknolojileri dersi dönem ödevi için kurduğum kulüp duyuru sunucusunun kanıtlarını ve betiğini içerir.

## Adımlar

- **Adım 0:** GitHub'da `bsat-kulup-sunucu` adında herkese açık bir depo açtım. WSL üzerine Ubuntu kurdum, SSH anahtarı üretip GitHub hesabıma ekledim ve depoyu `git clone` ile `~/kulup-sunucu` klasörüne indirdim. Git'e adımı ve e-postamı tanıttım.
- **Adım 1:** `free -h`, `df -h /`, `nproc` ve `ip -br a` komutlarıyla belleği, kök dizinin diskini, çekirdek sayısını (8) ve IP adresini (eth0 üzerinde 172.24.49.109) öğrendim. Çıktıları `kanitlar/1-makine.txt` dosyasına yazdım.
- **Adım 2:** `kulup` grubunu oluşturup kendimi gruba ekledim. `/srv/kulup` klasörünü açıp sahibini ben, grubunu `kulup` yaptım. `chmod 775` ile sahibe ve gruba okuma, yazma, girme; diğerlerine yalnızca okuma ve girme izni verdim (`drwxrwxr-x`).
- **Adım 3:** `apt` ile Nginx'i kurdum. Ayar dosyasında portu 8370 yaptım ve `root` satırını `/srv/kulup` olarak değiştirdim. `nginx -t` ile ayarı denetledim, servisi yeniden başlattım ve açılışta otomatik başlaması için etkinleştirdim (`systemctl enable`).
- **Adım 4:** `duyurular.txt` dosyasına duyurularımı yazdım. `duyuru.sh` betiği bu dosyadaki satırları sayıp (`cat` ve `wc -l`), o anki tarihi alıp (`date`) `/srv/kulup/index.html` sayfasını üretiyor. Betiğe `chmod +x` ile çalıştırma izni verdim ve cron'a tam yoluyla, her 5 dakikada bir çalışacak şekilde ekledim.
- **Adım 5:** `ss -tln` ve `grep` ile 8370 portunun dinlendiğini gördüm. `curl -I` ile sunucudan `200 OK` yanıtı aldım. Tarayıcıdan `localhost:8370` adresini açıp sayfayı gördüm.
- **Adım 6:** `journalctl` ile nginx servisinin günlüğünün son 5 satırını, `tail` ile erişim günlüğünün (`access.log`) son 5 satırını aldım. Erişim günlüğünde isteği yapan IP'yi, zamanı, istenen sayfayı ve yanıt kodunu okudum.
- **Adım 7:** Ev dizinimde `yedek` klasörü açtım. `tar -czf` ile `/srv/kulup` klasörünü bugünün tarihini taşıyan (`kulup-YYYY-AA-GG.tar.gz`) bir arşive yedekledim ve `tar -tzf` ile arşivin içini açmadan listeledim.

## Yapay zekâ kullanımı

Bu ödevde Claude (Anthropic) kullandım. Yardım aldığım yerler: WSL, SSH anahtarı ve GitHub kurulumunda takıldığım noktalar, komutların ne yaptığını öğrenmek, terminal çıktılarını ve hata mesajlarını yorumlamak, ödevin adımlarını anlamak. Komutları kendi terminalimde kendim çalıştırdım ve çıktıları okudum.
