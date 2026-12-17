# Microsoft Purview HR Data Connector: Power Apps ve Power Automate ile Uçtan Uca Çalışan Ayrılışı Entegrasyonu

![HR Data Connector uçtan uca mimari kapak görseli](assets/hr-data-connector-kapak.png)

Bu rehber, Microsoft Purview **Insider Risk Management (IRM)** için *Employee resignation* verisinin nasıl hazırlanıp aktarılacağını anlatır. Depo bir teknik rehber ve örnekler içerir; kurulmuş bir uygulama, akış paketi veya üretim doğrulaması sunmaz. Gerçek İK verilerini, ortam bilgilerini veya kimlik bilgilerini depoya koymayın.

> **Fiilî kurulum sırası: [5. SharePoint](#5-sharepoint-alanını-hazırlama) → [7. Entra ID](#7-entra-id-uygulama-kaydı-ve-kimlik-doğrulama) → [6. Purview](#6-microsoft-purview-hr-data-connector-oluşturma) → [8. Flow 2](#8-power-automate-flow-2-sharepoint--purview).** Ardından 9–12. bölümlerde Flow 1'i, uygulamayı, erişimi ve testleri tamamlayın. Purview sihirbazı, Entra uygulamasının **Application (client) ID** değerini ister.

## İçindekiler

1. [Amaç, kapsam ve beklenen sonuç](#1-amaç-kapsam-ve-beklenen-sonuç)
2. [Mimari ve veri akışı](#2-mimari-ve-veri-akışı)
3. [Ön koşullar ve sorumluluklar](#3-ön-koşullar-ve-sorumluluklar)
4. [CSV veri modeli](#4-csv-veri-modeli)
5. [SharePoint alanını hazırlama](#5-sharepoint-alanını-hazırlama)
6. [Microsoft Purview HR Data Connector oluşturma](#6-microsoft-purview-hr-data-connector-oluşturma)
7. [Entra ID uygulama kaydı ve kimlik doğrulama](#7-entra-id-uygulama-kaydı-ve-kimlik-doğrulama)
8. [Power Automate Flow 2: SharePoint → Purview](#8-power-automate-flow-2-sharepoint--purview)
9. [Power Automate Flow 1: Power Apps → SharePoint](#9-power-automate-flow-1-power-apps--sharepoint)
10. [Power Apps: çoklu çalışan seçimi ve Power Fx](#10-power-apps-çoklu-çalışan-seçimi-ve-power-fx)
11. [Kullanıcı paylaşımı ve run-only yetkileri](#11-kullanıcı-paylaşımı-ve-run-only-yetkileri)
12. [Uçtan uca test ve doğrulama](#12-uçtan-uca-test-ve-doğrulama)
13. [Sık karşılaşılan hatalar](#13-sık-karşılaşılan-hatalar)
14. [İşletim, güvenlik ve sınırlamalar](#14-işletim-güvenlik-ve-sınırlamalar)
15. [Kaynaklar](#15-kaynaklar)

## 1. Amaç, kapsam ve beklenen sonuç

![Amaç, kapsam ve beklenen sonuç](assets/01.png)

**Amaç.** Yetkili İK kullanıcısı, elle CSV hazırlamadan bir veya birden çok çalışan için ayrılış bilgisi girebilsin. Kullanıcıları seçer, istifa bildirimi ve son çalışma tarihlerini girer; uygulama her çalışan için bir CSV satırı üretir.

**Kapsam.** Canvas uygulaması girişi toplar, Flow 1 CSV dosyasını kısıtlı bir SharePoint kitaplığına yazar, Flow 2 yeni dosyayı Purview HR Data Connector'a gönderir. Yalnızca *Employee resignation* ele alınır. Bir gönderimde tüm seçili çalışanlara aynı tarihler uygulanır. Çalışan başına farklı tarihler, diğer İK senaryoları ve IRM politika tasarımı bu örneğin kapsamı dışındadır.

**Beklenen sonuç.** Üç ayrı durumu izleyin: **kayıt/dosya oluşturuldu ≠ Purview kaydı kabul etti ≠ IRM uyarısı üretildi.** SharePoint dosyası yalnızca yazmayı doğrular; yükleme isteğinin HTTP başarısı bile satırların kabul edildiğini göstermez. Satır kabulünü Purview connector günlüğünden doğrulayın. IRM uyarısı ise ilgili etkin politikanın kapsamına, sinyallere ve değerlendirme koşullarına bağlıdır.

## 2. Mimari ve veri akışı

![Power Apps'ten Purview'a veri akışı](assets/02.png)

```mermaid
flowchart TD
  A[Yetkili İK kullanıcısı] --> B[Power Apps: çalışanlar ve tarihler]
  B -->|CSVContent| C[Flow 1: PA_HR_CreateCSV_MultiUser]
  C -->|Create file| D[(SharePoint Incoming)]
  D -->|Yeni dosya| E[Flow 2: PA_HR_UploadToPurview]
  E -->|Client credentials| F[Microsoft Entra ID]
  F -->|Erişim belirteci| E
  E -->|CSV + belirteç + Job ID| G[Purview HR Data Connector]
  G --> H[Connector günlüğü: kayıt işleme sonucu]
  G -.-> I[IRM: ilgili politika kapsamında değerlendirme]
```

Power Apps'ye Purview kimlik bilgisi verilmez. Flow 1 yalnızca SharePoint yazma işlemini ve sonucunu yönetir. Flow 2, SharePoint okuma bağlantısı ve Entra uygulama kimliğiyle ayrı çalışır. SharePoint ara depodur; erişim, saklama ve silme kuralları tanımlanmalıdır.

## 3. Ön koşullar ve sorumluluklar

![Kurulum ön koşulları ve sorumluluklar](assets/03.png)

- **Purview ve uyumluluk:** Connector oluşturacak kullanıcı için **Data Connector Admin**, desteklenen bulut, ilgili Purview/IRM lisansları, veri işleme onayı ve politika kapsamını kontrol edin.
- **Entra ve kasa:** Uygulama kaydı açma yetkisini, gizli dizi kasasını, yalnız gerekli okuma yetkisini ve rotasyon sorumlusunu belirleyin.
- **Power Platform:** Doğru ortamı seçin; DLP politikalarının SharePoint, Office 365 Users, HTTP ve kullanılıyorsa Azure Key Vault bağlantılarına birlikte izin verdiğini doğrulayın. Canvas app, akış ve Premium eylem lisanslarını ilgili yöneticiyle kontrol edin.
- **SharePoint ve İK:** Site sahibi, akış bağlantı kimlikleri, yetkili İK kullanıcıları, veri saklama süresi, tekrar işleme ve hata inceleme sorumluları ayrı ayrı tanımlansın.
- **Ağ:** Ticari bulut için Microsoft Learn'de belirtilen `webhook.ingestion.office.com` erişimini kuruluşun çıkış ve güvenlik duvarı kurallarına göre kontrol edin. Farklı bulutlarda ilgili resmi kılavuzu kullanın.

## 4. CSV veri modeli

![Çalışan ayrılışı CSV şeması](assets/04.png)

```csv
UserPrincipalName,ResignationDate,LastWorkingDate
```

[Örnek CSV](examples/sample-resignation.csv) bu başlığı ve değiştirilecek yer tutucuları içerir; **olduğu gibi gönderilmez**. Deneme için onaylı ortamda yalnız sentetik test hesaplarını kullanın, tarih yer tutucularını güncel test tarihleriyle değiştirin. Gerçek UPN veya test çıktısı depoya girmez.

| Sütun | Anlamı |
| --- | --- |
| `UserPrincipalName` | Entra kullanıcı asıl adı; e-posta takma adı veya görünen ad değil. |
| `ResignationDate` | İstifa bildirimi veya resmi ayrılış bildirimi tarihi. |
| `LastWorkingDate` | Son çalışma tarihi. Başvuru dokümanına göre yüklemeden altı aydan daha eski veya bir yıldan daha ileri olmamalı. |

Sütun adları örnektir; Purview eşlemesi dosyadaki başlıkları kullanmalıdır. UTF-8, virgül ayıracı ve tek başlık satırı kullanın. Her çalışana bir satır düşmeli; boş veya mükerrer UPN ve ters tarih sırası olmamalı. Bölüm 10 tarihleri ISO 8601 biçiminde `YYYY-MM-DDT00:00:00Z` olarak çıkarır; bu **UTC gece yarısıdır**, yerel saatin UTC'ye dönüşümü değildir. İK ile tarih semantiğini doğrulayın. Microsoft Learn'deki dosya başına sınırı kontrol edin; daha büyük partileri ayrı dosyalara bölün. Excel'in görünümüne değil, düz metin içeriğine ve CSV ayrıştırma sonucuna bakın.

## 5. SharePoint alanını hazırlama

![Özel SharePoint sitesi, belge kitaplığı ve klasörleri](assets/05.png)

1. Microsoft 365 uygulama başlatıcısından **SharePoint**'i açıp SharePoint başlangıç sayfasına gidin. **Create site → Team site** seçin. Seçenek yoksa site oluşturma yetkisi olan yöneticiden isteyin.
2. Site adı olarak örneğin `IRM-HRDATA` yazın. Gizlilik ayarında **Private – only members can access this site** seçin. Oluşturmayı tamamlayın; sahipleri ve üyeleri yalnızca yetkili kişilerle sınırlayın.
3. Yeni sitenin menüsünden veya **Settings** dişlisinden **Site contents → New → Document library** seçin. Gerekirse **Blank library** ile başlayın. `IRM_HR_DataConnector_Files` adını girip **Create** seçin.
4. **Site contents** üzerinden `IRM_HR_DataConnector_Files` kitaplığını açın. Kitaplık kökünde **New → Folder** (bazı arayüzlerde **New Folder**) seçip `Incoming` oluşturun. Kitaplığın köküne dönüp aynı adımla `Processed` ve `Failed` oluşturun. Bunlar kardeş klasörlerdir; **varsayılan olarak dosya taşımazlar**. Son iki klasörü yalnızca elle veya ayrıca tasarlanmış bir taşıma/karantina süreciyle kullanın.
5. Site sahibi erişimi yönetir. Flow 1 bağlantısına `Incoming`'e dosya yazmak, Flow 2 bağlantısına `Incoming`'i ve dosyalarını okumak için gereken en dar erişimi verin. Otomatik taşıma eklenmedikçe Flow 2'ye yazma/taşıma hakkı vermeyin. İK kullanıcıları onaylı akış bağlantısıyla çalışıyorsa kitaplığı kendileriyle doğrudan paylaşmak zorunda değilsiniz; ayrıntılar [11. bölümde](#11-kullanıcı-paylaşımı-ve-run-only-yetkileri).
6. Tasarımcıda siteyi (**Site Address**), kitaplığı (**Library Name**) ve klasörü (**Folder** veya **Folder Path**) seçicilerden doğrulayın. Örnek gösterim: `https://<sharepoint-host>/sites/IRM-HRDATA` ve `/<kitaplık-yolu>/Incoming`. Bunlar gerçek adresler değildir; kitaplığın görünen adı URL yolundan farklı olabilir. Flow 1'in yazdığı ve Flow 2'nin izlediği konum aynı olmalıdır.

Bağlayıcı alanları için [SharePoint bağlayıcı başvurusu](https://learn.microsoft.com/en-us/connectors/sharepointonline/) kullanılabilir.

## 6. Microsoft Purview HR Data Connector oluşturma

![Purview HR connector ve sütun eşlemesi](assets/06.png)

> **Ön koşul: 7. bölümü önce uygulayın.** Sihirbazın bağlantı adımı Entra **Application (client) ID** ister. Buraya **Directory (tenant) ID**, Secret ID veya secret değeri yazılmaz.

1. [Microsoft Purview](https://purview.microsoft.com) portalına **Data Connector Admin** yetkisiyle girin. **Settings → Data connectors → My connectors → Add connector → HR** seçin; seçenek **HR (preview)** olarak da görünebilir.
2. **Setup the connection** kartında uygulama kimliğini ve bağlayıcı adını girin. Örnek ad: `HR_Employee_Resignation`. **Next** seçin.
3. **HR scenarios** ekranında yalnızca **Employee resignation** seçin. Dosya eşlemesinde **Manually provide the mapping details** seçip alanları `UserPrincipalName`, `ResignationDate`, `LastWorkingDate` başlıklarına bağlayın. Alternatif olarak onaylı sentetik örnekle **Upload a sample file** yolunu kullanıp sütunları listeden seçin. Bir tek senaryo için ek `HRScenario` sütunu gerekmez.
4. **Review → Finish** ile oluşturun. Özet ekranından (veya bağlayıcıyı açıp ayrıntılardan) **Connector job ID** değerini alın; güvenli ortam yapılandırmasına kaydedin. Flow 2 bunu ilgili HR connector'ı hedeflemek için kullanır. **Done** seçin.
5. [8. bölümdeki](#8-power-automate-flow-2-sharepoint--purview) testi izlemek için aynı bağlayıcının **Progress** alanını kullanın. Bağlayıcının listelenmesi henüz veri gönderildiği anlamına gelmez.

## 7. Entra ID uygulama kaydı ve kimlik doğrulama

![Entra uygulama kimliği, kiracı kimliği ve güvenli kimlik bilgisi](assets/07.png)

1. [Microsoft Entra admin center](https://entra.microsoft.com) içinde doğru dizini seçin. **Entra ID → App registrations → New registration** yolunu açın.
2. Açıklayıcı bir ad girin. **Supported account types** bölümünde **Accounts in this organizational directory only (Single tenant)** seçin. Bu akış kullanıcı oturumu açmayan bir daemon gibi çalışır; **Redirect URI** alanını boş bırakın. **Register** seçin.
3. Yeni kaydın **Overview** ekranından **Directory (tenant) ID** ve **Application (client) ID** değerlerini güvenli yapılandırmaya alın. İlki Flow 2'nin token isteğinde dizini belirtir; ikincisi hem Purview bağlantı ayarına (6. bölüm) hem Flow 2'nin token isteğine gider. **Object ID** bunlardan biri değildir.
4. **Certificates & secrets → Client secrets → New client secret** seçin. Açıklama ve kurum politikasına uygun **Expires** süresi seçip **Add** deyin.
5. Aynı ekranda yeni secret'ın **Value** sütununu **hemen** Azure Key Vault gibi onaylı bir kasaya kopyalayın. **Secret ID** kimlik doğrulama değeri değildir; ekrandan ayrıldığınızda **Value** tekrar görüntülenemez. Depoya, Power Fx'e, düz metin akış parametresine, günlük veya ekran görüntüsüne yazmayın. Kaybolursa yenisini oluşturun ve kullanılmayanı iptal edin.
6. Bu akış için sırf uygulama kaydı açıldı diye Microsoft Graph izinleri eklemeyin veya yönetici onayı vermeyin. Office 365 Users araması ayrı bir Power Apps bağlantısıdır. Yalnızca belgelenmiş ve kurumca onaylı izinleri kullanın; secret sahibini, rotasyon tarihini ve acil iptal sürecini belirleyin.

Başvurular: [Uygulama kaydetme](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app) · [Kimlik bilgisi ekleme](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials).

## 8. Power Automate Flow 2: SharePoint → Purview

![Flow 2 SharePoint uyarlaması: tetikleyici, içerik, kimlik doğrulama ve yükleme](assets/08.png)

**8.1 — Resmî şablonu içeri alın.** [Microsoft Learn, Adım 7](https://learn.microsoft.com/en-us/purview/import-hr-data#step-7-upload-data-by-using-power-automate-templates) örneği **OneDrive for Business'ta yeni dosya** ile başlar. [ImportHRDataforIRM.zip](https://github.com/microsoft/m365-compliance-connector-sample-scripts/blob/main/ImportHRDataforIRM.zip) paketini Microsoft deposundan alın. Power Automate'te doğru ortamda **My flows → Import** açın, ZIP'i yükleyin, akışın adını ve **OneDrive for Business** bağlantısını ayarlayın, **Import → Open flow** seçin. Ardından akışın düzenleyicisini (**Edit**) açın ve SharePoint uyarlaması hazır olana kadar akışı kapalı tutun. Örnek akış adı: `PA_HR_UploadToPurview`.

![Akış listesinde yalnızca örnek Flow 2 adı](assets/08-list.png)

Liste satırı yalnızca örnek adı gösterir; kart ayarlarını veya çalıştırma sonucunu göstermez. Aşağıdaki token ve yükleme kart adları **işlevsel adlardır**; ZIP'in içindeki eylem adları veya eşlemeler doğrulanmış değildir. İçe aktardığınız kopyada kart başlıklarına, girişlere ve varsa **Peek code / Code view** görünümüne bakın. Bu görünüm hassas değer içerebilir; paylaşmayın.

**8.2 — Belgelenen altı alanın karşılığını bulun.** Şablondaki yapılandırma kartlarını açın ve şu girdilerin nerede kullanıldığını izleyin. Tek bir kartta veya aynı adlarla görünmeleri şart değildir.

| Microsoft Learn alanı | Kaynak / SharePoint uyarlaması |
| --- | --- |
| **App ID** | Entra **Application (client) ID**, bölüm 7. |
| **App Secret** | Kasanın çalışma zamanında verdiği secret **Value**; Secret ID değil. |
| **File location** | Özgün örnekte izlenen OneDrive for Business konumu; uyarlamada SharePoint **Site Address**, **Library Name**, **Folder**. |
| **Job ID** | İlgili Purview HR bağlayıcısının **Connector job ID** değeri, bölüm 6. |
| **Tenant ID** | Entra **Directory (tenant) ID**, bölüm 7. |
| **URI** | Ticari bulut için belgelenen `https://webhook.ingestion.office.com/api/signals`. Buluta uygun değeri ayrı teyit edin. |

**8.3 — [SharePoint uyarlaması] Tetikleyiciyi değiştirin.** OneDrive tetikleyicisinin hangi kartlara dinamik içerik verdiğine bakın. Sonra onu **SharePoint → When a file is created (properties only)** ile değiştirin; silip yeniden eklediyseniz aşağıdaki dinamik alanları yeniden bağlayın. Tetikleyici kartını açın ve bağlantıyı kontrol edin:

1. **Site Address:** Bölüm 5'te oluşturulan özel site.
2. **Library Name:** `IRM_HR_DataConnector_Files` örnek kitaplığı.
3. **Folder:** Seçiciden doğrudan `Incoming`. Alan kapalıysa gelişmiş parametrelerden açın.
4. Bir **Condition** kartında tetikleyicinin gerçek dinamik alanlarını kullanın: **Is folder** *false*, **File name with extension** küçük harfe çevrildiğinde `.csv` ile bitiyor ve **Folder path** yalnızca doğrudan `Incoming` yoluyla eşleşiyor. Yolun baştaki/sondaki `/` farkını tutarlı biçimde normalize edin, ön ek testiyle alt klasörleri yanlışlıkla dahil etmeyin. Tasarımcı etiketleri değişirse çıkan alanları sentetik bir denemeyle doğrulayın; iç alan adlarını tahmin etmeyin. **Yes** dalı dosyayı işler; **No** dalı dosya okuma, token alma ve yüklemeyi çalıştırmaz. Dilerseniz aynı ölçütleri daha sonra tetikleyici koşuluna taşıyın.

![SharePoint tetikleyici, filtre ve dosya içeriği alanları](assets/08-input.png)

**8.4 — [SharePoint uyarlaması] Dosya baytlarını alın.** **Yes** dalında **SharePoint → Get file content** kartını ekleyip açın. **Site Address:** tetikleyiciyle aynı site. **File Identifier:** tetikleyiciden gelen dinamik **Identifier**; sayısal öğe **ID**'si, dosya adı veya yol değil. Yükleme eşlemesinde **File name with extension** dosya adıdır; **Get file content → File Content** gerçek dosya gövdesidir. Özellikler tetikleyicisi bayt döndürmez. Önceki OneDrive dosya okuma kartını ve kalan OneDrive dinamik başvurularını ancak yeni eşlemeleri tamamlayınca kaldırın. Kartları ve Flow checker'ı yeniden inceleyin.

**8.5 — [Şablonun kimlik doğrulaması] Secret ve token kartlarını açın.** Microsoft Learn Azure Key Vault kullanımını önerir. Onaylı bir **Azure Key Vault → Get secret** (veya eşdeğer kasa) kartında kasa/bağlantı ve secret adını seçin; yalnız gerekli secret okuma yetkisini verin. Token alma işlevini yapan içe aktarılmış kartta **Method**, **URI**, **Headers** ve **Body** girişlerini veya eylemin eşdeğer kimlik doğrulama alanlarını açın. Bölüm 7'deki Tenant ID ve App ID ile, çalışma zamanında alınan secret **Value** değerini doğru girdilere bağlayın. İçe aktarılan token sürümünü ve hedef `resource`/`scope` eşlemesini koruyun; form gövdesi kullanılıyorsa özel karakterler doğru URL kodlanmalıdır. Token çıktısından yüklemeye yalnız `access_token` gönderilir. Mevcut ayrıştırma kartı veya ifade varsa onu kullanın; `Parse JSON` ancak yanıt gövdesinden alanı ayırmak için gerekiyorsa eklenir. Token adımı başarısızsa upload çalışmasın.

![Token edinme ve dosya yükleme ayrı işlemlerdir](assets/08-auth.png)

**8.6 — [Şablonun yükleme kartı] HTTP eşlemesini inceleyip dosya kaynağını değiştirin.** Yüklemeyi yapan kartta **Method**, **URI** (ve varsa **Queries**), **Headers** ve **Body** alanlarını sırayla açın. Belgelenen ingestion adresini ve ilgili Job ID'yi doğrulayın. İçe aktarılan kimlik doğrulama ve HTTP gövde eşlemesini koruyun; dosya adı ve içerik kaynaklarını 8.4'teki SharePoint alanlarına bağlayın. Job ID hem URI'ye hem ayrı **Queries** alanına yazılmamalıdır. Bearer başlığı kullanılıyorsa token'ı yalnızca doğrulanmış ingestion hedefinin **Authorization** alanına bağlayın; varsa şablonun eşdeğer kimlik doğrulama alanını çoğaltmayın. Gövde multipart ise dosya alan adı, `filename`, gerçek baytlar ve platformun ürettiği boundary birbirini tutmalıdır. Kart `$multipart` ya da sarmalanmış bir binary çıktı kullanıyorsa mevcut biçimin beklediği değer tipini koruyun. Dosyayı metin adına veya tüm çıktı nesnesinin JSON'una çevirmeyin; zaten Base64 kodlanmış içeriği bir kez daha Base64 yapmayın.

> **Bağımsız PowerShell referansı — ZIP tarifi değildir.** Microsoft'un açık [`sample_script.ps1`](https://raw.githubusercontent.com/microsoft/m365-compliance-connector-sample-scripts/main/sample_script.ps1) kaynağı iki ayrı istek gösterir. İlki tenant'a ait **v1** `/oauth2/token` adresine `POST`, `Content-Type: application/x-www-form-urlencoded` ve `client_id=<APP_ID>`, `client_secret=<VAULT_VALUE>`, `grant_type=client_credentials`, `resource=<VERIFIED_RESOURCE>`, `tenant_id=<TENANT_ID>` kullanır. İkincisi ticari ingestion adresinde `POST /api/signals?jobid=<CONNECTOR_JOB_ID>`, `Authorization: Bearer <ACCESS_TOKEN>` ve `multipart/form-data` gövdesinde adı **`file`** olan dosya parçasını (dosya adı ve baytlar) kullanır. Kod okunmuştur; çalıştırılmamıştır ve ZIP'in aynı kartları, endpoint sürümünü veya hedef kitleyi kullandığını kanıtlamaz. V1 `resource` ile v2 `/oauth2/v2.0/token` `scope` parametrelerini karıştırmayın; hedef kitleyi tahmin etmeyin.

**8.7 — Güvenli geçmiş ve isteğe bağlı hata dalı.** Kasa, token/ayrıştırma, dosya okuma ve yükleme kartlarında **Settings → Secure Inputs / Secure Outputs** seçeneklerini, desteklenen yerlerde, verinin geçtiği tüm kartlar için etkinleştirin. Koşul veya hata dalında değeri tekrar açık çıktıya yazmayın. İsteğe bağlı olarak okuma/token/yüklemeyi bir **Scope** içine alın; ardından ayrı hata **Scope** kartının **Configure run after** ayarında ana kapsam için **has failed / has timed out** seçin. Yalnızca aşama, durum ve güvenli korelasyon kimliğini kaydedin; dosya gövdesi, secret, token ve ham HTTP hata gövdesini eklemeyin. Hata dalı eklemek dosyayı kendiliğinden `Failed` klasörüne taşımaz. Bir gönderimde zaman aşımı, yanıtın kaybı veya belirsiz `5xx` yaşanırsa önce Purview günlüğünü ve tekrar işleme kaydını kontrol edin; körlemesine **Resubmit** yapmayın. Geçici hatalarda sınırlı retry ve mükerrer işleme kontrolünü birlikte tasarlayın.

**8.8 — Kaydedin, etkinleştirin ve iki yerden doğrulayın.** **Save → Flow checker** ile kontrol edin; **Flow overview → Turn on** seçin. Onaylı test ortamındaki `Incoming` klasörüne benzersiz adlı sentetik bir CSV yükleyin. Akış ayrıntılarında **Run history** açıp tetikleyicinin konumunu, filtre dalını, içerik okuma ve token/yükleme kartlarının durumunu sırayla kontrol edin. Güvenli geçmişte gizlenen giriş/çıkış yerine durum, izin verilen tanı işaretleri ve korelasyon bilgisi kullanın. Tanıda token endpoint sürümü ve `resource`/`scope`, tenant/app uyumu, secret süresi, URI/Job ID, multipart yapısı ve bayt eşlemesini ayrı ayrı kontrol edin. Sonra **Purview → Settings → Data connectors → My connectors → ilgili connector → Progress → Download log** ile beklenen satırların alım durumunu doğrulayın. HTTP `2xx`, bağlayıcının her CSV satırını kabul ettiği anlamına gelmez. Test kontrol listesi [12. bölümde](#12-uçtan-uca-test-ve-doğrulama).

## 9. Power Automate Flow 1: Power Apps → SharePoint

![Power Apps CSV girdisi ve SharePoint'e yazma akışı](assets/09.png)

`PA_HR_CreateCSV_MultiUser` tam CSV metnini SharePoint'e yazar. Aşağıdaki tasarımcı görünümü temel kart sırasını gösterir; `status` dönüşü ve hata kapsamı ayrıca eklenir.

![Flow 1 tasarımcısı: CSVContent, iki Compose kartı, Create file ve yanıt](assets/09-designer.png)

1. Power Automate'te **Create → Instant cloud flow → When Power Apps calls a flow (V2)** seçin. Tetikleyici kartında **Add an input → Text** ile yalnızca `CSVContent` ekleyin; çalışan ve tarih için ayrı girdiler açmayın.
2. **Data Operations → Compose** ekleyip `Compose CSVContent` adını verin. **Inputs:** tetikleyicinin `CSVContent` dinamik alanı. İkinci **Compose** kartını `Compose FileName` olarak adlandırın. **Inputs → Expression:**

   ```text
   concat('HR_Resignation_',formatDateTime(utcNow(),'yyyyMMdd_HHmmss'),'_',guid(),'.csv')
   ```

   GUID, aynı saniyedeki ayrı gönderimlerin dosya adlarını ayırır; aynı iş olayının tekrar gönderilmesini önlemez. Dosya adında UPN kullanmayın.
3. Yapılandırılmış yanıt için üst düzeyde iki **Initialize variable** kartı ekleyin: String `resultStatus` = `error`, String `resultFilename` = boş. Ardından bir **Scope** içinde **SharePoint → Create file** kartını açın. **Site Address** = bölüm 5'teki site; **Folder Path** = seçiciden kitaplıktaki `Incoming`; **File Name** = `Compose FileName → Outputs`; **File Content** = `Compose CSVContent → Outputs`.
4. Aynı kapsamda, **Create file başarılı olduktan sonra**, **Set variable** kartlarıyla `resultFilename` = `Compose FileName → Outputs`, son olarak `resultStatus` = `created` yapın. Kapsamdan sonra bir hata **Scope** ekleyip **Configure run after** ile yalnız **has failed / has timed out** seçin. Hata dalında `resultStatus` değerini `error`, `resultFilename` değerini boş yapın; gerekiyorsa hassas veri içermeyen hata kategorisi/korelasyon kimliği kaydedin. Zaman aşımında dosyanın yazılıp yazılmadığı belirsiz olabilir; otomatik ikinci yazma yapmayın.
5. Tek bir **Respond to a Power App or flow** kartı ekleyin. **Configure run after:** Hata kapsamı **is successful** veya **is skipped**. İki **Text** çıktısı tanımlayın: `status` = `resultStatus`, `filename` = `resultFilename`. Uygulama başarısızlıkta formu sıfırlamaz. Yanıt dönmezse ya da çağrı başarısız olursa uygulamanın `IfError` dalı devreye girer. Ele alınmış bir hata koşusunda akışın genel durumu başarılı görünebilir; sonucu `status` ve Create file kartından ayırın.
6. CSV metnini taşıyan tetikleyici ve kartlarda desteklenen **Secure Inputs / Secure Outputs** ayarlarını kullanın; dosya gövdesinin geçmişte görünmediğini kontrol edin. **Save → Flow checker** ile doğrulayın. Yanıt şeması değişirse uygulamadaki akış başvurusunu güncelleyin. Entegrasyonu kullanıma açmadan önce istemciden gelen CSV'yi yetki, şema, UPN, tarih, boyut ve tekrar kayıt açısından akışta veya güvenilir bir doğrulama katmanında denetleyin. İstemci denetimini erişim kontrolü yerine kullanmayın.

## 10. Power Apps: çoklu çalışan seçimi ve Power Fx

![Çoklu çalışan seçimi, tarih alanları ve Power Fx](assets/10.png)

1. Canvas app oluşturun; örnek ad `HR_Data_Connector_App`. **Office 365 Users** veri bağlantısını ekleyin. Klasik Combo Box'ı `cmbEmployee` olarak adlandırın, `SelectMultiple` ve `IsSearchable` özelliklerini açın. `Items` için başlangıç örneği:

   ```powerfx
   Office365Users.SearchUserV2({searchTerm: cmbEmployee.SearchText, top: 25}).value
   ```

   `DisplayName` ile kullanıcıyı, `UserPrincipalName` ile ayırt edici bilgiyi gösterin; **Items** şemasında gerçek UPN alanını Studio'da doğrulayın. Arama, kurumun görünürlük/İK yetkilendirme kurallarının yerine geçmez. Sonuçları yetkili çalışan kapsamıyla sınırlandırın.
2. İki Date Picker ekleyin: `dpResignationDate`, `dpLastWorkingDate`. Açık etiketler kullanın; boş başlangıç isteniyorsa `DefaultDate = Blank()` ayarlayın. Kaydet düğmesi `btnSave` olsun. Sol **Power Automate → Add flow** üzerinden bölüm 9'daki akışı ekleyin. Studio'da `.Run` çağrısının bir metin parametresi aldığını ve yanıtın `status` ile `filename` alanlarını gösterdiğini kontrol edin.
3. Aşağıdaki formülü `btnSave.OnSelect` alanına ekleyin ([düzenlenebilir örnek](examples/btnSave.OnSelect.powerfx)). Formül virgüllü Power Fx söz dizimindedir; Türkçe yerel ayarda işlev ayıracı `;`, komut zinciri `;;` olabilir. Formül düzeyinde hata yönetiminin etkin olduğunu ve `IfError` dalını Studio'da doğrulayın.

```powerfx
With(
    {
        employees: cmbEmployee.SelectedItems,
        resignation: dpResignationDate.SelectedDate,
        lastWorking: dpLastWorkingDate.SelectedDate
    },
    If(
        IsEmpty(employees) || IsBlank(resignation) || IsBlank(lastWorking) ||
        lastWorking < resignation,
        Notify(
            "Çalışan seçimini ve tarih sırasını kontrol edin.",
            NotificationType.Error
        ),
        CountIf(
            employees As employee,
            IsBlank(employee.UserPrincipalName) ||
            !IsMatch(employee.UserPrincipalName, Match.Email) ||
            "," in employee.UserPrincipalName || Char(34) in employee.UserPrincipalName ||
            Char(13) in employee.UserPrincipalName || Char(10) in employee.UserPrincipalName
        ) > 0 ||
        CountRows(Distinct(employees As employee, Lower(employee.UserPrincipalName))) < CountRows(employees),
        Notify(
            "Boş, geçersiz veya yinelenen bir çalışan kimliği var.",
            NotificationType.Error
        ),
        With(
            { eol: Char(13) & Char(10) },
            With(
                {
                    csv: "UserPrincipalName,ResignationDate,LastWorkingDate" & eol &
                        Concat(
                            employees As employee,
                            employee.UserPrincipalName & "," &
                            Text(resignation, "[$-en-US]yyyy-mm-dd", "en-US") & "T00:00:00Z," &
                            Text(lastWorking, "[$-en-US]yyyy-mm-dd", "en-US") & "T00:00:00Z",
                            eol
                        )
                },
                IfError(
                    With(
                        { result: PA_HR_CreateCSV_MultiUser.Run(csv) },
                        If(
                            result.status = "created" && !IsBlank(result.filename),
                            Notify(
                                "CSV SharePoint'e yazıldı. Purview sonucunu ayrıca doğrulayın.",
                                NotificationType.Success
                            );
                            Reset(cmbEmployee);
                            Reset(dpResignationDate);
                            Reset(dpLastWorkingDate);
                            true,
                            Notify(
                                "CSV yazma başarısı doğrulanamadı. Tekrar denemeden önce akışı kontrol edin.",
                                NotificationType.Error
                            );
                            false
                        )
                    ),
                    Notify(
                        "Akıştan yanıt alınamadı. Tekrar denemeden önce dosya ve akış geçmişini kontrol edin.",
                        NotificationType.Error
                    );
                    false
                )
            )
        )
    )
)
```

`SelectedItems` tüm seçimleri içerir; tek kayıt döndüren `Selected` kullanılmaz. `Concat` her kullanıcı için ayrı satır üretir; bu örnekte seçilenlere aynı tarihler uygulanır. `Match.Email` muhafazakâr bir istemci denetimidir, Entra eşleşmesi veya yetki kanıtı değildir; kurumunuzun geçerli UPN biçimini doğrulayın. Virgül, tırnak ve satır sonları burada kaçışlanmak yerine reddedilir. Akıştaki doğrulama ve `LastWorkingDate` sınırı ayrıca uygulanmalıdır. Uygulama sadece `created` ve dolu `filename` ile formu sıfırlar; bu durum yalnız SharePoint yazmasını ifade eder. Eşzamanlı yeniden tıklamaları engellemek için gerekirse çağrı sırasında düğmeyi devre dışı bırakın; gerçek mükerrer işleme kontrolünü akışta yapın.

**Kaydetme ve yayımlama:** Kendi onaylı ortamınızda **Save → App checker → Publish this version** ile yayımlayın. Yayımlamak tek başına kullanıcıya erişim vermez.

## 11. Kullanıcı paylaşımı ve run-only yetkileri

![Canvas uygulaması ve run-only erişiminin ayrılması](assets/11.png)

1. **Power Apps → Apps → ilgili uygulama → Share**: yalnız onaylı İK kullanıcı/gruplarını **User** olarak ekleyin, **Co-owner** yapmayın.
2. **Power Automate → My flows → Flow 1 → Details → Run-only users → Edit**: belirlenen kullanıcı veya gruplara yalnız çalıştırma hakkı verin. SharePoint bağlantısı için **Use this connection** kullanılıyorsa onaylı bağlantı sınırlı alana yazabilmeli; **Provided by run-only user** seçilirse kullanıcı kendi bağlantısını ve gerekli SharePoint erişimini sağlamalıdır. Yönetici hesabının geniş bağlantısını paylaşmayın.
3. Office 365 Users bağlantısı için ilk açılışta kullanıcı onayı gerekebilir. Onay kapsamını ve uygulamadaki arama yetkisini kontrol edin. Flow 2 dosya tetikleyicilidir; uygulama kullanıcısına Flow 2 sahipliği, kasa erişimi veya Purview yönetici yetkisi verilmez.
4. Uygulamayı yetkili bir test kullanıcısının oturumunda sınayın. Yetkisiz kullanıcıyla erişim ve gönderim kısıtlarını ayrıca doğrulayın; yalnız uygulama sahibinin koşusuyla yetinmeyin.

## 12. Uçtan uca test ve doğrulama

![Uygulama, SharePoint, Purview ve IRM doğrulama noktaları](assets/12.png)

Gerçek çalışanlar için sahte ayrılış olayı göndermeyin. Ayrı, onaylı bir test ortamı ve o ortamdaki sentetik test hesaplarıyla başlayın; CSV yer tutucuları çalıştırılabilir veri değildir.

| Kontrol noktası | Ne doğrulanır? |
| --- | --- |
| Power Apps | Çoklu seçimde başlık ve seçilen çalışan sayısı kadar satır oluşur; eksik seçim, mükerrer UPN ve ters tarih reddedilir. |
| Flow 1 ve SharePoint | `status = created` ve dolu `filename` ile `Incoming`'deki özgün dosya eşleşir. Yazma engelinde form sıfırlanmaz, hassas veri günlükte görünmez. |
| Flow 2 | `Incoming` altındaki doğrudan `.csv` işlenir; klasör, alt klasördeki dosya ve farklı uzantı gönderilmez. İzinli geçmişte dosya okuma, token ve yükleme durumları ayrıdır. |
| Purview | **Settings → Data connectors → My connectors → connector → Progress → Download log** yolunda kayıt işleme sonucu, beklenen satırlarla karşılaştırılır. Atlanan satırlar varsa şema, UPN ve tarih eşlemesini inceleyin. |
| IRM | Gerekliyse politika kapsamı, sinyaller ve uyarı koşulları ayrı onaylı senaryoda incelenir. Uyarı çıkmaması tek başına CSV içeri alım hatası değildir. |

Olumsuz senaryoları da planlayın: hatalı CSV başlığı, yetkisiz kullanıcı, kasa erişim hatası ve sonucu belirsiz zaman aşımı. Yeniden gönderimden önce dosya ve Purview durumunu karşılaştırın. Test kanıtı saklanacaksa yalnız yetkili depoda ve kişisel verilerden arındırılmış olarak tutun.

## 13. Sık karşılaşılan hatalar

![Belirti, neden ve düzeltme rehberi](assets/13.png)

| Belirti | Önce ne kontrol edilir? |
| --- | --- |
| Çoklu seçimde tek satır var | `SelectedItems` ve `Concat` kullanıldığını kontrol edin. |
| Compose giriş boş / hatalı | `CSVContent` dinamik içeriği **Inputs** alanına bağlı mı? İki **Outputs** kartı karışmış mı? |
| `.Run` argümanı veya sonuç alanı bulunmuyor | Flow 1 tek Text giriş almalı; yanıt `status` ile `filename` içermeli. Akış başvurusunu uygulamada yenileyin. |
| CSV yazıldı ama Flow 2 koşusu yok | Akış açık mı? Site, kitaplık ve klasör aynı mı? Tetikleyici filtresi yeni dosyayı dışlıyor mu? |
| Get file content hata veriyor | Aynı site, tetikleyicinin **Identifier** alanı, okuma yetkisi ve eski OneDrive başvurularını kontrol edin. |
| Token isteği `invalid_client`/`invalid_resource` veriyor | Yanlış tenant/app, süresi bitmiş secret, **Value** yerine Secret ID veya v1 `resource` / v2 `scope` uyumsuzluğunu ayırın. Geniş Graph izni ekleyerek çözmeye çalışmayın. |
| Upload isteği reddediliyor | URI, Job ID, token hedefi, dosya içerik türü ve mevcut gövde eşlemesini kontrol edin. Multipart ise boundary ve gerçek baytları doğrulayın. |
| Yükleme HTTP düzeyinde başarılı, satır kabulü görünmüyor | Purview günlüğünü ve eşleştirmeyi kontrol edin; zaman aşımında veya gecikmede hemen tekrar göndermeyin. |
| Uygulama açılıyor ama gönderemiyor | User ve run-only erişimini, bağlantının kime ait olduğunu ve geçerli lisans koşullarını kontrol edin. |
| Tarih Excel'de kırpılmış görünüyor | Dosyayı düz metin olarak açıp ayıracı ve tam ISO 8601 değerini kontrol edin. |

## 14. İşletim, güvenlik ve sınırlamalar

![İşletim, erişim güvenliği ve tekrar işleme kontrolleri](assets/14.png)

- **Veri yaşam döngüsü:** KVKK ve kurum sınıflandırmasına göre kitaplık, günlük, akış geçmişi ve connector verisinin erişimini ve saklama süresini belirleyin. Depoya yalnız yer tutuculu örnekleri ekleyin.
- **Yetki ve secret rotasyonu:** Bağlantı ile akış sahiplerini sınırlayın; güvenli girdi/çıktı ayarlarını yeniden kontrol edin. Secret süresi dolmadan yenileyip çalıştığını sınayın, ardından eskisini iptal edin.
- **Tekrar işleme:** Dosya adına eklenen GUID yalnız dosya adını benzersiz kılar. Kalıcı bir işleme kaydında dosya ve gerekiyorsa iş olayı anahtarıyla tekrarları denetleyin. Zaman aşımında kayıt sonucunu araştırmadan yeniden yüklemeyin.
- **Durum ve karantina:** SharePoint yazması, HTTP sonucu, Purview kabulü ve IRM değerlendirmesi için ayrı durumlar izleyin. `Processed`/`Failed` hareketi yerleşik değildir; gerekirse ayrı kurallar ve dar yetkilerle tasarlayın. HTTP başarısını tek başına `Processed` ölçütü yapmayın.
- **Üretime hazırlık:** İstemci verisini güvenilir katmanda doğrulayın. Alarm kapsamı, lisanslar, olay müdahalesi ve görev sahipleri onaylanmadan gerçek İK verisi kullanmayın. Bu rehber hazır çalışan bir akış tanımı veya üretim işletim garantisi değildir.

## 15. Kaynaklar

![Microsoft Learn, GitHub şablonu ve kaynak kod başvuruları](assets/15.png)

- Microsoft Learn — [Set up a connector to import HR data](https://learn.microsoft.com/en-us/purview/import-hr-data): CSV, connector, **Adım 5** izleme ve **Adım 7** OneDrive şablon kurulumu. SharePoint kartları bu rehberin uyarlamasıdır.
- Microsoft GitHub — [ImportHRDataforIRM.zip](https://github.com/microsoft/m365-compliance-connector-sample-scripts/blob/main/ImportHRDataforIRM.zip) ve [örnekler deposu](https://github.com/microsoft/m365-compliance-connector-sample-scripts): resmî paketin konumu. İç eylem/kart ayrıntıları burada doğrulanmadı.
- Microsoft GitHub — [`sample_script.ps1` kaynak kodu](https://raw.githubusercontent.com/microsoft/m365-compliance-connector-sample-scripts/main/sample_script.ps1): token ve multipart yükleme sözleşmesi için ayrı PowerShell referansı; kaynak okundu, betik çalıştırılmadı.
- Microsoft Learn — [Entra uygulama kaydı](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app), [uygulama kimlik bilgileri](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials) ve [SharePoint bağlayıcısı](https://learn.microsoft.com/en-us/connectors/sharepointonline/).
- Microsoft Learn — [IRM yapılandırması](https://learn.microsoft.com/en-us/purview/insider-risk-management-configure), [canvas uygulamasını paylaşma](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/share-app) ve [uygulama kaynaklarını paylaşma](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/share-app-resources).
- GitHub Docs — [Depoya dosya ekleme](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository?platform=windows).

GitHub'da yayımlamayı planlıyorsanız [GitHub'a yükleme yönergesini](GITHUB_YUKLEME.md) izleyin.
