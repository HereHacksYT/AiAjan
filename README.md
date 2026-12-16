# AI Ajan

Kendi API anahtarınızla çalışan, Kotlin + Jetpack Compose ile yazılmış native Android uygulaması.
Bir yapay zeka ajanı, uygulamanın içindeki WebView'de gerçek siteleri (YouTube, GitHub dahil) açar;
JavaScript enjeksiyonuyla sayfayı okur, tıklar, yazar, dosya yükler. İsteğe bağlı erişilebilirlik
servisiyle diğer uygulamalara da dokunabilir.

- Tek modül, minSdk 26, targetSdk 34, arayüz Türkçe, açık/koyu tema
- Sağlayıcılar: Claude, Gemini, OpenAI, Groq, DeepSeek, özel OpenAI uyumlu uç nokta
- Backend yok; API anahtarları şifreli saklanır ve yalnızca sağlayıcının kendi sunucusuna gider

## APK'yı GitHub Actions ile derleme (bilgisayar gerekmez)

1. GitHub'da yeni bir depo oluşturun (ana dal adı `main` olsun).
2. Bu projenin dosyalarını depoya yükleyin (iki yol):
   - **Yol A (önerilen, telefondan kolay):** Depoda *Add file → Create new file* deyin, dosya adına
     `.github/workflows/android.yml` yazın ve bu projedeki aynı dosyanın içeriğini yapıştırın.
     Sonra *Add file → Upload files* ile **`AIAjan.zip` dosyasını olduğu gibi** (açmadan) yükleyip commit edin.
     İş akışı zip'i kendisi açar.
   - **Yol B:** Klasör yapısını koruyarak tüm dosyaları (kökte `settings.gradle.kts`, `app/`, `.github/` …) yükleyin
     (bilgisayarda veya klasör yüklemeyi destekleyen bir tarayıcıda).
3. `main` dalına push (commit) yapınca derleme kendiliğinden başlar. Elle başlatmak için:
   **Actions** sekmesi → *Android APK derle* → **Run workflow**.
