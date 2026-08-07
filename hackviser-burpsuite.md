## İlk Burp Suite Uygulamam (Hackviser Ortamı)

Öncelikle Hackviser platformunun “Burp Suite Kullanımı” eğitiminin son sınav sorularından olan ve verilen URL’nin admin kullanıcısı için parolasının bulunmasını isteyen 11. sorunun çözümünü, ardından da yine URL üzerindeki /message.php adresine PATCH ile istek yaparak gizli mesajı bulmamızı isteyen 12. soruyu inceleyeceğiz.

<img width="1036" height="561" alt="Ekran görüntüsü 2026-08-07 111333" src="https://github.com/user-attachments/assets/5bd760af-fa64-4dd4-99b5-7f7ce6238ff7" />


### 11.SORU

Öncelikle Burp Suite’in “Proxy” sekmesinden “Open Browser” butonuna tıklayarak yeni bir sekme açıyoruz. Açılan sayfada arama çubuğuna Hackviser üzerinden aldığımız hedef URL’yi girip arattığımızda karşımıza bir login page çıkıyor. Kullanıcı adı ve parola için “admin”, ”admin” denemesini yaptığımızda hatalı şifre uyarısı alıyoruz.

Daha sonra Burp Suite Proxy>Intercept sekmesi üzerinden “Intercept off” seçeneğini “Intercept on” haline getirip tekrar kullanıcı adı ve parola denemesi yaptığımızda, giriş isteği Burp Suite tarafından yakalanıyor. Bu istek üzerinde sağ tıklayıp “Send to Intruder” seçeneğini seçerek isteği Intruder modülüne gönderiyoruz.

Intruder ekranında “Positions” sekmesine geçip, önce “Clear §” butonuyla otomatik işaretlenen tüm alanları temizliyoruz. Ardından sadece “password” parametresinin değerini seçip (bizim denememizde parola olan admin kelimesini) “Add §” ile işaretliyoruz, böylece sadece parola alanı değişkenli hale geliyor ve kullanıcı adı “admin” olarak sabit kalıyor. Attack type olarak “Sniper” seçili kalıyor, çünkü tek bir parametreyi test ediyoruz.

Sonrasında “Payloads” sekmesine geçip, payload type olarak “Simple list” seçiyoruz ve “Load” butonuyla SecLists içerisindeki wordlist dosyasını yüklüyoruz. Bu dosya, sızdırılmış gerçek verilerden derlenmiş en sık kullanılan 100 parolayı içeriyor.

İlgili wordlist dosyası SecLists projesinin bir parçasıdır ve Kali Linux’ta genellikle önceden yüklü gelir. Sisteminizde yoksa aşağıdaki yollardan biriyle edinebilirsiniz:

Kali Linux’ta apt ile kurulum:

**sudo apt update**
**sudo apt install seclists**


Kurulum sonrası dosya genellikle şu dizinde bulunur:


**/usr/share/seclists/Passwords/[ilgili_wordlist_dosya_adi]**


Dosyanın tam konumunu bulmak için terminalde şu komutu da kullanabilirsiniz:

**locate [wordlist dosyası]**

(Eğer locate komutu çalışmazsa önce sudo updatedb komutunu çalıştırmanız gerekebilir.)

Dosyayı bulduktan sonra Burp Suite Intruder’da “Payloads” sekmesindeki “Load…” butonuyla bu dosyayı seçip yükleyebilirsiniz.

Tüm ayarları tamamladıktan sonra sağ üstteki “Start attack” butonuna tıklayarak saldırıyı başlatıyoruz. Açılan sonuç ekranında, wordlist’teki 99 parola sırayla denenip her biri için sunucudan gelen cevap listeleniyor.

Listelenen parolalardan “Length” ve/veya “Status Code” değerlerinin değiştiği parola “admin” kullanıcısı için doğru parola yani cevabımız oluyor.



### 12.SORU

Bu soruda amacımız, /message.php adresine normalde kullanılmayan PATCH HTTP metodunu kullanarak istek göndermek ve sunucunun bu isteğe nasıl bir cevap verdiğini gözlemlemek.

Öncelikle Burp Suite’in “Proxy > HTTP history” sekmesine geçip, daha önce tarayıcı üzerinden gezinirken oluşan trafiği inceliyoruz. Listede /message.php adresine GET metoduyla gönderilmiş bir istek olduğunu tespit ediyoruz. Bu isteğin Response kısmına baktığımızda ise “Content-Length: 0” olduğunu, yani sunucunun GET isteğine boş bir cevap döndürdüğünü görüyoruz.

<img width="1115" height="742" alt="Ekran görüntüsü 2026-08-07 151515" src="https://github.com/user-attachments/assets/c3cf15d4-14c0-4c4a-8b9c-cffc02cf0796" />


Bunun üzerine, bu isteğin farklı bir HTTP metoduyla ne tür bir davranış sergileyeceğini test etmek istiyoruz. İlgili satıra sağ tıklayıp “Send to Repeater” seçeneğiyle isteği Repeater modülüne gönderiyoruz.

Repeater ekranında, isteğin ilk satırındaki GET ifadesini PATCH olarak değiştiriyoruz:

**PATCH /message.php HTTP/1.1**

Diğer tüm header’ları olduğu gibi bırakıyoruz, çünkü oturumun geçerliliğini korumamız gerekiyor.

“Send” butonuna basarak isteği gönderdiğimizde, sunucudan gelen cevabın bu kez boş dönmediğini, aksine gizli bir mesaj içerdiğini görüyoruz. Response kısmında en alt satırda bulduğumuz şifreli kelime sorunun cevabı oluyor.
