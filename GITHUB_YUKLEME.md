# GitHub'a yükleme: Windows, macOS veya Linux

Bu yönerge [Türkçe teknik rehberi](README.md), görselleri ve yer tutuculu örnekleri bir GitHub deposuna eklemek içindir. Bu çalışma kapsamında yükleme yapılmadı. Buradaki dosyalar bir Power Apps uygulaması, akış paketi veya platform dışa aktarımı değildir.

## 1. Klasörü kontrol edin

Depo köküne gelecek içerik:

```text
hr-revision/
├── README.md
├── GITHUB_YUKLEME.md
├── .gitignore
├── assets/
│   ├── hr-data-connector-kapak.png
│   ├── 01.png … 15.png
│   ├── 08-input.png
│   ├── 08-list.png
│   ├── 08-auth.png
│   └── 09-designer.png
└── examples/
    ├── btnSave.OnSelect.powerfx
    └── sample-resignation.csv
```

`01.png … 15.png`, her bölüm için birer dosyayı ifade eder. Markdown görsel yollarını ve büyük/küçük harfleri kontrol edin. Klasörün tamamını bir arşiv olarak değil, **içeriğini** depo köküne ekleyin. CSV'ye canlı UPN veya testte kullanılan veriyi yazmayın. Görsellerde ortam bilgisi, gerçek kullanıcı verisi, tarayıcı adresi veya akış girdi/çıktıları bulunmadığını kontrol edin. Depo görünürlüğü ve lisans kararını kurumunuzla verin; bu dosyalar otomatik bir açık kaynak lisansı vermez.

## 2A. GitHub web arayüzü

1. GitHub'da oturum açın. Sağ üstte **+ → New repository** seçin. Örnek ad: `purview-hr-data-connector-powerapps`.
2. İlk güvenlik incelemesi için **Private** seçin. Kendi dosyalarınızı kullanacağınız için oluştururken README, `.gitignore` ve lisans gibi başlangıç dosyaları eklemeyin. **Create repository** seçin.
3. Boş depoda **uploading an existing file** bağlantısını ya da **Add file → Upload files** seçeneğini açın. `README.md`, `GITHUB_YUKLEME.md`, `.gitignore`, `assets/` ve `examples/` öğelerini klasör yapısı korunacak biçimde ekleyin. Tarayıcı alt klasörleri veya `.gitignore` gibi gizli dosyaları eklemiyorsa komut satırı yöntemini kullanın. PNG'yi metin dosyası olarak oluşturmayın.
4. Dosya listesini inceleyin. Örnek commit mesajı: `docs: add Turkish HR Data Connector guide`. **Commit changes** seçin. Var olan bir depoya ekliyorsanız varsayılan dalı doğrudan değiştirmek yerine yeni dal açıp pull request kullanabilirsiniz.
5. Depo ana sayfasında README'yi, kapak ve bölüm görsellerini, Mermaid şemasını ve örnek bağlantılarını açın. Daha geniş görünürlüğe geçmeden önce gizlilik denetimini tekrarlayın.

GitHub Docs: [Tarayıcıdan depoya dosya ekleme](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository?platform=windows).

## 2B. Git komut satırı

Git'i kurup hesabınız için güvenli HTTPS veya SSH kimlik doğrulamasını yapılandırın. Komutları yalnız bu dosyaların bulunduğu **yeni yerel depo** için çalıştırın. Var olan depoda yeni `git init` veya dal adı değişikliği yapmayın.

```bash
cd hr-revision
git init -b main
git add -- README.md GITHUB_YUKLEME.md .gitignore "assets/0[1-9].png" "assets/1[0-5].png" assets/hr-data-connector-kapak.png assets/08-input.png assets/08-list.png assets/08-auth.png assets/09-designer.png examples/btnSave.OnSelect.powerfx examples/sample-resignation.csv
git status --short
git diff --cached --stat
git diff --cached -- README.md GITHUB_YUKLEME.md .gitignore examples/
```

Beklenmeyen dosyaları sahnelemeden çıkarın; bölüm görsellerinin yalnız `01.png`–`15.png` olduğunu kontrol edin. Ardından GitHub'da boş depoyu oluşturun. `GITHUB_SAHIBI` ve `DEPO_ADI` alanlarını depo ekranından aldığınız bilgilerle değiştirin:

```bash
git commit -m "docs: add Turkish HR Data Connector guide"
git remote add origin https://github.com/GITHUB_SAHIBI/DEPO_ADI.git
git push -u origin main
```

`origin` zaten varsa `git remote -v` ile doğrulayın; emin olmadan hedefi değiştirmeyin. HTTPS'te güvenli kimlik bilgisi yöneticisi/tarayıcı veya onaylı SSH yöntemi kullanın; token'ı URL'ye, komuta veya depoya yapıştırmayın.

## 3. Son kontrol

- README'nin içindekilerindeki 15 bölüm, kapak ve tüm görseller açılıyor mu?
- `examples/sample-resignation.csv` yalnız yer tutucular içeriyor mu? Power Fx dosyası README'deki formülle aynı mı?
- Gerçek İK dosyaları, UPN, tenant/site bilgisi, App/Job ID, secret, token, günlük veya özgün yönetim ekranı yanlışlıkla eklenmiş mi?
- Rehber dosya yazmayı, Purview kabulünü ve IRM uyarısını ayrı sonuçlar olarak açıklıyor mu?

`.gitignore` izlenmekte olan dosyaları ve GitHub web yüklemelerini engellemez. Bir kimlik bilgisi yanlışlıkla commit edildiyse derhal iptal edin veya yenileyin ve kurumunuzun olay müdahalesi/geçmiş temizliği prosedürünü izleyin. Dosyayı silmek tek başına yeterli değildir.
