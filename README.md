# Yerel LLM Asistanı

Terminalde Türkçe soru sor, bilgisayarında çalışan modelin hangi aracı seçtiğini ve cevabı hangi sonuçtan ürettiğini gör. Asistan bir soruda birden çok aracı kullanabilir ve SQLite'a kaydettiği notları sonraki oturumda bulabilir.

[Kurulum](#kurulum) · [Örnek konuşmalar](ornek_konusmalar.md) · [Hugging Face vitrini](https://huggingface.co/spaces/ssilistre/yerel-llm-asistan)

**Bir soruda iki araç.** Kayıtlı bir oturumda kullanıcı 500 doları TL'ye çevirip tutarın %18'ini ayırınca ne kadar kalacağını sordu. Asistan önce 11 Ağustos 2026 tarihli kuru aldı, sonra hesap makinesine TL tutarını gönderdi.

```text
currency_convert({"from_currency":"USD","to_currency":"TRY","amount":500})
→ 500 USD = 23863.0000 TRY
calculator({"expression":"23863 * (1 - 0.18)"})
→ 23863 * (1 - 0.18) = 19567.66
```

Bu kayıt geçmiş bir örneği gösteriyor. [Çağrı günlüğünde](ornek_konusmalar.md) iki adım arasında bir de düzeltme turu var.

Magibu Uygulamalı Yapay Zekâ Mimarisi Eğitimi kapsamında [Ödev 5.1](ODEV.md) için geliştirildi. Başlangıç noktası dersteki `ollama_asistan` örneği.

## Kurulum

Canlı sohbet terminalde çalışır. Hugging Face sayfasında kayıtlı konuşmaları, kodu ve kurulum adımlarını inceleyebilirsin.

> **Çalıştırmadan önce** modelin araçları otomatik çağırabildiğini hesaba kat. Arama, sayfa okuma, hava ve kur sorguları dış servislere gider. `run_python` üretilen kodu bilgisayarında çalıştırır. Geçici dizin, süre sınırı ve metin filtresi tam yalıtım sağlamaz. Güvenmediğin girdileri kullanma ve hassas bilgileri sohbete ekleme.

### 1. Model sunucusunu seç

**LM Studio** ile araç çağırabilen Qwen3-8B modelini yükle ve yerel sunucuyu başlat. Dersteki denemede Q4_K_M biçiminde bir GGUF modeli, Apple M5 Pro ve 24 GB RAM kullanıldı. Model seçiminde Türkçe yanıtlar ve yapılandırılmış araç çağrıları belirleyici oldu.

```bash
lms get qwen/qwen3-8b
lms server start
lms load qwen/qwen3-8b
lms ps
curl http://localhost:1234/v1/models
```

Son komutun döndürdüğü `id` değerini kontrol et. [`config.py`](config.py) varsayılan olarak `qwen3-8b` bekler. Sunucu `qwen/qwen3-8b` döndürüyorsa asistanı açacağın terminalde `export LOCAL_LLM_MODEL=qwen/qwen3-8b` çalıştır.

<details>
<summary>Ollama ile çalıştırmak için</summary>

Ollama servisi kapalıysa ayrı bir terminalde `ollama serve` çalıştır. Ardından asistanı açacağın terminalde modeli indir ve iki ayarı birlikte değiştir.

```bash
ollama pull qwen3:8b
export LOCAL_LLM_BASE_URL=http://localhost:11434/v1
export LOCAL_LLM_MODEL=qwen3:8b
```

</details>

### 2. Asistanı aç

Depo kökünde, model ayarlarını yaptığın terminalde çalıştır.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

Açılışta model, sunucu ve **9 araç** görünür. `/araclar` ile açıklamalarını listele. Ardından `23863 * (1 - 0.18) işlemini hesap makinesiyle yap` diye sor. Günlükte `calculator` çağrısını ve `19567.66` sonucunu ara. Modelin araç seçimi değişebilir.

- `/sifirla` konuşma geçmişini temizler. SQLite'a yazılan notlar kalır.
- `/cikis` oturumu kapatır.
- `python main.py "2027 yılbaşına kaç gün kaldı?"` tek soruyu yanıtlayıp çıkar.
- `python main.py --quiet` araç günlüğünü gizler. Araçlar çalışmaya devam eder.

## Hangi araç neye erişiyor?

| Araç | Görevi | Verinin işlendiği yer |
| --- | --- | --- |
| `calculator` | Sayılar ve izin verilen aritmetik işlemlerle hesap yapar | Python'un AST ayrıştırıcısı |
| `current_datetime` | Yerel saati, gün farkını veya belirli bir gün sonrasını bulur | Sistem saati |
| `save_note` ve `recall_notes` | Konu ve içerikle not ekler, önceki notları arar | Yerel SQLite dosyası |
| `run_python` | Kodu ayrı bir süreçte çalıştırır ve çıktıyı döndürür | Yerel Python yorumlayıcısı |
| `web_search` | Anahtar kelimelerle arama yapar | `ddgs` üzerinden web araması |
| `fetch_url` | HTTP veya HTTPS sayfasını indirip metni kısaltır | İstenen web sitesi |
| `get_weather` | Şehri bulur, güncel hava ve üç günlük tahmini alır | Open-Meteo |
| `currency_convert` | Tutarı güncel veya tarihli kurla çevirir | Frankfurter / ECB |

Araçlar için ayrıca API anahtarı gerekmez. [Sistem istemi](system_prompt.py) modele kalıcı bilgileri not almasını söyler. Varsayılan `memory.db` dosyası [`config.py`](config.py) ile aynı dizindedir. Aynı dosyayı kullanan oturumlar aynı notları görebilir.

## Yerel oturumdan örnekler

Aşağıdaki konuşmalar [`demo_konusmalar.py`](demo_konusmalar.py) ile alınan [kayıttan](ornek_konusmalar.md) kısaltıldı. Tarihler ve dış servislerden gelen veriler o oturuma ait.

**Tarih hesabı**

> **Kullanıcı** — Bugün ayın kaçı ve 2027 yılbaşına kaç gün kaldı?
>
> **Araç** — `current_datetime({"until_date":"2027-01-01"})`
>
> **Asistan** — 12 Ağustos 2026 Çarşamba. 2027 yılbaşı (1 Ocak 2027) için **142 gün** kaldı.

**Kod çalıştırma**

> **Kullanıcı** — 1'den 1000'e kadar olan asal sayıların toplamını hesapla.
>
> **Araç** — `run_python` bölenleri sınayan Python kodunu çalıştırdı ve `76127` döndürdü.
>
> **Asistan** — 1'den 1000'e kadar olan asal sayıların toplamı **76127**'dir.

**Araç çağrısı atlandığında**

> **Kullanıcı** — Bir ürün 1250 TL, üzerine %20 KDV eklenip 3 taksite bölünürse taksit ne kadar olur?
>
> **Asistan** — Her taksit **500 TL** olur.

Son örnekte sonuç doğru çıktı ama model hesap makinesini çağırmadı. Bir aracın çalışıp çalışmadığını denetlemek için günlüğü açık bırak.

**Web kaynaklarını kontrol etmek için** [Kayseri maddesinin](https://tr.wikipedia.org/wiki/Kayseri) adresini verip plaka kodunu sor. Günlükte `fetch_url` çağrısını ve dönen metni incele. Kayıtlı enflasyon sorusunda ise model `web_search` kullandı ve [Strateji ve Bütçe Başkanlığına](https://www.sbb.gov.tr/enflasyon/) atıf yaptı. Arama sonucuyla yanıtta belirtilen kaynağı karşılaştır.

<details>
<summary>Araç seçimi ve düzeltme turu nasıl çalışıyor?</summary>

[`tools.py`](tools.py) içindeki `@tool` kaydı hem çağrı şemalarını hem sistem istemindeki araç özetlerini besler. İstem, modelden uzun soruları arama sözcüklerine dönüştürmesini, hava ve kur için ilgili servisi seçmesini, basit tanımları doğrudan yanıtlamasını ister. Tarihi de isteme ekler.

1. [`agent.py`](agent.py) sistem iletisini ve geçmişin son 24 mesajını modele gönderir.
2. Model `tool_calls` döndürürse asistan bu mesajı geçmişe ekler. Aynı turdaki çağrıları sırayla çalıştırır, her sonucu ilgili çağrı kimliğiyle `tool` mesajı olarak geri verir. Hatalar da metin olarak döner.
3. Model yalnız metin içinde `calculator("…")` gibi bir çağrı yazarsa asistan soru başına bir kez gerçek çağrı ister. İlk örnekte hesap makinesi bu yüzden üçüncü turda çalıştı.
4. Altı tur sonunda araçları kapatıp eldeki verilerle son bir yanıt ister.

Metin denetimi yalnız belirli kalıpları yakalar. Araç adları yanıta sızabilir ve model çelişen arama sonuçları arasından yanlış kaynağı seçebilir.

</details>

<details>
<summary>Qwen3 denemesinde düşünme modu neyi değiştirdi?</summary>

LM Studio denemesinde 2.048 token sınırıyla boş yanıtlar görüldü. Bir soruda düşünme bölümü tek başına 1.247 token tuttu. `chat_template_kwargs` ile kapatma denemesi sonuç vermedi. İsteme `/no_think` eklenince tek adımlı örnekte düşünme bölümü kalktı ama zincirleme soruda model tutarı atladı.

| Kayıtlı 500 USD örneği | Düşünme kapalı | Düşünme açık |
| --- | --- | --- |
| Kur aracına giden tutar | `amount` eksik, varsayılan 1 USD | 500 USD |
| Hesap makinesi | Çağrılmadı | Çağrıldı |
| Son yanıt | 19.574,63 TL | 19.567,66 TL |

Bu gözlem üzerine düşünme açık bırakıldı ve çıktı sınırı 4.096 tokene çıkarıldı. Farklı bir model veya sunucu aynı sonucu vermeyebilir.

</details>

<details>
<summary>Ortam değişkenleri ve varsayılanlar</summary>

| Ayar | Varsayılan | Etkisi |
| --- | --- | --- |
| `LOCAL_LLM_BASE_URL` | `http://localhost:1234/v1` | OpenAI uyumlu sunucu |
| `LOCAL_LLM_MODEL` | `qwen3-8b` | Sunucudaki model kimliği |
| `LOCAL_LLM_TEMPERATURE` | `0.3` | Yanıtlardaki çeşitlilik |
| `LOCAL_LLM_MAX_TOKENS` | `4096` | Düşünme ve cevap için çıktı sınırı |
| `ENABLE_THINKING` | `1` | `0` ile isteme `/no_think` eklenir |
| `MAX_TOOL_ROUNDS` | `6` | Soru başına araç turu |
| `MAX_HISTORY_MESSAGES` | `24` | Modele gönderilen son mesaj sayısı |
| `SEARCH_MAX_RESULTS` | `5` | Arama sonucu sayısı |
| `SEARCH_REGION` | `tr-tr` | Arama bölgesi |
| `FETCH_MAX_CHARS` | `4000` | Sayfadan alınan en fazla karakter |
| `HTTP_TIMEOUT` | `15` | HTTP istekleri için saniye |
| `PYTHON_TIMEOUT` | `10` | Python alt süreci için saniye |
| `DEFAULT_CITY` | `İstanbul` | Şehir belirtilmediğinde hava tahmini |
| `MEMORY_DB` | `memory.db` | SQLite not dosyası |

</details>

## Ders vitrini

[Hugging Face Space](https://huggingface.co/spaces/ssilistre/yerel-llm-asistan) statik bir sunumdur. [`build_static.py`](build_static.py) kayıtları, belgeleri ve kodu tek HTML dosyasında toplar. [`app.py`](app.py) aynı içeriği yerelde Gradio ile sunar. Space'in [üst bilgisinde](hf_header.yaml) lisans `mit` olarak belirtilmiş.

![Yerel Asistan vitrininin genel bakış ekranında örnek konuşma, dokümantasyon, kurulum ve kaynak kod sekmeleri](hf-space-ekran.png)
