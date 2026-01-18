# Öğrenci Yönetim Sistemi
# Python temel konularını göstermek için hazırlanmıştır

ogrenciler = []

def menu_goster():
    print("\n--- ÖĞRENCİ YÖNETİM SİSTEMİ ---")
    print("1 - Öğrenci Ekle")
    print("2 - Öğrencileri Listele")
    print("3 - Not Ortalaması Hesapla")
    print("4 - Öğrenci Sil")
    print("5 - Çıkış")

def ogrenci_ekle():
    ad = input("Öğrenci adı: ")
    numara = input("Öğrenci numarası: ")

    vize = float(input("Vize notu: "))
    final = float(input("Final notu: "))

    ortalama = (vize * 0.4) + (final * 0.6)

    ogrenci = {
        "ad": ad,
        "numara": numara,
        "vize": vize,
        "final": final,
        "ortalama": ortalama
    }

    ogrenciler.append(ogrenci)
    print("Öğrenci başarıyla eklendi.")

def ogrencileri_listele():
    if len(ogrenciler) == 0:
        print("Henüz kayıtlı öğrenci yok.")
        return

    for i, ogrenci in enumerate(ogrenciler, start=1):
        print(f"\n{i}. Öğrenci")
        print("Ad:", ogrenci["ad"])
        print("Numara:", ogrenci["numara"])
        print("Vize:", ogrenci["vize"])
        print("Final:", ogrenci["final"])
        print("Ortalama:", ogrenci["ortalama"])

def not_ortalamasi_hesapla():
    if len(ogrenciler) == 0:
        print("Öğrenci yok.")
        return

    toplam = 0
    for ogrenci in ogrenciler:
        toplam += ogrenci["ortalama"]

    genel_ortalama = toplam / len(ogrenciler)
    print("Sınıf Genel Ortalaması:", genel_ortalama)

def ogrenci_sil():
    numara = input("Silinecek öğrencinin numarası: ")

    for ogrenci in ogrenciler:
        if ogrenci["numara"] == numara:
            ogrenciler.remove(ogrenci)
            print("Öğrenci silindi.")
            return

    print("Öğrenci bulunamadı.")

# Ana program
while True:
    menu_goster()
    secim = input("Seçiminiz: ")

    if secim == "1":
        ogrenci_ekle()
    elif secim == "2":
        ogrencileri_listele()
    elif secim == "3":
        not_ortalamasi_hesapla()
    elif secim == "4":
        ogrenci_sil()
    elif secim == "5":
        print("Programdan çıkılıyor...")
        break
    else:
        print("Geçersiz seçim, tekrar deneyin.")
