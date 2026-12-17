# GitHub'a yükleme: Windows, macOS veya Linux için adım adım

Bu rehber, ana [teknik makale](README.md) ve sağlanan kapak görseli dahil **dokümantasyon deposunu** GitHub'da yayımlamak içindir. Power Apps uygulamasının, flow'ların veya müşteri tenant kaynaklarının gerçek export'u değildir.

## 1. Paketi aç ve kontrol et

1. `HR-Data-Connector-GitHub.zip` arşivini bilgisayarına indirip çıkar.
2. Açılan klasörde aşağıdakilerin mevcut olduğunu doğrula:

   ```text
   HR-Data-Connector-GitHub/
   ├── README.md
   ├── GITHUB_YUKLEME.md
   ├── .gitignore
   ├── assets/
   │   └── hr-data-connector-kapak.png
   └── examples/
       ├── btnSave.OnSelect.powerfx
       └── sample-resignation.csv
   ```

3. `README.md`'yi VS Code ile aç. Görselin `assets/hr-data-connector-kapak.png` yoluyla bağlandığını kontrol et.
4. Gerçek çalışan UPN'si, tenant URL'si, Application ID, Job ID, secret, erişim belirteci, SharePoint dosyaları ve yönetici ekran görüntülerinin **bu depoda bulunmadığını** kontrol et. Buradaki CSV yalnızca `example.com` kimlikleri içerir.
5. Herkese açık lisans vermek isteyip istemediğini ayrıca kararlaştır. Bu pakete otomatik olarak bir açık kaynak lisansı eklenmedi. Telif/lisans seçimini kendin yapmalısın.

## 2A. En kolay yol: GitHub web arayüzünden yükle

1. https://github.com adresine gir ve hesabınla oturum aç.
2. Sağ üst `+` → **New repository** seç.
3. Örnek **Repository name**: `purview-hr-data-connector-powerapps`.
4. **Description**: `Microsoft Purview HR Data Connector - Power Apps, Power Automate ve SharePoint ile çoklu çalışan ayrılışı entegrasyonu`.
5. Görünürlük olarak **Private** ile ön kontrol yapabilir, sonradan güvenlik incelemesi sonrası **Public** yapabilirsin. Hazır paket sentetik örnekler içerir; gene de yayımlama kararı sana/kurumuna aittir.
6. **Add a README file** seçeneğini işaretleme; paket kendi README'sini içeriyor. **Create repository** seç.
7. Depo ekranında **uploading an existing file** bağlantısı veya **Add file → Upload files** seçeneğini aç.
8. Açtığın klasörün **içindeki** `README.md`, `GITHUB_YUKLEME.md`, `.gitignore`, `assets` ve `examples` öğelerini yükle. Bazı tarayıcılarda klasör sürükle-bırak farklı davranır; eksik alt klasör varsa **Add file → Create new file** ile `assets/...` ve `examples/...` yollarını ya da aşağıdaki Git yöntemini kullan. `.gitignore` gibi gizli dosyanın eklendiğini kontrol et.
9. Commit açıklaması: `docs: add Turkish HR Data Connector end-to-end guide`. **Commit changes** seç.
10. Depo ana sayfasını yenile: `README.md` otomatik görünmeli, üstte kapak görseli açılmalı. `GITHUB_YUKLEME.md` bağlantısı ve örnek dosyaları test et.
11. **Settings → General → Danger Zone → Change repository visibility** yoluyla (gerekiyorsa) **Public** yapmadan önce gizlilik kontrolünü tekrar uygula.

## 2B. Git ile komut satırından yükle (daha kontrollü)

Ön koşul: Git kurulu, GitHub hesabın var ve HTTPS veya SSH ile git kimlik doğrulaması yapılandırılmış. HTTPS'te parola yerine Git Credential Manager / tarayıcı veya güvenli token yöntemi kullanılır; erişim token'ını komuta ya da depoya yapıştırma.

Terminalde **paketin açıldığı klasöre** gir (örnek yolunu kendine göre değiştir):

```bash
cd HR-Data-Connector-GitHub
git init
git branch -M main
git status
# Sadece beklenen dosyaları ekle:
git add README.md GITHUB_YUKLEME.md .gitignore assets/hr-data-connector-kapak.png examples/btnSave.OnSelect.powerfx examples/sample-resignation.csv
git diff --cached --stat
git diff --cached -- README.md GITHUB_YUKLEME.md examples/btnSave.OnSelect.powerfx examples/sample-resignation.csv
```

Beklenmeyen dosya veya hassas bilgi varsa **commit etmeden önce** temizle. Ardından:

```bash
git config user.name "GITHUB_GORUNEN_ADIN"
git config user.email "GITHUB_HESAP_EMAILIN"
git commit -m "docs: add HR Data Connector guide"
```

GitHub web'de **boş** bir depo oluştur (README/License/.gitignore otomatik eklememeye dikkat et); `<KULLANICI>` ve `<DEPO>` kısımlarını kendine göre değiştir:

```bash
git remote add origin https://github.com/<KULLANICI>/<DEPO>.git
git push -u origin main
```

`remote origin already exists` görürsen yeni `remote add` yapmak yerine `git remote -v` ile kontrol et ve gerektiğinde `git remote set-url origin ...` kullan. `Authentication failed` durumunda Git Credential Manager veya GitHub SSH anahtarı üzerinden giriş yap; **kişisel erişim token'ını asla URL içinde düz metin olarak paylaşma**. GitHub'da dosyaların ve görselin göründüğünü doğrula.

## 3. İyi bir GitHub sunumu için isteğe bağlı adımlar

- Depo **About** alanında kısa açıklama ve `microsoft-purview`, `power-apps`, `power-automate`, `insider-risk-management`, `sharepoint` etiketlerini ekle.
- Gerçek tenant'tan paylaşılabilecek ek görselleri önce redakte et: UPN/e-posta, müşteri/tenant/site adresleri, Job ID, GUID, client ID, token, gizli URL'ler, kullanıcı adları, gerçek İK kayıtları. Gizlenmemiş görüntü ekleme.
- Teknik değişiklik için pull request aç; `README.md` güncelle ve küçük, anlamlı commit'ler kullan.
- Daha sonra gerçek Solution export'u paylaşılacaksa bunu **ayrı güvenlik incelemesinden geçir**; connector referansları ve kişisel veriler bulunabilir. Varsayılan yaklaşım gerçek export'u **özel ve erişim kontrollü** tutmaktır.

## 4. Yüklemeden sonra son kontrol

- Depo ana sayfasında banner görünüyor mu?
- Mermaid diyagramı GitHub'da render ediliyor mu?
- `examples/sample-resignation.csv` yalnızca `example.com` veri içeriyor mu?
- Hiçbir secret, gerçek HR verisi veya tenant'a özgü dosya yanlışlıkla eklenmedi mi?
- README açıkça bunun bir belge/örnek paketi olduğunu, bir Solution export olmadığını söylüyor mu?
- Dışarıdan bir ziyaretçi bu belgeyi okuyup **Power Apps → CSV → SharePoint → Flow 2 → Purview** akışını ve bilinen sınırlamaları anlayabiliyor mu?

**Önemli:** `gitignore` yalnızca yeni ve henüz izlemeye alınmamış dosyalar için koruyucudur. Bir secret yanlışlıkla commit edildiğinde dosyayı silmek tek başına yeterli olmayabilir; **kimlik bilgisini derhal iptal/rotate et**, geçmiş temizliğini kurum politikasıyla yürüt.
