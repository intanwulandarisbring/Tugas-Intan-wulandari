# Tugas-Intan-wulandari
Tugas uts
print("1. Balok")
print("2. Kubus")
print("3. Tabung")
print("4. Limas Segi Empat")
print("5. Bola")

pilihan = int(input("Pilih bangun ruang (1–5): "))

match pilihan:
    case 1:
        print("\n--- BALOK ---")
        p = 12
        l = 6
        t = 3
        volume = p * l * t
        print(f"Panjang = {p}")
        print(f"Lebar   = {l}")
        print(f"Tinggi  = {t}")
        print(f"Volume Balok = {volume}")

    case 2:
        print("\n--- KUBUS ---")
        s = 5
        volume = s ** 3
        print(f"Sisi = {s}")
        print(f"Volume Kubus = {volume}")

    case 3:
        print("\n--- TABUNG ---")
        r = 4
        t = 10
        volume = 3.14 * r * r * t
        print(f"Jari-jari = {r}")
        print(f"Tinggi    = {t}")
        print(f"Volume Tabung = {volume}")

    case 4:
        print("\n--- LIMAS SEGI EMPAT ---")
        p = 9
        l = 6
        t = 4
        volume = (1/3) * p * l * t
        print(f"Panjang alas = {p}")
        print(f"Lebar alas   = {l}")
        print(f"Tinggi limas = {t}")
        print(f"Volume Limas = {volume}")

    case 5:
        print("\n--- BOLA ---")
        r = 7
        volume = (4/3) * 3.14 * r**3
        print(f"Jari-jari = {r}")
        print(f"Volume Bola = {volume}")

    case _:
        print("Pilihan tidak tersedia!")
