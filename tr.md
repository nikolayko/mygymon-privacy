---
layout: default
title: MyGymOn Gizlilik Politikası
permalink: /tr/
---

# MyGymOn Gizlilik Politikası

[Українська]({{ '/' | relative_url }}) · [English]({{ '/en/' | relative_url }}) · [Polski]({{ '/pl/' | relative_url }}) · [Deutsch]({{ '/de/' | relative_url }}) · [Español]({{ '/es/' | relative_url }}) · [Français]({{ '/fr/' | relative_url }}) · [Português (Brasil)]({{ '/pt-br/' | relative_url }}) · **Türkçe** · [Hesap silme]({{ '/delete-account/' | relative_url }})

**Son güncelleme:** 18 Aralık 2026  
**Geliştirici:** {{ site.developer }}  
**Veri soruları için iletişim:** [{{ site.contact_email }}](mailto:{{ site.contact_email }})

Bu politika, MyGymOn Android uygulamasının (paket `com.mygymon.app`) hangi verileri işlediğini ve bu verilerle neler yapabileceğinizi açıklar.

## 1. Özet

- Antrenmanlarınız, programlarınız, kilonuz ve profiliniz **yalnızca telefonunuzda saklanır**.
- Google ile giriş **yalnızca arkadaş özellikleri için** gereklidir (sıralama, istekler, tezahüratlar). Uygulama bunsuz da tam çalışır.
- Ücretsiz sürüm **Google AdMob reklamları** gösterir (antrenman sırasında asla). **MyGymOn Pro** aboneliği (aylık veya yıllık) bunları kaldırır. Yasanın gerektirdiği yerlerde onayınızı isteriz. Bkz. bölüm 5.
- Verilerinizi satmayız.

## 2. Cihazınızda kalan veriler

Antrenmanlar, egzersizler, özel programlar, profil (ad, yaş, cinsiyet, boy, kilo, hedef), ayarlar, hatırlatıcılar ve kendi oluşturduğunuz yedek dosyaları. Bu veriler bize veya üçüncü taraflara gönderilmez. Uygulamayı kaldırdığınızda veya verilerini temizlediğinizde silinir. Uygulamadaki Koç cihazınızda çalışır, sorularınız hiçbir yere gönderilmez.

## 3. Arkadaş verileri (yalnızca Google ile giriş sonrası)

Google ile giriş yaparsanız uygulama **Firebase Authentication** ve **Cloud Firestore** (Google hizmetleri) kullanır. Şunlar işlenir:

- Google hesap kimliğiniz, e-posta adresiniz ve adınız (Firebase Authentication tarafından tutulur) ve varsa profil fotoğrafınızın bağlantısı;
- benzersiz kullanıcı adınız (`@handle`) ve görünen adınız;
- sıralama istatistikleri: seviye, XP, antrenman serisi, en uzun seri, toplam antrenman, başarı sayısı, haftalık XP ve antrenman sayısı, son antrenman tarihi;
- arkadaşlık istekleri ve arkadaş listeniz;
- tezahüratlar (arkadaş başına haftada bir).

Vücut ağırlığınız, boyunuz, yaşınız, egzersiz geçmişiniz ve notlarınız **yüklenmez**. Serinizin gösterilmesini uygulamadan kapatabilirsiniz.

İstatistiklerinizi siz ve **onaylı arkadaşlarınız** görürsünüz. Diğer kullanıcılar, kullanıcı adınızı, QR kodunuzu veya bağlantınızı biliyorlarsa yalnızca kullanıcı adınızı ve görünen adınızı görebilir. Kullanıcı adıyla aramayı ayarlardan kapatabilirsiniz.

Arkadaş verileri Avrupa'daki Cloud Firestore'da (çoklu bölge `eur3`) saklanır. Veriler iletim sırasında şifrelenir (TLS) ve erişim veritabanı güvenlik kurallarıyla sınırlandırılır.

Hukuki dayanak (GDPR/KVKK): giriş yaparak kullanmayı seçtiğiniz özelliğin sağlanması (sözleşmenin ifası).

## 4. İzinler

