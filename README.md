# KaganBaskonus24083004
Bilgi Güvenliği Ve Siber Güvenlik Temelleri Caesar Cipher üzerine brute-force saldırısı Projesi
# Proje 2 — Caesar Cipher Brute-Force Saldırısı (C)

**Hazırlayan:** Kağan Başkonuş  
**Öğrenci No:** 24083004  

## Projenin Amacı
Bu projede Caesar Cipher ile şifrelenmiş bir metin için anahtar bilinmiyormuş gibi davranılarak
**0..25 arasındaki tüm anahtarlar denenir** ve her anahtar için olası plaintext çıktısı üretilir (brute-force).

## Özellikler
- Caesar şifreleme (`--encrypt`) ve çözme (`--decrypt`)
- Brute-force saldırısı (varsayılan çalışma): 0..25 tüm anahtarlar denenir
- Self-test (`--test`): Kişiselleştirilmiş örnek metin şifrelenir, brute-force çıktısında doğru satır kontrol edilir
- Harf dışındaki karakterler (boşluk, noktalama, rakam) **değişmeden korunur**

## Klasör Yapısı
