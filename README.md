# Special Project Linar

DALES hava LiDAR nokta bulutlarını sınıflandırmak, arazi analizi yapmak ve karar destek raporu üretmek için Streamlit uygulaması.

## Gereksinimler

- Windows 10/11
- Python 3.10 veya üzeri
- Git ve Git LFS

Model dosyası yaklaşık 353 MB'tır ve Git LFS ile saklanır. GitHub'dan **Download ZIP** ile indirilen klasör gerçek model yerine küçük bir LFS işaretçisi içerebilir. Modeli almak için depoyu Git ve Git LFS ile klonlayın.

## Projeyi indirme

PowerShell'de projeyi koymak istediğiniz klasöre gidin ve çalıştırın:

```powershell
git lfs install
git clone https://github.com/Onur-Vrs/Special_Project_Linar.git
cd .\Special_Project_Linar
git lfs pull
```

Modelin indirildiğini doğrulayın:

```powershell
Test-Path .\outputs\model\dales_random_forest.joblib
(Get-Item .\outputs\model\dales_random_forest.joblib).Length
```

İlk komut `True` vermeli; dosya boyutu yaklaşık `353440162` bayt olmalıdır. Dosya boyutu birkaç yüz baytsa bu gerçek model değil, LFS işaretçisidir.

## Kurulum ve çalıştırma

Proje kök klasöründeki PowerShell penceresinde çalıştırın:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install streamlit "laspy[lazrs]" numpy pandas plotly plyfile scipy scikit-learn joblib
.\.venv\Scripts\python.exe -m streamlit run .\app.py
```

Streamlit başlayınca terminalde görünen yerel adresi tarayıcıda açın. Genellikle `http://localhost:8501` olur. Sonraki çalıştırmalarda proje klasöründen şu komut yeterlidir:

```powershell
.\.venv\Scripts\python.exe -m streamlit run .\app.py
```

## Desteklenen dosyalar

Arayüzden şu nokta bulutu dosyaları yüklenebilir:

- `.las` ve `.laz`
- `.ply`
- `.txt` ve eşleşen `.labels` dosyası

TXT dosyası en az X, Y ve Z sütunlarını içermelidir. `.labels` dosyasındaki etiket sayısı nokta sayısıyla eşleşmelidir.

## Kod değişikliklerini GitHub'a gönderme

Model Git LFS ile izlenir. README ve kod değişikliklerini göndermek için:

```powershell
git add README.md app.py run_app.ps1 .gitignore .gitattributes
git commit -m "Proje dokümantasyonunu güncelle"
git push origin main
```

Modeli de güncelliyorsanız, önce Git LFS'nin kurulu ve dosyanın izlendiğinden emin olun:

```powershell
git lfs install
git lfs track "outputs/model/dales_random_forest.joblib"
git add .gitattributes
git add -f outputs/model/dales_random_forest.joblib
git lfs ls-files
git commit -m "Modeli Git LFS ile güncelle"
git push origin main
```

Model daha önce normal Git geçmişine eklenmişse `git lfs track` tek başına yeterli olmaz; eski geçmişin de LFS'ye dönüştürülmesi gerekir.