- **Kamera**: yalnızca bir arkadaşın QR kodunu taramak için. Görüntüler kaydedilmez veya yüklenmez.
- **Bildirimler**: yalnızca yerel antrenman hatırlatıcıları.
- **Titreşim**: antrenman ve hatırlatıcılarda geri bildirim.
- **İnternet**: arkadaş özellikleri ve Google Play için.
- **Reklam kimliği**: Google AdMob tarafından reklam gösterimi ve ölçümü için kullanılır (yalnızca ücretsiz sürüm). Android ayarlarından sıfırlayabilir veya silebilirsiniz.

## 5. Reklamlar ve onay

Ücretsiz sürüm **Google AdMob** reklamları gösterir: göz atma ekranlarında bannerlar (antrenman sırasında asla), Geçmiş ve İlerleme ekranlarında yerel kartlar, bazı Pro özelliklerini 24 saat açan isteğe bağlı ödüllü video ve tamamlanmış bir antrenmandan sonra görünebilen tam ekran reklam. **MyGymOn Pro** aboneliği (aylık veya yıllık) tüm reklamları kaldırır.

Reklamları göstermek ve ölçmek için Google AdMob ve ortakları cihazınızın reklam kimliğini, IP adresini (yaklaşık konum), cihaz ve uygulama bilgilerini, reklam etkileşimlerini ve tanılama verilerini toplayıp işleyebilir. Reklamverenlere antrenmanlarınıza, profilinize, kilonuza veya arkadaş verilerinize erişim vermeyiz.

AEA, Birleşik Krallık ve İsviçre'de ve yasanın gerektirdiği her yerde, reklam istenmeden önce Google User Messaging Platform üzerinden onayınızı isteriz. Tercihinizi istediğiniz zaman uygulamada değiştirebilirsiniz (Ayarlar → Reklam gizliliği). ABD eyalet yasalarının geçerli olduğu yerlerde aynı şekilde “Verilerimi satma veya paylaşma” seçeneğini seçebilirsiniz. Ayrıca Android sistem ayarlarından reklam kimliğinizi sıfırlayabilir veya silebilir, kişiselleştirilmiş reklamları kapatabilirsiniz. Hukuki dayanak (GDPR): açık rızanız (md. 6/1-a). Reklam içeriği genel izleyici kitlesine uygun materyalle (PG veya altı) sınırlıdır.

## 6. Satın almalar

MyGymOn Pro abonelikleri Google Play üzerinden yönetilir. Ödeme bilgilerini Google işler, biz görmeyiz. Yalnızca abonelik durumunu alırız.

## 7. Saklama süresi

Arkadaş verileri hesabınızı silene kadar saklanır. Silindikten sonra profiliniz, kullanıcı adınız, istatistikleriniz ve arkadaş bağlantılarınız kaldırılır. Gönderdiğiniz tezahüratlar adınız olmadan alıcıların profillerinde kalır (yalnızca teknik bir tanımlayıcı kalır) ve alıcı hesabını sildiğinde kaybolur.

## 8. Haklarınız

Verilerinizin bir kopyasını isteyebilir, düzeltebilir, hesabınızı silebilir, işlemeyi kısıtlayabilir veya buna itiraz edebilir ve ülkenizdeki veri koruma otoritesine şikâyette bulunabilirsiniz. Hesabınızı uygulamadan veya e-postayla silebilirsiniz (bkz. [Hesap silme]({{ '/delete-account/' | relative_url }})). Sorularınız için: [{{ site.contact_email }}](mailto:{{ site.contact_email }}).

## 9. Çocuklar

Uygulama 16 yaş altı çocuklara yönelik değildir ve onların verilerini bilerek toplamayız.

## 10. Üçüncü taraflar

Google LLC (Firebase Authentication, Cloud Firestore, Google Play) verileri kendi koşulları ve gizlilik politikası uyarınca işler. Google, standart sözleşme maddeleri çerçevesinde verileri AB'de ve ABD dahil diğer ülkelerde işleyebilir. Google AdMob ve Google User Messaging Platform, reklam ve onay verilerini 5. bölümde açıklandığı gibi işler.

## 11. Değişiklikler

Bu politika değişirse yukarıdaki tarihi güncelleriz. Önemli değişiklikler uygulamada gösterilir.