4. Derleme bitince (≈5–10 dk) çalıştırmanın sayfasında **Artifacts** altından `AIAjan-debug-apk` dosyasını indirin.
   Zip'in içindeki `app-debug.apk` dosyasını telefonda açıp kurun
   (Ayarlar'dan "bilinmeyen kaynaklardan yüklemeye" izin vermeniz gerekebilir).

> **Kodu push ettikten sonra Actions sekmesinden APK'yı indirin.**

Derleme hata verirse Actions'taki kırmızı adımın günlüğünü açıp hata satırını bana iletin.
İş akışı JDK 17, Gradle 8.7 (Gradle Wrapper gerekmez), Android SDK 34 kullanır. İlk derleme bağımlılıkları indirdiği için daha uzun sürer.

## İlk kullanım

1. Uygulamayı açın, gizlilik metnini okuyup kutuyu işaretleyin.
2. **Ayarlar** → sağlayıcıyı seçin, API anahtarınızı yapıştırıp **Anahtarı kaydet**'e basın.
3. İsterseniz **Modelleri getir** ile sağlayıcının model listesinden seçim yapın (varsayılan model adları yalnızca öneridir;
   eskirse listeden güncelini seçin).
4. Sohbete bir görev yazın, örn. *"github.com'da anthropics organizasyonunu aç ve ilk depoyu özetle"*.
5. Ajan yeni bir sitede işlem yapmak istediğinde izin sorar; verdiğiniz izinler Ayarlar → *İzin verilen siteler*'de görünür ve kaldırılabilir.

### Arayüz

- Geniş ekranda tarayıcı solda, sohbet sağda; telefon dikteyken üst üste. Aradaki çubuğu sürükleyerek oranı değiştirebilirsiniz.
- Üst çubuktaki düğmelerle her iki panel kapatılıp açılabilir (kapalı tarayıcı arka planda çalışmaya devam eder).
- Mikrofon düğmesi: izin yoksa soluk görünür, dokununca izin ister. Konuşma tr-TR olarak metne çevrilir; göndermeden önce düzenleyebilirsiniz.
- **Durdur** düğmesi ajanı anında keser.

## Ajan araçları

`navigate`, `click`, `type`, `read_dom`, `upload_file`, `ask_user`, `switch_tab`, `new_tab`.
Erişilebilirlik servisi açık ve izin verilmişse ek olarak `device_read_screen`, `device_click_text`, `device_click_xy`, `device_global_action`.
Ajan en fazla 12 adım atar; adım sınırına gelirse size haber verir.

`read_dom`, sayfa metnini ve görünür etkileşimli öğeleri `ref` numaralarıyla listeler (öğelere geçici `data-aj-ref` özniteliği eklenir);
`click`/`type` bu numarayı ya da CSS seçiciyi kabul eder.

## İzinler

| İzin | Neden |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | API istekleri ve WebView |
| `RECORD_AUDIO` | Sesle yazma (çalışma zamanında istenir) |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MICROPHONE`, `FOREGROUND_SERVICE_DATA_SYNC` | Ajan/mikrofon çalışırken "AI Ajan çalışıyor" bildirimiyle süreci canlı tutmak (Android 14 tür izinleri) |
| `POST_NOTIFICATIONS` | Android 13+ için bildirimin görünmesi |
| `BIND_ACCESSIBILITY_SERVICE` | Opsiyonel; yalnızca siz Ayarlar → Erişilebilirlik'ten açarsanız |

Ön plan servisi yalnızca uygulama açıkken, siz bir görev başlattığınızda veya mikrofona bastığınızda başlar (Android 12+ arka plan kısıtı).

## Güvenlik notları

- **API anahtarları:** `EncryptedSharedPreferences` (Android Keystore, AES-256) içinde. Buluta yedeklenmez (`allowBackup=false`, veri aktarım kuralları boş).
  Anahtar yalnızca sağlayıcının kendi uç noktasına gider; HTTP istemcisi yönlendirmeleri takip etmez (anahtar başka adrese sızmasın diye).
  Gemini anahtarı URL'de değil `x-goog-api-key` başlığında gönderilir. Özel sağlayıcı adresi zorunlu olarak `https://` olmalıdır.
- **Komut enjeksiyonu:** Web sayfaları ajanı yönlendirmeye çalışan gizli metinler içerebilir. Sayfa içeriği modele "güvenilmeyen veri" etiketiyle verilir
  ve sistem komutu bunlara uymamasını söyler; yine de bu tam koruma değildir. Hassas hesaplarda (banka, e-posta) ajanı kullanmayın, sohbeti izleyin.
- **Site izni:** Ajanın DOM araçları ve `navigate`, host bazında verdiğiniz izne bağlıdır; yönlendirme ile host değişirse yeniden sorulur.
- **Parola alanları:** `type` aracı `input[type=password]` alanlarına yazmayı reddeder; ajan sizden alanı kendinizin doldurmasını ister.
- **Önemli işlemler:** Sistem komutu, satın alma/silme/gönderme gibi işlemlerden önce `ask_user` ile onay istemesini söyler. Bu model davranışına dayanır, kod ile zorlanmaz.
- **WebView:** `file://` erişimi kapalıdır (`allowFileAccess=false`; yükleme `content://` ve sistem dosya seçicisiyle çalıştığı için etkilenmez).
  `http/https/about` dışındaki şemalar (`intent:`, `market:`, `tel:` …) sayfalar tarafından açılamaz. SSL hatalarında yükleme iptal edilir. İndirmeler desteklenmez.
- **Erişilebilirlik servisi:** Olayları dinlemez/saklamaz; yalnızca ajan çağırınca çalışır. Ayrıca iki kapı vardır: Android'de servisin açılması **ve**
  uygulamada "Ajan diğer uygulamalara dokunabilsin" anahtarı. Ajanın kendi izinlerini değiştirmesini önlemek için sistem ayarları, izin ekranları ve paket yükleyici üzerinde işlem engellenir.
- **Debug APK:** Debug anahtarıyla imzalanır; kişisel kullanım içindir.

## Bilinen sınırlar

- Google gibi bazı siteler gömülü WebView'de oturum açmayı engelleyebilir ("güvenli olmayan tarayıcı"). Bu durumda bu sitelerde ajan oturum gerektiren işleri yapamaz.
- `read_dom`, gölge DOM (shadow DOM) ve çapraz kaynaklı iframe içeriğini görmez; canvas tabanlı sayfalarda sınırlıdır.
- Yükleme için dosya 5 MB ile sınırlıdır.
- Cihaz araçları (erişilebilirlik) bazı uygulamalarda (güvenli ekranlar, `FLAG_SECURE`) çalışmaz.
- Model adları ve sağlayıcı API'leri zamanla değişir; "Modelleri getir" ile güncel listeyi kullanın.

## Proje yapısı

```
app/src/main/java/com/aiajan/app/
  llm/       LLMProvider arayüzü, Claude/Gemini/OpenAI/CustomOpenAI adaptörleri, hata eşleme, Retrofit istemcisi
  tools/     Araç tanımları (JSON Schema) ve çalıştırıcı
  browser/   Çoklu sekmeli WebView yöneticisi + enjekte edilen JS
  agent/     Ajan döngüsü ve sistem komutu
  a11y/      Opsiyonel erişilebilirlik servisi
  service/   Ön plan servisi
  speech/    SpeechRecognizer (tr-TR)
  data/      Şifreli ayarlar, Room (SiteGrant)
  ui/        Compose ekranları ve ViewModel'ler
.github/workflows/android.yml
```
