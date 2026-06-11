# problem-solved
Root cause analyses and real-world debugging reports

# Problem Solved 🔍

Kısa yoldan geçmeyen, kök nedene inen debug raporları.

Her rapor şunları içerir:
- Semptomlar ve ilk hipotezler
- Teşhis metodolojisi (adım adım)
- Kök neden analizi
- Kalıcı çözüm
- Gelecek önlemler

## Raporlar

### Windows
| Sorun | Çözüm | Tarih |
|-------|-------|-------|
| [Electron/Chromium uygulamaları açılmıyor — NTFS DACL bozulması](windows/electron-ntfs-dacl-sandbox-crash.md) | `icacls` ile DACL reset + `S-1-15-2-2` izni | Mayıs 2026 |