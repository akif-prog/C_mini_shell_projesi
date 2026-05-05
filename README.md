# C_mini_shell_projesi
C dilinde Mini Shell (Komut yorumlayıcı)

Bu proje, 4 haftalık yoğunlaştırılmış eğitim planımın (Pointer ustalığı, Veri Yapıları, Dosya İşlemleri) 30. gün final çıktısıdır. Temel amacı, C dilinde bellek yönetimini ve fonksiyon göstericilerini (function pointers) kullanarak esnek bir komut işleme mekanizması oluşturmak.  

Özellikler

Dispatch Table Mantığı: if-else veya switch-case blokları kullanmadan, komutları fonksiyon göstericileri üzerinden dinamik olarak çalıştırır.

Dinamik Argüman Desteği: Komutlar sınırsız (dizi boyutu kadar) argüman alabilir.

Modüler Yapı: Yeni komutlar (çarpma, bölme vb.) tabloya tek satırla eklenebilir.

Kullanılan Teknikler

Function Pointers: Komut ve fonksiyon eşleşmesi için.

String Parsing: strtok ile komut satırı ayrıştırma.

Memory Management: Dinamik veri takibi ve pointer dizileri.

📋 Örnek Kullanım
Bash
> topla 10 20 30
sonuc: 60

> cikar 100 40 10
sonuc: 50

> carp 5 5 2
sonuc: 50
