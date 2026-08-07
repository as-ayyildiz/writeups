# Burp Suite ile Uygulamalı Web Analizi: Intruder ve Repeater Modülleri

Bu yazıda, Burp Suite aracını kullanarak bir web uygulamasında temel analiz ve zafiyet tespiti adımlarını inceleyeceğiz. Uygulamamız iki temel aşamadan oluşuyor: İlk olarak Intruder modülü ile yetkili bir hesap için kaba kuvvet (brute-force) analizi gerçekleştirecek, ardından Repeater modülü ile HTTP metodlarını manipüle ederek sunucunun beklenmedik isteklere karşı davranışını test edeceğiz.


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
