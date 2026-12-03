# Kaynaklar

**[English](SOURCES.md)** · [README](README.tr.md) · [SSS](FAQ.tr.md) · [Sorun giderme](TROUBLESHOOTING.tr.md) · [DAW kurulumu](DAW-SETUP.tr.md)

Bu depodaki her cevabın sonunda aşağıdaki anahtarlardan birini kullanan bir **Kaynak** satırı var. Cevap tek bir
kişinin anlattığına ya da tek bir cihazdaki denemeye dayanıyorsa bunu söylüyor. Kaynak bulunamayan yerde de cevap
tahmin yürütmek yerine bunu açıkça yazıyor.

| Anahtar | Kaynak | Ne |
|---|---|---|
| **UM** | [SMK-37 Pro kullanım kılavuzu](https://github.com/jonathaslacerda/smk-37-pro-docs/blob/main/manual/smk-37-pro-user-manual.pdf) (M-VAVE) | Resmî kılavuz. Sayfa numaraları İngilizce bölümde basılı olanlar (-01- … -12-). |
| **DAW** | [SMK-37 Pro DAW kurulum kılavuzu](https://github.com/jonathaslacerda/smk-37-pro-docs/blob/main/manual/smk-37-pro-daw-setup-manual.pdf) (M-VAVE) | Resmî, 9 sayfa, yalnızca görsellerden oluşuyor. P1–P8 kendi sayfa numaraları. |
| **FW** | [smk-37-pro-docs: firmware geçmişi](https://github.com/jonathaslacerda/smk-37-pro-docs/blob/main/firmware/FIRMWARE.md) | M-VAVE'in V011–V016 değişiklik notları, topluluk derlemesi. |
| **DOCS** | [smk-37-pro-docs](https://github.com/jonathaslacerda/smk-37-pro-docs) | Topluluk dokümantasyonu: donanım, özellikler, yazılım bağlantıları, bilinen hatalar, DX7 SysEx bankaları. |
| **OPEN** | [open.m-vave.com](https://open.m-vave.com/) ve [m-vave/smk37_open](https://github.com/m-vave/smk37_open) | M-VAVE'in Pro ve Elite için resmî açık firmware'i ve tarayıcıdaki çalışma ortamı. |
| **BK** | [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup) | Tam flash yedeği ve kurtarma notları. Tek bir SMK-37 Pro'da denendi (V016, Linux). |
| **KIT** | [fm1-to-smk37, docs/02](https://github.com/genkigenki/fm1-to-smk37/blob/main/docs/02-update-and-recovery.md) | Port kitinin güncelleme ve kurtarma rehberi. |
| **PG** | [smk37-porting-guide, SSS](https://github.com/anilalperoner/smk37-porting-guide/blob/main/FAQ.tr.md) | Özel firmware port ederken ve kurarken çıkan sorunlar. |
| **AW** | [awesome-smk37](https://github.com/anilalperoner/awesome-smk37) | Özel firmware'ler, araçlar ve rehberler listesi. |
| **HUB** | [The Firmware Hub bilgi bankası](https://thefirmwarehub.com/kb/) | Firmware kataloğunun nasıl işlediği. |
| **BLE** | [smk37-firmware-custom-mod](https://github.com/amalahama/smk37-firmware-custom-mod) | Ekransız cihazlarla Bluetooth MIDI için stok V016 üzerine üçüncü taraf bir yama. Bu depoda denenmedi. |
| **ELK** | [Elektronauts: SMK-37 Pro başlığı](https://www.elektronauts.com/t/m-vave-smk-37-pro-affordable-dx7-emulator/234750) | Kullanıcı anlatımları. Her biri tek bir kişinin deneyimi. |
| **IL** | [Image-Line forumu: M-VAVE kontrolcüleri ve yeni Windows 11 MIDI yapısı](https://forum.image-line.com/viewtopic.php?p=2065491) | Başka M-VAVE modelleri hakkında tek bir kullanıcının anlattığı. |

## Bir cevaba ne kadar güvenilir?

- **Kılavuz**: M-VAVE'in kendi belgelerinden (UM, DAW, FW). Stok firmware için en güvenilir kaynak.
- **Denendi**: bu deponun yazarı gerçek bir cihazda yaptı. Cevap hangi firmware olduğunu söylüyor.
- **Anlatım**: bir ya da birkaç kullanıcının yazdığı. İşe yarar ama doğrulanmadı.
- **Belgelenmemiş**: kaynak bulunamadı. Cevap bunu söylüyor; gerçek bir sonuçla açılan
  [issue](https://github.com/anilalperoner/smk37-faq/issues/new/choose) memnuniyetle karşılanır.

Aralık 2026'da kontrol edildi. Cevap aksini söylemiyorsa anlatılan stok firmware **V016** (`SMK-37 Pro_016`).
