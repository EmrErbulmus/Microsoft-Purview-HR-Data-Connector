# Microsoft Purview HR Data Connector: Power Apps ve Power Automate ile Uçtan Uca Çalışan Ayrılışı Entegrasyonu

![HR Data Connector uçtan uca mimari kapak görseli](assets/hr-data-connector-kapak.png)

> **Teknik makale / uygulama rehberi** · Dil: Türkçe · Senaryo: *Employee resignation* · Son doğrulanmış laboratuvar aktarımı: **9 Aralık 2026**  
> **Önemli:** Bu depo, gerçek uygulama ya da çalıştırılabilir Power Platform Solution export'u değil, adım adım uygulanabilir bir **teknik dokümantasyon ve örnekler paketidir**. GitHub'a gerçek İK verisi, secret, erişim belirteci veya tenant'a özgü export yüklemeyin.

## İçindekiler

1. [Amaç, kapsam ve sonuç](#1-amaç-kapsam-ve-sonuç)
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
12. [Uçtan uca test ve kanıtlar](#12-uçtan-uca-test-ve-kanıtlar)
13. [Sık karşılaşılan hatalar](#13-sık-karşılaşılan-hatalar)
14. [Müşteri tenant'ına taşıma / ALM](#14-müşteri-tenantına-taşıma--alm)
15. [Üretim güvenliği, işletim ve sınırlamalar](#15-üretim-güvenliği-işletim-ve-sınırlamalar)
16. [Kaynaklar](#16-kaynaklar)

## 1. Amaç, kapsam ve sonuç

İnsan kaynakları ekibinin çalışan ayrılışı olaylarını tek tek CSV hazırlamadan Microsoft Purview **Insider Risk Management (IRM)** kullanımına uygun biçimde iletebilmesini hedefledik. Kullanıcı, bir Power Apps canvas uygulamasında **birden çok çalışanı** seçiyor, istifa bildirimi tarihini ve son çalışma tarihini giriyor; arka planda iki Power Automate akışı çalışıyor.

**Laboratuvarda doğrulanan çıktı:** 9 Aralık 2026 tarihinde Purview HR Connector yönetim günlüğünde bir çoklu kullanıcı denemesi için `Import status: Succeeded`, `Records saved: 4`, `Records skipped: 0` görüldü; tamamlanma zamanı **07:23:36 UTC** idi. Bu, dört CSV kaydının connector tarafından kabul edildiğini gösterir. **Bir IRM alarmının üretildiğini veya ayrı kullanıcı hesabından uçtan uca üretim kullanımının kanıtlandığını göstermez.** Test ekranlarında lisans uygunluğu uyarısı da görülmüştür; müşteri ortamında lisans ayrıca kontrol edilmelidir.

Yapının son sürümünde:

| Bileşen | Görev | Örnek ad |
| --- | --- | --- |
| Power Apps Canvas App | Kullanıcı ve tarihleri toplar; CSV metnini üretir | `HR_Data_Connector_App` |
| Flow 1 | CSV metnini alıp SharePoint'e yazar | `PA_HR_CreateCSV_MultiUser` |
| SharePoint | Incoming klasöründe geçici CSV dosyası tutar | `IRM_HR_DataConnector_Files/Incoming` |
| Flow 2 | Yeni dosyayı okuyup kimlik doğrular ve gönderir | `PA_HR_UploadToPurview` |
| Purview HR Data Connector | Resignation alan eşlemesi ve içeri alım | `HR_Employee_Resignation` |
| IRM | İlgili politikalar ve sinyallerle risk değerlendirmesi | Müşteri ortamında ayrıca yapılandırılır |

> **Gerçek kurulum ayrıntısı:** Laboratuvar ekranlarında SharePoint *Folder Path* zaman zaman `/IRM_HR_DataConnector/Incoming`, belge kitaplığı ise `IRM_HR_DataConnector_Files` biçiminde yer almıştır. Bu değerler aynı kaynak anlamına gelmeyebilir. Kendi ortamınızda **Site Address + Library Name + Folder Path** üçlüsünü arayüzden doğrulayın; bu belgeye bakıp yol tahmin etmeyin.

## 2. Mimari ve veri akışı

```mermaid
flowchart TD
 A[Yetkili İK kullanıcısı] --> B[Power Apps: çoklu çalışan + tarihler]
 B -- "CSVContent (tek metin, N veri satırı)" --> C[Flow 1: PA_HR_CreateCSV_MultiUser]
 C -- "Create file" --> D[(SharePoint: Incoming)]
 D -- "When a file is created" --> E[Flow 2: PA_HR_UploadToPurview]
 E -- "OAuth 2.0 client credentials" --> F[Microsoft Entra ID]
 F -- "Access token" --> E
 E -- "CSV + token + connector Job ID" --> G[Microsoft Purview HR Data Connector]
 G --> H[Admin Logs: kayıt kabul/atlama sonucu]
 G -. "İlgili politika tanımlıysa" .-> I[Insider Risk Management]
```

**Sorumluluk ayrımı:** Power Apps hassas Purview kimlik bilgisini tutmaz; birinci flow yalnızca dosya oluşturur; ikinci flow kimlik doğrular ve yükler. SharePoint, dosya bazında hata ayıklamaya ve denetim izine yardım eder; ancak **veri sınıflandırması ve saklama politikası** gerektirir. CSV dosyasının yazılması sadece Flow 1 başarısıdır; Flow 2 ya da Purview kabulü değildir. Purview kabulü de otomatik IRM uyarısı demek değildir.

## 3. Ön koşullar ve sorumluluklar

Aşağıdaki kontroller kurulumdan **önce** tamamlanmalıdır:

- **Purview / uyumluluk yöneticisi:** Desteklenen tenant/cloud, **Data Connector Admin** yetkisi, hedef HR senaryosu, IRM politika kapsamı, lisans ve veri işleme onayını belirler.
- **Entra yöneticisi:** Uygulama kaydı, gerekli izinler ve yönetici onayını güncel Microsoft dökümantasyonu ile doğrular; kimlik bilgisi rotasyonunu tanımlar.
- **Power Platform yöneticisi:** Uygun environment, DLP politikaları, canvas app ve flow lisanslarını, HTTP/Premium connector kullanımını kontrol eder.
- **SharePoint yöneticisi:** Yetki sınırlandırılmış site/kitaplık oluşturur; kalıcılık, saklama ve erişim denetimini tanımlar.
- **İK süreç sahibi:** Gerçek istifa bildirimi verisinin doğruluğundan, kimlerin kayıt gireceğinden ve kişisel veri mevzuatından sorumludur.
- **Ağ yöneticisi:** Microsoft belgesinde belirtilen `webhook.ingestion.office.com` erişimini ve kuruluşun proxy/çıkış kısıtlarını kontrol eder.

Kurulum için [Power Apps](https://make.powerapps.com), [Power Automate](https://make.powerautomate.com), [Microsoft Purview](https://purview.microsoft.com) ve müşteri SharePoint sitesi gerekir. Ekran adları ve portal navigasyonu sürüme göre değişebilir.

**Dağıtımdan önce cevaplanacak kararlar:** Hangi çalışanlar kaydedilebilir? Veriler kaç gün tutulacak? İki kullanıcı aynı olayı gönderirse ne olacak? Başarısız dosya kim tarafından düzeltilecek? Secret kime ait ve nasıl yenilenecek? Kimler run-only kullanabilir? Bu soruların cevabı, yalnızca demo başarısına bakılarak varsayılamaz.

## 4. CSV veri modeli

Microsoft Purview'da *Employee resignation* için örnek sütunlar:

```csv
UserPrincipalName,ResignationDate,LastWorkingDate
user1@example.com,2026-12-09T00:00:00Z,2026-12-20T00:00:00Z
user2@example.com,2026-12-09T00:00:00Z,2026-12-20T00:00:00Z
```

Aynı örnek `examples/sample-resignation.csv` altında mevcuttur. Bu UPN'ler **hayalîdir**, gerçek veri değildir. Sütun adları connector oluşturulurken farklı olabilir; **CSV sütunu ↔ Purview alanı eşlemesi bire bir yapılmalıdır**. `UserPrincipalName` Entra kullanıcı kimliğidir. `ResignationDate` istifanın bildirildiği / resmi ayrılış bilgisinin tarihi, `LastWorkingDate` çalışılan son gündür; birbirlerinden farklı olabilirler. Microsoft Learn, son çalışma tarihinin yükleme anına göre **altı aydan eski veya bir yıldan ileride olmaması** gerektiğini belirtir. Tarihler ISO 8601 formatında üretilmelidir. Demo `T00:00:00Z` kullanmıştır: bu, bir yerel saat çevrimi değil **UTC gece yarısı** demektir. Saat dilimi ve tarih semantiğini İK ile teyit edin.

Dosyayı kontrol ederken:

1. UTF-8 olarak saklandığını ve sütun ayıracının virgül olduğunu kontrol edin.
2. Başlık satırı tam bir kez bulunsun, her çalışana bir veri satırı düşsün.
3. Satır sayısı ile `CountRows(cmbEmployee.SelectedItems)` eşit olsun; boş UPN / mükerrer kullanıcı / ters tarih olmasın.
4. Excel hücre genişliğinden kaynaklı kırpılmayı **bozuk CSV** ile karıştırmayın; düz metin editörüyle kontrol edin.
5. Entegrasyonunuzun CSV dosyasında tırnak/virgül/yeni satır kaçışını test edin; çalışan UPN'si için beklenmeyen karakterleri reddedin veya güvenli biçimde kaçışlayın.

## 5. SharePoint alanını hazırlama

1. SharePoint yönetiminde müşteri onaylı bir site oluşturun veya var olanı kullanın. Örnek site görünen adı: `IRM-HRDATA`.
2. Site contents → **New → Document library** ile İK veri aktarımına özel bir kitaplık oluşturun. Laboratuvar örneği: `IRM_HR_DataConnector_Files`.
3. Kitaplık içinde `Incoming` klasörünü oluşturun. Üretim için `Processed` ve `Failed` klasörlerini de **tasarlayın**; önceki testte otomatik taşıma/yönetim tamamlandığı doğrulanmamıştır.
4. İlgili akış bağlantı hesabına yalnızca gereken site/kitaplık izinlerini tanımlayın; tüm çalışanlara kitaplık erişimi vermeyin.
5. Dosya adlarını benzersiz üretin; örnek desen: `HR_Resignation_yyyyMMdd_HHmmss_GUID.csv`.
6. Kitaplıkta sürümleme, yaşam döngüsü, sınıflandırma, gizlilik ve erişim günlüklerini kurum politikasına uygun ayarlayın.

**Yapılandırma kanıtı:** Flow 1'in `Create file` adımında `Site Address` seçili siteye, `Folder Path` gerçek Incoming yoluna, `File Name` dosya adı ifadesine, `File Content` ise CSV metni çıktısına bağlanmalıdır. SharePoint'te ad/yol eşlemesini gözle doğrulayın; yalnızca örnek isimle devam etmeyin.

## 6. Microsoft Purview HR Data Connector oluşturma

1. Purview portalına Data Connector Admin yetkisine sahip hesapla girin.
2. **Settings → Data connectors** (arayüz sürümüne göre menü konumu değişebilir) bölümüne gidin; **Add connector → HR** senaryosunu açın.
3. **Employee resignation** veri türünü seçin; kuruluş için anlamlı bir connector adı kullanın. Laboratuvarda `HR_Employee_Resignation` adı kullanıldı.
4. CSV şemasının `UserPrincipalName`, `ResignationDate`, `LastWorkingDate` alanlarını ilgili veri türlerine eşleyin; örnek dosya ile eşlemeyi kontrol edin.
5. Connector oluşturulunca bu connector'a ait **Job ID** değerini alın. Job ID tenant'a/connector'a özgüdür; bu depoya yazmayın.
6. Admin Logs ekranını ve connector durumunu inceleyin; testten önce test kayıtlarının politikalar üzerindeki etkisini onaylayın.

Microsoft'un resmi HR import kılavuzu, uygulama kaydı, connector oluşturma ve örnek yükleme yöntemi için temel kaynaktır: [Set up a connector to import HR data](https://learn.microsoft.com/en-us/purview/import-hr-data). API ayrıntılarını güncel belge ve Microsoft örnek paketi üzerinden doğrulayın.

## 7. Entra ID uygulama kaydı ve kimlik doğrulama

1. Müşteri Entra yönetim merkezinde **App registrations → New registration** ile kuruluşa ait bir app registration oluşturun.
2. Müşteri politikasına göre single-tenant hesap türünü, gerekli izinleri ve admin consent adımlarını resmi HR Connector kılavuzuyla uyumlu tanımlayın.
3. **Tenant ID** ve **Application (Client) ID** değerlerini güvenli yapılandırma deposuna kaydedin.
4. Yükleme için gereken **client credential** yöntemini (örnek kurulumda client secret) tanımlayın. Secret'ın *değerini* GitHub, Power Fx veya normal environment variable içinde paylaşmayın. Uygun ise güvenli secret store / sertifika desteğini değerlendirin.
5. Flow 2'de token alma adımına tenant kimliği, client ID, credential ve **doğru resource/scope** bilgisini bağlayın. `Resource` **Tenant ID değildir**. Bu değer ve OAuth token endpoint sürümü kullanılan Microsoft şablonuyla eşleşmelidir.
6. Kimlik bilgisi için sahibi, sona erme tarihi, yenileme süreci ve olağanüstü erişim prosedürü belirleyin.

Laboratuvar şablonunda OAuth 2.0 **client credentials** kullanılıyordu. Tasarım örneği (çalışan bir istek değil, bilinçli olarak placeholder bırakılmıştır):

```http
POST https://login.microsoftonline.com/{TENANT_ID}/oauth2/token
Content-Type: application/x-www-form-urlencoded

client_id={CLIENT_ID}&client_secret={SECRET_FROM_SECURE_STORE}&grant_type=client_credentials&resource={VERIFIED_RESOURCE}
```

Modern v2.0 token endpoint'leri `scope` kullanır; eski `resource` tabanlı şablonun parametrelerini v2.0 ile **karıştırmayın**. Entegrasyonda kullanılan sürümü ve izinleri müşteri ortamında belgeleyin.

## 8. Power Automate Flow 2: SharePoint → Purview

Flow 2 arka uç entegrasyonunu gerçekleştirir. Laboratuvar, Microsoft örnek paketindeki HR import yaklaşımını SharePoint'e uyarladı. [Microsoft örnek script/flow kaynakları](https://github.com/microsoft/m365-compliance-connector-sample-scripts) ile en güncel resmi yönergeyi karşılaştırın; örnekleri kendi bağlantı ve veri yollarınıza uyarlamadan üretimde çalıştırmayın.

**8.1 Hazırlık:** Power Automate → **My flows** bölümünde örnek paketten içeri aktarılmış ya da yeni oluşturulmuş akışı açın; `PA_HR_UploadToPurview` olarak adlandırın. Paket import seçenekleri arayüz sürümüne göre değişebilir. Kopyalandığı ortamın OneDrive tetikleyicisini kullanmayın; giriş SharePoint olmalıdır.

**8.2 Tetikleyici:** `SharePoint → When a file is created (properties only)` seçin. `Site Address`, `Library Name` ve `Folder` alanlarını gerçek `Incoming` konumuna ayarlayın. Sadece `.csv` dosyalarını işlemek için uzantı ve klasör kontrolleri ekleyin; alt klasörlerde yeniden tetikleme/döngü riskini test edin.

**8.3 Dosya içeriği:** `SharePoint → Get file content` ekleyin. `File Identifier` = tetikleyicinin `Identifier` alanı. Tetikleyici **özellikleri** dosya gövdesi değildir; gövdeyi bu aksiyondan alın.

**8.4 Ortam parametreleri:** Tenant ID, App ID, Job ID, doğrulanmış ingestion URI ve resource/scope değerini müşteri ortamının güvenli yapılandırmasından alın. Secret'ı Secure Inputs/Outputs etkin bir adımda güvenli kaynaktan eriştirin; tasarım ekranında açık bırakmayın.

**8.5 Token alma:** `HTTP → Get Access Token` aksiyonunda Microsoft şablonunun token endpoint, form-urlencoded gövde ve OAuth sürümünü kullanın. HTTP yanıtından `access_token` alanını ayrıştırmak için `Parse JSON` kullanın. Yanıtta hata durumlarını ele alın (401, invalid_client, invalid_resource vb.).

**8.6 Dosya yükleme:** `HTTP → Upload CSV Data` aksiyonunda doğrulanmış ingestion URI'ye istek gönderin. Laboratuvar notlarında `https://webhook.ingestion.office.com/api/signals` adresi ve `jobId` query değeri yer aldı; **endpoint'in güncel ve ortam için desteklenen tam sözleşmesini Microsoft dokümanıyla doğrulamadan bu satırı hazır reçete gibi kullanmayın**. `Authorization: Bearer <access_token>` başlığını kullanın. Dosya yükleme için Power Automate'in **multipart/form-data** biçimindeki `$multipart` yapısını, `Content-Disposition: form-data; name="file"; filename="...csv"` ve `Get file content` dosya gövdesi ile oluşturun. `Content-Type` boundary üretimini platformun yönetip yönetmediğini test edin; elle uygunsuz boundary yazmayın.

Sadece biçimi gösteren **şematik** istek:

```text
HTTP POST {VERIFIED_INGESTION_URI}?jobId={CONNECTOR_JOB_ID}
Authorization: Bearer {ACCESS_TOKEN}
Body: multipart/form-data
  file.filename = {SHAREPOINT_FILE_NAME}
  file.content  = {GET_FILE_CONTENT_OUTPUT}
```

**8.7 Koruma:** `Get Access Token`, `Parse JSON`, `Upload CSV Data` ve secret okuma adımlarında **Secure Inputs / Secure Outputs** ayarlarını gözden geçirin. HTTP/Premium kullanımı için geçerli lisans şartını kontrol edin. Akışın owner ve co-owner erişimini sınırlandırın; güvenli geçmiş seçeneklerinin tasarım iznini gizlemediğini unutmayın.

**8.8 Test ve durum işleme:** Test dosyasını yazın. Flow 2 Run history'de tetikleyiciden yüklemeye kadar tüm adımları kontrol edin. Bir HTTP `2xx` yanıtı ile Purview **Admin Logs içeri alımının** tamamlanması ayrı olaylardır. Hata için yeniden deneme, mükerrer aktarım koruması, başarısız dosya karantinası ve loglama eklemek üretim sertleştirmesidir; laboratuvarda tümü uygulanmış sayılmamalıdır.

## 9. Power Automate Flow 1: Power Apps → SharePoint

Bu akışın tek görevi Power Apps'ten aldığı **tam CSV metnini** bir dosyaya yazmak ve dosya adını dönmektir. Son sürüm adı `PA_HR_CreateCSV_MultiUser`.

1. Power Automate'te **Create → Instant cloud flow** oluşturun; tetikleyici **When Power Apps calls a flow (V2)**.
2. Tetikleyici girişlerinde **tek bir Text parametresi** tanımlayın: `CSVContent`. Eski tek kullanıcılı `UserPrincipalName`, `ResignationDate`, `LastWorkingDate` ayrı girişleri burada bulunmasın. Tasarımcının otomatik `Text` etiketiyle gösterdiği dinamik içeriği doğru parametreye bağlayın.
3. **Data Operations → Compose** ekleyip adını `Compose CSVContent` yapın. `Inputs` = tetikleyicideki `CSVContent` **dinamik içeriği**. Eski `concat(...)` formülünü kaldırın.
4. İkinci Compose: `Compose FileName` içinde örnek ifade:

   ```text
   concat('HR_Resignation_',formatDateTime(utcNow(),'yyyyMMdd_HHmmss'),'_',guid(),'.csv')
   ```

5. **SharePoint → Create file:** `Site Address` = müşteri sitesi; `Folder Path` = doğrulanmış Incoming yolu; `File Name` = **Compose FileName → Outputs**; `File Content` = **Compose CSVContent → Outputs**.
6. **Respond to a Power App or flow:** çıktı tipi `Text`, çıktı adı `filename`, değeri **Compose FileName → Outputs**.
7. **Save** ve **Flow checker** ile doğrulayın; ilk testte SharePoint'te gerçek `.csv` dosyası oluştuğunu kontrol edin. Dosya adı ve gövdesi için tasarımcıdaki iki benzer `Outputs` etiketini karıştırmayın.

```text
When Power Apps calls a flow (V2): CSVContent
  → Compose CSVContent
  → Compose FileName
  → SharePoint: Create file
  → Respond to a Power App or flow: filename
```

Eski `PA_HR_CreateCSV` (tek kullanıcılı) akışının uygulama formülünde artık kullanılmadığı doğrulandı. Bir süre **disabled yedek** olarak tutup bağımlılık kontrollerinden sonra yaşam döngüsü politikasıyla kaldırın; yanlışlıkla çalışan akışı silmeyin.

## 10. Power Apps: çoklu çalışan seçimi ve Power Fx

**10.1 Arayüz:** Canvas app oluşturun. Örneğin `HR_Data_Connector_App`. Office 365 Users bağlantısıyla çalışan arama alanı oluşturun; Combo Box adı `cmbEmployee`, çoklu seçim ayarı (`SelectMultiple`) **true** olsun. Veriyi `Office365Users.SearchUserV2` üzerinden arama kutusuna bağlamak için dönüş şemasını ve tenant erişimini Power Apps tasarımcısında test edin. `UserPrincipalName` alanının gerçekten kayıtlarda dolu olduğunu doğrulayın. İki Date Picker: `dpResignationDate`, `dpLastWorkingDate`; kaydet düğmesi: `btnSave`.

**10.2 Flow bağlantısı:** Sol Power Automate panelinden **Add flow** ile `PA_HR_CreateCSV_MultiUser` ekleyin. Eski tek kullanıcılı flow bağlıysa formül referanslarını kontrol etmeden kaldırmayın.

**10.3 btnSave.OnSelect:** Aşağıdaki Power Fx formülü demo yapılandırmasındaki mantığı yansıtır; düzenlenebilir metin `examples/btnSave.OnSelect.powerfx` dosyasındadır. Power Fx yerel ayarında işlev argümanı `,` yerine `;`, ifade ayıracı `;` yerine `;;` gerektirebilir; uygulamanızda **App checker** ile doğrulayın.

```powerfx
If(
    CountRows(cmbEmployee.SelectedItems) = 0 ||
    IsBlank(dpResignationDate.SelectedDate) ||
    IsBlank(dpLastWorkingDate.SelectedDate) ||
    dpLastWorkingDate.SelectedDate < dpResignationDate.SelectedDate,

    Notify(
        "Lütfen çalışan seçimini ve tarih bilgilerini kontrol ediniz.",
        NotificationType.Error
    ),

    Set(
        varCSVContent,
        "UserPrincipalName,ResignationDate,LastWorkingDate" &
        Char(13) & Char(10) &
        Concat(
            cmbEmployee.SelectedItems,
            UserPrincipalName & "," &
            Text(dpResignationDate.SelectedDate, "yyyy-mm-dd") & "T00:00:00Z," &
            Text(dpLastWorkingDate.SelectedDate, "yyyy-mm-dd") & "T00:00:00Z",
            Char(13) & Char(10)
        )
    );

    IfError(
        Set(varResult, PA_HR_CreateCSV_MultiUser.Run(varCSVContent)),
        Notify("CSV oluşturulurken hata oluştu.", NotificationType.Error),
        Notify(
            "CSV SharePoint'e gönderildi. Purview import sonucunu ayrıca kontrol edin.",
            NotificationType.Success
        );
        Reset(cmbEmployee);
        Reset(dpResignationDate);
        Reset(dpLastWorkingDate)
    )
)
```

**Neden `SelectedItems`?** `cmbEmployee.Selected` ilk/tek seçili kaydı alır ve çoklu seçimin diğer kullanıcılarını kaybettirir. `SelectedItems` bir tablodur; `Concat` her çalışan için ayrı CSV satırı üretir. `CountRows` boş seçim denetimi yapar. Bütün seçili çalışanlara **aynı** istifa ve son çalışma tarihleri uygulanır; çalışan başına tarih gerekiyorsa veri modelini genişletin.

**Güvenlik / iş kuralları:** Bu örnek demo kodu sadece temel tarihi ve boş seçimi kontrol eder. Üretimde UPN doğrulaması, benzersiz kayıt kontrolü, CSV escaping, son çalışma tarihi sınırı, alan uzunluğu, sunucu tarafında yetkilendirme ve kayıt onayı ekleyin. Kullanıcıdan gelen CSV içeriğine **güvenmeyin**; Flow 1 veya ayrık doğrulama katmanında denetim gerçekleştirin. UI'da bildirilen başarı yalnızca **Flow 1 dönüşünü** gösterir, Purview kabulünü değil.

**10.4 Yayımlama:** **Save → App checker → Publish this version**. Publish ile uygulamanın güncel sürümü kullanılabilir hâle gelir; otomatik olarak herkese paylaşılmış sayılmaz.

## 11. Kullanıcı paylaşımı ve run-only yetkileri

1. Power Apps → **Apps** → uygulama → **Share**: yetkili İK personelini seçin; rol **User**, **Co-owner değil**. Bu kişi uygulamayı kullanabilir ama tasarımı düzenleyemez.
2. Power Automate → `PA_HR_CreateCSV_MultiUser` → **Details / Run-only users**: ilgili kişiye çalıştırma yetkisi verin. Kullanılan SharePoint bağlantısının **Use this connection** (onaylı servis/işletim hesabı) mı, **Provided by run-only user** mı olacağını risk değerlendirmesine göre seçin. Birinci seçenek için akış izinlerini ve bağlantı sahibinin yetkilerini sıkı denetleyin; son kullanıcıya SharePoint klasörü açmayı varsayılan yapmayın.
3. Office 365 Users ve diğer app bağlantılarında ilk açılış onayı istenebilir. Kullanıcının görmesi gereken izinleri doğrulayıp onaylatın; bu izin ekranı otomatik olarak Purview yönetici hakkı vermez.
4. Kullanıcı hesabıyla uygulamayı açıp **test kimlikleriyle** Flow 1 ve Flow 2 zincirini doğrulayın; yönetici ekranındaki başarılı test son kullanıcı deneyiminin kanıtı sayılmaz.
5. App bağlantılarında ve Flow Owners/Run-only users alanlarında **gereksiz Co-owner** veya geniş grupları kaldırın. Flow 2 yüklemesi servis hesabı bağlantısıyla gerçekleştirilmelidir; her İK kullanıcısına Secret veya Purview yönetici hakkı verilmemelidir.

Laboratuvarda bir kullanıcı için run-only yetki ve SharePoint bağlantı seçimi ekranları yapılandırıldı; o kullanıcının **tam gönderim ve Purview sonucunu kendi oturumunda** doğrulayan son test kanıtı mevcut değildir.

## 12. Uçtan uca test ve kanıtlar

İdeal test sırası:

| Adım | Beklenen gözlem | Başarının anlamı |
| --- | --- | --- |
| 1. Uygulama | İki veya daha fazla test kullanıcısı seçilir | UI çoklu seçim çalışıyor |
| 2. Power Fx | CSV başlığı + seçilen kişi sayısı kadar satır | Veri dönüştürme doğru |
| 3. Flow 1 | Run history `Succeeded` | Flow 1 çalıştı |
| 4. SharePoint | Incoming'de UTF-8 `.csv` dosyası | Dosya yazıldı |
| 5. Flow 2 | Trigger, Get file content, token ve upload adımları incelenir | Yükleme süreci çalıştı |
| 6. Purview | Connector Admin Logs: `Succeeded`, `Records saved=N`, `Records skipped=0` | Connector N kaydı kabul etti |
| 7. IRM | İlgili etkin politika ve risk senaryosu ayrı test edilir | Sadece bu aşama IRM davranışını kanıtlar |

**Gerçek test kanıtı (laboratuvar):**

```text
Import completion: 2026-12-09 07:23:36 UTC
Import status:     Succeeded
Data type:         Employee resignation
Records saved:     4
Records skipped:   0
```

Çoklu seçimden önceki iki tek kayıt aktarımının da 9 Aralık 2026 tarihinde `Succeeded` olduğu görülmüştür; her birinde bir kayıt kaydedilmiş, sıfır kayıt atlanmıştır. **Üretim SLA'sı, veri yaşam döngüsü, lisans yeterliliği ve IRM alarm üretimi** bu testlerle kanıtlanmış değildir.

**Test verisi uyarısı:** Gerçek çalışanlara **sahte istifa olayı** göndermeyin. Üretim connector'ına bağlı testler gerçek politika etkileri yaratabilir. Ayrı test ortamı, sentetik kullanıcılar ve müşteri onayı kullanın.

## 13. Sık karşılaşılan hatalar

| Belirti | Olası neden | Tanı / düzeltme |
| --- | --- | --- |
| Dört kişi seçildi, CSV'de tek satır | `cmbEmployee.Selected` kullanılmış | `SelectedItems` + `Concat` ile her kayıt için satır üretin. |
| Compose `Inputs is required` | Dinamik içerik eklenmemiş | `CSVContent` alanını seçip **Add** ile Inputs'a yerleştirin. |
| Tetikleyicide iki Text parametresi | Kopya flow'un eski parametresi kalmış | Sadece bir `CSVContent` girişi bırakın; uygulama bağlantısını yenileyin. |
| Create file doğru isim ama yanlış içerik | İki `Outputs` kaynağı karışmış | Dosya adı = Compose FileName; içerik = Compose CSVContent. |
| CSV düzgün ama import yok | Flow 2 tetiklenmedi / yanlış klasör | Trigger'ın site/library/folder kapsamını ve Run history'yi kontrol edin. |
| Flow 2 dosya içeriği boş | Tetikleyici properties ile yetinilmiş | SharePoint `Get file content` ve Identifier alanını kullanın. |
| OAuth 401 / 403 | Secret, izin, tenant, resource/scope veya consent hatalı | Token çağrısının sürümünü, app izinlerini ve secret süre sonunu kontrol edin. |
| Multipart `Enter a valid JSON` | Body'nin dinamik ifadeleri veya JSON gövdesi bozuk | `$multipart` gövdesini geçerli yapı ve dinamik içeriklerle yeniden kurun. |
| Flow lisans uyarısı | HTTP Premium aksiyonları için lisans eksik | Power Automate lisans modelini tenant yöneticisiyle doğrulayın. |
| Connector'da lisans uyarısı | IRM/Purview abonelik önkoşulu karşılanmıyor olabilir | İlgili resmî lisans koşullarını teyit edin; başarılı import lisans uyumunu kanıtlamaz. |
| Kullanıcı uygulamayı açar ama gönderemez | Run-only izni / bağlantı bağlamı eksik | Kullanıcı rolünü, run-only kaydını ve bağlantı sahibini kontrol edin. |
| Excel'de tarih kırpılmış görünüyor | Sütun genişliği veya yerel CSV yorumlama | Düz metin olarak tam ISO değeri kontrol edin. |

## 14. Müşteri tenant'ına taşıma / ALM

**Bir ZIP'i içeri aktarmak tek başına tüm sistemi taşımaz.** Canvas App + iki cloud flow, **Power Platform Solution** ile taşınabilecek temel bileşenlerdir; SharePoint, Entra uygulama kaydı, secret, Purview connector ve tenant'a özgü Job ID ayrıca müşteri ortamında yapılandırılmalıdır.

1. **Kaynakta hazırlık:** [Power Apps → Solutions](https://make.powerapps.com/) → **New solution**. Örnek ad `HR_DataConnector_Solution`. Yayımcı/prefix/versiyon belirleyin. Canvas app ve iki akışı çözüm içine alın; bağımlılıkları kontrol edin.
2. **Parametreleri ayırın:** `SharePointSite`, kitaplık/klasör, tenant/app/Job ID, ingestion URI gibi ortam bağımlı değerleri uygun **environment variable** ve **connection reference** üzerinden yönetin. Secret değerleri düz metin environment variable olmamalıdır.
3. **Kaynakta test:** Çözüm içindeki Flow 1/Flow 2 bağlantılarını, çağrılan `.Run` eylemini, SharePoint dosya yolunu ve App checker'ı yeniden doğrulayın. Yedek/snapshot alın.
4. **Export:** Solutions → ilgili solution → **Export**. Geliştirme için unmanaged, test/üretim dağıtımı için kuruluşun ALM standardına uygun managed paket düşünün. Bu paket **bu depoda yer almamaktadır**.
5. **Hedefte ön kurulum:** Müşteri ortamında SharePoint site/kitaplık/Incoming, Entra app registration ve güvenli credential, Purview HR connector ve hedef Job ID oluşturun.
6. **Import:** Hedef [Power Apps](https://make.powerapps.com) environment'ında Solutions → **Import solution** → paketi seçin. İstenen connection reference ve environment variable değerlerini **müşteri ortamına ait** kaynaklara bağlayın.
7. **Son doğrulama:** Flow 2 trigger klasörünü ve Purview endpoint/Job ID'yi, Flow 1'in dosya adı/gövde kaynaklarını, Canvas App `PA_HR_CreateCSV_MultiUser.Run(...)` referansını ve çevresel bağlantıları kontrol edin; akışları etkinleştirin, uygulamayı publish edin.
8. **Paylaşım:** Run-only kullanıcıları ve uygulama User izinlerini **hedefte yeniden** verin. Kullanıcılarla sentetik veri testi yapın, Purview Admin Logs sonucunu kaydedin.
9. **Canlıya geçiş / rollback:** Yetki onayı, log izleme, eski yapıların sonlandırılması ve geri dönüş planı ile ilerleyin. Kaynak tenant secret ve gerçek CSV'lerini export/paket içine koymayın.

Yol haritası ve teknik ayrıntılar için Microsoft'un [Solution concepts](https://learn.microsoft.com/en-us/power-platform/alm/solution-concepts-alm) ve [connection references / environment variables](https://learn.microsoft.com/en-us/power-platform/alm/conn-ref-env-variables-build-tools) belgelerine bakın.

## 15. Üretim güvenliği, işletim ve sınırlamalar

**Zorunlu kontroller:**

- Gerçek HR verisini KVKK/kurum veri sınıflandırma politikasına göre işleyin; test CSV'si dahi hassas olabilir. GitHub deposunda yalnızca sentetik örnek tutun.
- HTTP aksiyonlarının ve secret okuma adımlarının giriş/çıkışlarını gizleyin, akış sahipliğini sınırlandırın, credential rotasyonu ve acil iptal süreci kurun.
- Flow 1'de istemciden gelen CSV'yi yeniden doğrulayın; UPN ve tarih geçerliliğini, dosya boyutunu, satır sayısını, tekrar yüklemeyi ve kötü amaçlı veri girişlerini kontrol edin.
- Aynı dosyanın tekrar tetiklenmesini engelleyen idempotency anahtarı, hata durumunda karantina/yeniden deneme, `Processed`/`Failed` dosya hareketi, bildirim ve korelasyonlu uygulama/akış/connector loglarını tasarlayın.
- Başarılı Flow 1 mesajını **"Purview içeri alındı"** olarak göstermeyin. Purview Admin Logs'tan doğrulanmış sonuçlarla ayrı durum takibi kurun.
- Kullanıcıların hangi istifa olaylarını hangi onayla gireceğini belirleyin. Test ve üretim ortamı ayrımı uygulayın.
- IRM politikalarını, izleme kapsamını ve lisansları uyumluluk ekibiyle ayrıca onaylayın. İçeri alınan HR veri sinyali tek başına IRM politikası/alarmı oluşturmaz.

**Bu depoda bulunmayanlar:** gerçek flow definition/solution ZIP; gerçek tenant URL/Job ID; Entra secret; kişisel UPN kayıtları; yönetim ekranı görüntüleri; müşteri için doğrudan çalıştırılabilir API şablonu; otomatik `Processed`/`Failed` yönetimi. Bunların hiçbiri hazır/uygulanmış gibi sunulmuyor.

## 16. Kaynaklar

- Microsoft Learn — [Set up a connector to import HR data](https://learn.microsoft.com/en-us/purview/import-hr-data) (CSV şeması, Entra app, connector, import adımları)
- Microsoft Learn — [Insider Risk Management configuration and licensing](https://learn.microsoft.com/en-us/purview/insider-risk-management-configure)
- Microsoft Learn — [Share a canvas app with your organization](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/share-app)
- Microsoft Learn — [Share resources used by canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/share-app-resources)
- Microsoft Learn — [Power Platform solution concepts](https://learn.microsoft.com/en-us/power-platform/alm/solution-concepts-alm)
- Microsoft GitHub — [m365-compliance-connector-sample-scripts](https://github.com/microsoft/m365-compliance-connector-sample-scripts)

---

**GitHub'a yükleme yönergesi:** [GITHUB_YUKLEME.md](GITHUB_YUKLEME.md). Bu doküman toplulukla paylaşılabilir mimari ve yapılandırma anlatımıdır; Microsoft tarafından resmî olarak desteklenen yeni bir ürün/sürüm olduğu iddia edilmez. Kapak görseli, çalışma sahibi tarafından sağlanan hazırlanmış görseldir.
