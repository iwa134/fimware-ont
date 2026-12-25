# Firmware ONT (upgrade.bin)

Koleksi file firmware `upgrade.bin` untuk recovery/flashing ONT via TFTP:

| Folder | File | Ukuran |
| :--- | :--- | :---: |
| `gm220/` | `upgrade.bin` | 21.5 MB |
| `gm220v2/` | `upgrade.bin` | 22.8 MB |
| `f663nv9/` | `upgrade.bin` | 28.3 MB |

## Prosedur Recovery TFTP Singkat
1. Set IP Ethernet PC ke `192.168.1.100` (Mask `255.255.255.0`), matikan sementara Firewall `Public`.
2. Colok kabel LAN ke **Port LAN 2** ONT.
3. Jalankan TFTP server pada port UDP `69` yang melayani `upgrade.bin` sesuai tipe board.
4. Tahan tombol **Reset** saat menyalakan power ONT hingga transfer selesai dan ONT reboot otomatis.
