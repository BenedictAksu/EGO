# EGO

**Built by Aksu.** Windows için kişisel bir asistan: komut çalıştırır, dosyalarınla ve programlarınla çalışır, fareyi ve klavyeyi kullanır, internette arar, hatırlatma ve not tutar, dinler ve konuşur.

Bu 0.2 sürümü, yani ilk deneme: hata çıkabilir. Fark ettiğin her şeyi Aksu'ya söyle.

## Ne gerekiyor?
- Windows 10 ya da 11 (64 bit), yaklaşık 3,3 GB boş yer ve internet (kurulum yaklaşık 2,3 GB indirir). Ekran kartı gerekmez; kart yoksa konuşmanı anlaması birkaç saniye daha uzun sürer.
- **Claude'a bağlanmak için iki yoldan biri.** EGO'nun kendisi ücretsizdir.
  - **Kendi Anthropic API anahtarın** (varsayılan): her isteğin parasını Anthropic **senden** alır.
  - **Kendi Claude Code'un**, Claude Pro ya da Max üyeliğin varsa: EGO, senin kurduğun ve kendin giriş yaptığın Claude Code'u çalıştırır. Kullanım kendi üyeliğinin limitinden düşer. EGO claude.ai girişi sunmaz; giriş bilgilerini okumaz, saklamaz, kimseye iletmez. Bu yolu kullanırsan Anthropic'in şartları geçerlidir.

## Kurulum
1. `EGO_Setup.exe` dosyasını [sürümler sayfasından](https://github.com/BenedictAksu/EGO/releases/latest) indir ve çift tıkla. Windows **"Windows kişisel bilgisayarınızı korudu"** diyebilir, çünkü dosyanın ücretli imzası yok. Dosyayı o sayfadan ya da doğrudan Aksu'dan aldıysan: *Ek bilgi*, sonra *Yine de çalıştır*. Başka yerden geldiyse çalıştırma.
2. Kurulum bir **şifre** sorar: şifreyi Aksu verir. Sonra kurulumu izle. Yönetici izni gerekmez. İnternet koparsa kaldığı yerden devam eder; durdurduysan kurulumu yeniden başlat.
3. EGO'yu aç ve **Connect Claude** düğmesine bas: Anthropic'in sayfasını aç, orada bir anahtar oluştur (hesap ve biraz kredi ister), buraya yapıştır. EGO onu dener.
   Kendi Claude Code'unu kullanacaksan: [Anthropic'in sayfasından](https://code.claude.com/docs/en/setup) kur, terminalde `claude auth login` yazıp giriş yap, sonra Settings > AI model içinde *My Claude Code* altından bir model seç.
4. Anahtar kullanıyorsan, sorduğunda **aylık sınır koy**. EGO o tutarda durur (kendi tahminine göre). Anthropic'in sayfasında da sınır koyabilirsin; kesin olan odur.
5. Sesini duymak istersen "Spoken replies" ayarını aç. "Hey EGO" deyince uyanır. Türkçe konuşabilirsin, Türkçe cevap verir.

Pencereyi kapatmak EGO'yu kapatmaz: sağ altta, saatin yanında bekler. Oradaki simgesine sağ tıklayıp *Close EGO* de.

## Bilmen gerekenler
- EGO şunlardan önce sana sorar: **silme, kurma veya indirme, mesaj gönderme, satın alma, sistem ayarı değiştirme.** Bir web sayfası, e-posta veya indirilmiş dosya okuduktan sonra, senin istemediğin bir bilgiyi, notu, hatırlatıcıyı veya rutini kaydetmeden önce de sorar. Bu denetimi yapay zekâ yapar ve yanılabilir: yedek al, kaybedemeyeceğin şeylerle yalnız bırakma. Stop düğmesi EGO'nun o an yaptığı işi hemen durdurur. Arka plandaki iş devam eder (EGO bunu söyler), onun kendi STOP düğmesi var; EGO'yu kapatmak hepsini bitirir.
- Yazdıkların, söylediklerin (yazı olarak) ve EGO'nun iş için okuduğu dosyalar ile ekran görüntüleri Anthropic'e gider. Settings içinde yerel bir model (Ollama) seçersen sohbet Anthropic yerine bilgisayarındaki Ollama'ya gider; rutinler, Claude bağlıysa yine Claude'a gider. Sesin bu bilgisayarda kalır. Ayrıntılar `README.md` içinde.

## Yeni sürüm
EGO günde bir kez GitHub'a yeni sürüm çıkıp çıkmadığını sorar. Çıktıysa neyin değiştiğini gösteren bir pencere açılır: **Update** (güncelle) ve **Close** (kapat). Update'e basmadan hiçbir şey inmez; basınca EGO kurulumu indirir, doğrular ve başlatır; kurulum Aksu'nun verdiği şifreyi yine sorar. Ya da yeni `EGO_Setup.exe` dosyasına çift tıkla, önce kaldırma. Eskisinin üzerine kurulur: ayarların, anahtarın, sohbetlerin ve notların kalır, sadece yeni olanlar iner.

## Kaldırma
Windows Ayarlar > Uygulamalar > Yüklü uygulamalar > EGO > Kaldır. Notlarını, sohbetlerini ve ayarlarını saklamak isteyip istemediğini sorar; saklarsan EGO'nun klasöründe kalırlar (genelde `%LOCALAPPDATA%\Programs\EGO`), API anahtarın da `ego_config.json` içinde kalır.

## Lisans
EGO'nun kodu herkese açık değildir, tüm hakları saklıdır. EGO'nun kullandığı parçalar ve **sesin (Supertonic 3) seni de bağlayan kullanım kuralları** `LICENSES.md` içinde.
