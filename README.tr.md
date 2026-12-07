# CLAUDE.md Hazırlama Rehberi

**🇬🇧 English: [The CLAUDE.md Guide](README.md)**

Claude Code'un projeni her oturumda baştan öğrenmesini bitiren dosyayı nasıl
yazacağın. Gerçek projelerden 16 CLAUDE.md incelendi; buradaki her teknik iddia
kurulu sürüme ve resmî dokümantasyona karşı doğrulandı.

[@sifirdanclaude](https://instagram.com/sifirdanclaude) · Video 1'in eki

---

Bu bir yazı değil, bir iskelet. Aşağıdakini kopyalayıp projenin köküne
`CLAUDE.md` olarak kaydedeceksin. Ama proje bölümünü **elle doldurmayacaksın** —
o kısmı Claude'a yazdıracağız. Nedeni şu: elle yazdığın proje bilgisi ilk
refactor'da eskir, Claude'un kendi okuyup çıkardığı bilgi ise projenin o anki
hâli olur.

---

## 0. Önce şunu bil: CLAUDE.md diye tek bir şey yok

Gerçek projelerden topladığımız dosyalar üç ayrı kalıba ayrılıyor:

**Proje dosyası** — sadece o repoda işe yarar. Build komutu, klasör düzeni,
"API handler'lar şurada durur". Anthropic'in kendi reposundaki CLAUDE.md
(158 bin yıldız) bunun saf hali: 2,2 KB ve içinde kopyalayabileceğin tek bir
genel tavsiye yok, tamamı o repoya özel güvenlik kuralı.

**Davranış dosyası** — proje hakkında hiçbir şey bilmez, modelin alışkanlıklarını
düzeltir. "İstenmeyen özellik ekleme", "varsayımını söyle". Dünyanın en çok
yıldızlı CLAUDE.md'si (239 bin ⭐) sadece 2,3 KB ve tamamı bu.

**Yönlendirme dosyası** — kendisi kural tutmaz, kuralın yerini söyler.
Supabase'in dosyası (116 bin ⭐) **11 byte**. Tamamı şu: `@AGENTS.md`

Çoğu insanın yazdığı CLAUDE.md kötü olmasının sebebi birinciyle ikinciyi tek
dosyada karıştırması. Karıştırdığın an dosya büyür, büyüdükçe okunmaz hâle gelir.
Bu iskelet üçünü ayırıyor.

---

## 1. Proje bölümünü Claude'a yazdır

Plan modu tam bunun için var: Claude dosyaları okur, komut çalıştırıp keşif
yapar, bir plan yazar — **ama kaynak koduna dokunmaz.** Sen onaylayana kadar
hiçbir düzenleme olmaz.

Projenin kökünde bir oturum aç, `Shift+Tab` ile plan moduna geç (durum
çubuğunda `⏸ plan mode on` yazacak) ve şunu yapıştır:

```
Bu projeyi incele ve kök dizine yazılacak bir CLAUDE.md planla.

Sadece şunları kapsa:
- Projenin ne olduğu, tek cümle
- Teknoloji yığını ve sürümler (dosyalardan oku, tahmin etme)
- Klasör düzeni: her ana klasör ne barındırıyor
- Komutlar: dev, build, test, lint — package.json / Makefile / pyproject'ten al
- Doğrulama sırası: bir değişiklikten sonra hangi komut hangi sırayla koşar
- Bu projede geçerli olup genel bilgiyle çelişen konvansiyonlar

Şunları KOYMA:
- Genel yazılım tavsiyesi ("temiz kod yaz", "testleri unutma")
- Kodda zaten görünen şeyler
- Henüz var olmayan dosya ve komutlar

200 satırı geçme. Her maddeyi hangi dosyadan okuduğunu belirt.
```

Plan geldiğinde **`Ctrl+G`'ye bas.** Plan kendi metin editöründe açılır;
şişirilmiş maddeleri oradan silersin. Sonra onaylarsın, Claude dosyayı yazar.

Tek seferlik plan modu için promptun önüne `/plan` yazman da yeterli.

**Daha güçlü alternatif.** Claude Code'un `/init` komutunun yeni bir sürümü var,
bunun için bir ortam değişkeni gerekiyor:

```bash
CLAUDE_CODE_NEW_INIT=1 claude
```

Bu şekilde açtığında `/init` sana hangi şeyleri kuracağını sorar (CLAUDE.md,
skill, hook), projeyi bir alt ajanla keşfeder, eksikleri soru sorarak kapatır ve
**hiçbir dosya yazmadan önce** sana gözden geçirilecek bir öneri sunar.
Mevcut bir CLAUDE.md varsa üzerine yazmaz, iyileştirme önerir.

---

## 2. İskelet

Proje bölümünü Claude doldurduktan sonra dosya şuna benzemeli:

```markdown
# CLAUDE.md

## Proje
[Claude doldurur — tek cümle, ne yapan bir şey bu]

## Yığın
[Claude doldurur — dil, framework, veritabanı, sürümlerle]

## Düzen
- [klasör/] — [burada ne durur]

## Komutlar
- Dev: `...`
- Build: `...`
- Test: `...`
- Lint: `...`

## Doğrulama
Her değişiklikten sonra, bu sırayla:
1. `[tip kontrolü]`
2. `[test]`
3. `[lint]`

## Konvansiyonlar
- [Bu projede geçerli, genel bilgiyle çelişen kurallar]

## Yapma
- [Anti-pattern] → yerine [bunu yap]

## Referanslar
- Davranış kuralları: @.claude/davranis.md
```

Son satır işin püf noktası. Sırada o var.

---

## 3. Davranış kurallarını alta referans olarak bağla

`@` ile başlayan bir yol **import** edilir: o dosya CLAUDE.md'yle birlikte
bağlama yüklenir. Hem göreli hem tam yol çalışır, göreli yol import eden
dosyaya göre çözülür, en fazla dört seviye derine gider.

Davranış kurallarını neden ayrı dosyaya koyuyoruz: proje bilgisi her refactor'da
değişir, davranış kuralları yıllarca aynı kalır. Aynı dosyada tutarsan birini
güncellerken diğerini bozarsın.

**İki tuzak, ikisi de sessiz:**

**Import bağlam maliyetini düşürmez.** Resmî dokümantasyonun kendi ifadesi:
import'lar uzun bir dosyayı düzenlemene yardım eder ama bağlam maliyetini
azaltmaz, çünkü import edilen dosya onu import eden dosyayla **birlikte**
yüklenir. 40 KB'lık kural dosyasını import etmek, 40 KB'ı CLAUDE.md'nin içine
yazmakla aynı maliyet. Tek farkı düzen.

**Ters tırnak koymadığın her `@` import olur.** Dosyaya not olsun diye
`@eski-kurallar.md` yazarsan Claude Code onu gerçekten import eder.
Metin olarak kalmasını istiyorsan ters tırnak içine al: `` `@eski-kurallar.md` ``
İçi ters tırnaklı satırlar ve kod blokları import taramasından muaf.

**Bağlam maliyeti olmadan kural eklemek istiyorsan** `.claude/rules/` kullan.
Buradaki dosyalara `paths` alanı verirsin ve sadece Claude eşleşen dosyalara
dokunduğunda yüklenirler. Frontend kuralı backend'de çalışırken bağlamı
yemez.

**Çok adımlı işler kurala değil skill'e girer.** Bir prosedürse ("deploy şöyle
yapılır", "migration şöyle yazılır") CLAUDE.md'ye koyma, skill yap. CLAUDE.md'de
sadece yönlendirmesi kalsın. `openai/openai-agents-python` (31 bin ⭐) bunu
"Mandatory skill routing" adlı tek bir bölümle çözüyor: hangi iş hangi skill'e
gider, o kadar.

---

## 4. Dosyayı öldüren üç şey

**Uzunluk.** Hedef: 200 satırın altı. Daha uzun dosyalar daha çok bağlam
tüketir ve uyumu düşürür. Bu resmî öneri, benim tahminim değil.

**Çelişki.** İki talimat birbiriyle çelişirse Claude rastgele birini seçer.
Hangisini seçtiğini de sana söylemez.

**Eskime.** En sinsi olanı bu. Dosyada artık var olmayan bir komut duruyorsa
Claude onu çalıştırmayı dener. Yakalamak için:

```bash
/doctor prompt-audit
```

Eski modeller için yazılmış talimatları, var olmayan dosya ve komut
referanslarını, birbiriyle çelişen dosyaları bulur; önerdiği düzeltmeleri
gösterir ve sen "uygula" demeden hiçbir dosyaya dokunmaz.
Claude Code v2.1.283 veya üstü gerekiyor.

Bunu neden bu kadar önemsiyorum: dünyanın en çok yıldızlı CLAUDE.md'si
**2026-04-20'den beri güncellenmemiş.** Yedi ay. 239 bin yıldız, 23 bin fork
ve bakımsız bir dosya. Eskiyen kural, hiç olmayan kuraldan kötü — çünkü artık
ona güveniyorsun.

---

## 5. Yüklendiğini doğrula

Dosyayı yazdın diye okunduğunu varsayma. Oturumda:

```bash
/context all
```

**Memory files** listesinde dosyanı gör. Orada yoksa yüklenmiyor, ve o zamana
kadar yazdığın her kural sadece senin bildiğin bir şey.

Yükleme sırası da işine yarar: kök dizinden çalışma dizinine doğru okunur, yani
`foo/CLAUDE.md` bağlamda `foo/bar/CLAUDE.md`'den önce gelir. Her dizinde
`CLAUDE.local.md` CLAUDE.md'den **sonra** eklenir — kişisel notların en son
okunan şey olur. `CLAUDE.local.md`'yi `.gitignore`'a koy.

---

## Kaynaklar

Hepsi 2026-12-07'de açılıp doğrulandı. Hiçbiri buraya kopyalanmadı; çoğunun
lisansı yok, yani yeniden dağıtım hakkı da yok. Kendin aç, kendin oku:

- `github.com/multica-ai/andrej-karpathy-skills` — 239 bin ⭐, 2,3 KB. Dört
  bölümlük davranış dosyası. Türünün en iyi örneği, ama 7 aydır güncellenmemiş
- `github.com/anthropics/claude-code` — Anthropic'in kendi dosyası. Saf proje
  dosyası nasıl görünür
- `github.com/supabase/supabase` — 11 byte. Yönlendirme dosyası
- `github.com/openai/openai-agents-python` — 16,6 KB, MIT. Kurumsal örnek,
  skill yönlendirme bölümü burada
- `github.com/josix/awesome-claude-md` — gerçek projelerden derlenmiş liste
- `code.claude.com/docs/en/memory` — resmî dokümantasyon

CLAUDE.md'si **olmayan** büyük projeler de var: `sst/opencode` (231 bin ⭐),
`vercel/next.js`, `remotion-dev/remotion`. Bu dosya zorunlu değil. Yazacaksan
işe yarayanını yaz.

---

## Doğrulama

Bu belgedeki her teknik iddia 2026-12-07'de kontrol edildi:
kurulu Claude Code **2.1.296**, `claude --help` çıktısı
(`--permission-mode` seçenekleri: acceptEdits, auto, bypassPermissions, manual,
dontAsk, plan) ve resmî dokümantasyon —
`code.claude.com/docs/en/memory`, `/permission-modes`, `/common-workflows`.
Yıldız sayıları ve dosya boyutları aynı gün GitHub API'den okundu.

---

[@sifirdanclaude](https://instagram.com/sifirdanclaude) · Claude Code üzerine Türkçe seri.
