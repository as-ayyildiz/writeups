# Burp Suite ile Uygulamalı Web Analizi: Intruder ve Repeater Modülleri

Bu yazıda, Burp Suite aracını kullanarak bir web uygulamasında temel analiz ve zafiyet tespiti adımlarını inceleyeceğiz. 

Uygulamamız iki temel aşamadan oluşuyor: İlk olarak Intruder modülü ile yetkili bir hesap için kaba kuvvet (brute-force) analizi gerçekleştirecek, ardından Repeater modülü ile HTTP metodlarını manipüle ederek sunucunun beklenmedik isteklere karşı davranışını test edeceğiz.

## 1. Intruder Modülü ile Brute-Force Simülasyonu

Hedefimiz, bir web uygulamasının giriş (login) sayfasında yönetici (admin) hesabı için parola tespiti yapmaktır.

Öncelikle Burp Suite’in **Proxy** sekmesinden **Open Browser** butonuna tıklayarak yerleşik tarayıcıyı açıyoruz. Hedef URL’ye gidip karşımıza çıkan giriş ekranında, kullanıcı adı ve parola olarak `admin`, `admin` denemesini yapıyoruz ve beklediğimiz gibi hatalı şifre uyarısı alıyoruz.

Daha sonra Burp Suite `Proxy > Intercept` sekmesi üzerinden **Intercept off** seçeneğini **Intercept on** haline getirip tekrar bir giriş denemesi yapıyoruz. İstek Burp Suite tarafından yakalandığında, istek üzerinde sağ tıklayıp **Send to Intruder** diyerek veriyi Intruder modülüne aktarıyoruz.

Intruder ekranında **Positions** sekmesine geçip, önce **Clear §** butonuyla otomatik işaretlenen tüm alanları temizliyoruz. Ardından sadece `password` parametresinin değerini seçip (denememizde kullandığımız "admin" kelimesini) **Add §** ile işaretliyoruz. Böylece kullanıcı adı `admin` olarak sabit kalırken, sadece parola alanı değişken (payload eklenebilir) hale geliyor. Tek bir parametreyi test ettiğimiz için Attack type olarak **Sniper** seçili kalıyor.

Sonrasında **Payloads** sekmesine geçip, payload type olarak **Simple list** seçiyoruz ve **Load** butonuyla test için kullanacağımız bir wordlist (kelime listesi) yüklüyoruz. Bu senaryoda SecLists içerisindeki en sık kullanılan parolaları barındıran listeyi tercih edebiliriz.

> **Not:** İlgili wordlist dosyası SecLists projesinin bir parçasıdır ve Kali Linux’ta genellikle önceden yüklü gelir. Sisteminizde yoksa aşağıdaki komutlarla edinebilirsiniz:

**Kali Linux’ta apt ile kurulum:**
```bash
sudo apt update
sudo apt install seclists
```

**Kurulum sonrası dosyalar genellikle şu dizinde bulunur:**
```bash
/usr/share/seclists/Passwords/
```

**Dosyanın tam konumunu bulmak için terminalde şu komutu da kullanabilirsiniz** *(Çalışmazsa önce `sudo updatedb` komutunu çalıştırmanız gerekebilir)*:
```bash
locate [aranacak_wordlist_adi]
```

Dosyayı bulduktan sonra Burp Suite Intruder’da **Payloads** sekmesindeki **Load…** butonuyla bu dosyayı seçip yüklüyoruz.

Tüm ayarları tamamladıktan sonra sağ üstteki **Start attack** butonuna tıklayarak saldırıyı başlatıyoruz. Açılan sonuç ekranında, wordlist’teki parolalar sırayla denenip her biri için sunucudan gelen cevap listeleniyor. Bu listede **Length** (Uzunluk) ve/veya **Status Code** (Durum Kodu) değerlerinin diğerlerinden farklı olduğu sonuç, başarılı giriş denemesini temsil etmektedir.

## 2. Repeater ile HTTP Metodu Manipülasyonu

Web analizlerinde sadece giriş noktalarını değil, sunucunun farklı isteklere verdiği tepkileri de ölçmek önemlidir. Bu adımda amacımız, hedef sunucudaki `/message.php` adresine normalde kullanılmayan bir HTTP metodu (PATCH) ile istek göndererek sunucunun davranışını gözlemlemek.

Öncelikle Burp Suite’in `Proxy > HTTP history` sekmesine geçip, tarayıcı üzerinden gezinirken oluşan trafiği inceliyoruz. Listede `/message.php` adresine GET metoduyla gönderilmiş bir istek olduğunu tespit ediyoruz. Bu isteğin Response (Cevap) kısmına baktığımızda `Content-Length: 0` olduğunu, yani sunucunun GET isteğine boş bir cevap döndürdüğünü görüyoruz.

<img width="1115" height="742" alt="Ekran görüntüsü 2026-08-07 151515" src="https://github.com/user-attachments/assets/c3cf15d4-14c0-4c4a-8b9c-cffc02cf0796" />

Bu davranışın farklı bir metodla değişip değişmeyeceğini test etmek için ilgili satıra sağ tıklayıp **Send to Repeater** seçeneğiyle isteği Repeater modülüne gönderiyoruz.

Repeater ekranında, isteğin ilk satırındaki `GET` ifadesini `PATCH` olarak değiştiriyoruz:

```http
PATCH /message.php HTTP/1.1
```

Yetkilendirme oturumunun geçerliliğini korumak için diğer tüm header değerlerini olduğu gibi bırakıyoruz.

**Send** butonuna basarak manipüle edilmiş isteği gönderdiğimizde, sunucudan gelen cevabın bu kez boş dönmediğini gözlemliyoruz. Sunucu, PATCH metodunu kabul ederek Response kısmında bize gizlenmiş veriyi / mesajı döndürüyor.
