# Görev: derecefilm haftalık içerik (Pazar 11:00 İstanbul)

**17 Aralık 2026 güncellemesi:** Bu depodaki eski brief akışı (`derecefilm/briefs/` → `derecefilm/metin/`) 11 Aralık'ta durduruldu (PR #79). Yeni brief üretilmiyor; bu depoda yazılacak metin yok.

Derece Film'in güncel haftalık akışı artık `alibal123/Ali` deposunda, `main` dalında. Tek geçerli talimat o depodaki `WEEKLY_TASK.md` dosyasıdır (en üstteki "GÜNCEL DÜZEN" bölümü her şeyin üstündedir).

## Adımlar
1. `alibal123/Ali` deposunu klonla: `git clone https://github.com/alibal123/Ali /tmp/derece-ali` (zaten varsa `git -C /tmp/derece-ali pull --rebase`).
2. Klon başarılıysa `WEEKLY_TASK.md` dosyasını baştan sona oku ve önümüzdeki haftayı ona göre hazırla:
   - Pazartesi ve çarşamba 18:00: karusel. Tasarım modülünü `tools/haftalik/` altına yaz, `tools/haftalik/gonderi.py` içindeki `MODULES` listesini o haftanın modülleriyle güncelle, "Gönderi görsellerini üret" iş akışını `script=tools/haftalik/gonderi.py` girdisiyle çalıştır, çıkan slaytları gözle kontrol et.
   - Diğer günler: Reels. Mac'e ulaşamazsan Reels'leri yalnızca `plans/reels_queue.json` kuyruğuna yaz; film indirme, slayt gösterisi video yapma.
   - `schedule.json` ve `history.json` kayıtlarını `WEEKLY_TASK.md`'deki biçimle ekle; tek commit at, `git pull --rebase` sonra push et.
3. Bu (`otomasyon`) depoda hiçbir dosyayı değiştirme.
4. `alibal123/Ali` klonlanamıyorsa hiçbir şey uydurma ve hiçbir şey yazma. Raporda tek cümleyle şunu söyle: "Bu rutin alibal123/Ali deposuna erişemiyor; rutine bu depo eklenmeli."

## Değişmez kurallar
- Derece Film hesabı iş veya kurgu DM'i atmaz. Logo kullanılır, Ali'nin fotoğrafı asla.
- Spoiler, çıplaklık, ağır şiddet yok. Görsellerde ve videolarda Hintli kişilerin stok fotoğrafı veya görüntüsü kullanılmaz.
- Hiçbir şeyi silme. Ücretli kredi harcama, satın alma yapma.
- Gizli anahtarlara (IG_TOKEN vb.) dokunma; token, şifre veya API anahtarı isteme ya da yazma.
