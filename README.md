# LiveChat - TikTok Live chat di Roblox Studio

Chat TikTok Live tampil langsung di Roblox Studio, lewat panel plugin.

**Versi terbaru: 1.3.6**

## Unduh

| File | Fungsi |
| --- | --- |
| [LiveChatUser.exe](https://github.com/BmsPlatform/plugin-livechat-update/releases/latest/download/LiveChatUser.exe) | Aplikasi pemakai: nyalakan/matikan server chat + terima update otomatis |
| [LiveChatPlugin.rbxmx](https://github.com/BmsPlatform/plugin-livechat-update/releases/latest/download/LiveChatPlugin.rbxmx) | Plugin Roblox Studio |
| [version.json](https://github.com/BmsPlatform/plugin-livechat-update/releases/latest/download/version.json) | Manifest update (dipakai aplikasi, bukan untuk diunduh manual) |

Tautan di atas selalu menunjuk ke rilis terbaru.

## Pasang

1. Unduh `LiveChatUser.exe`, taruh di folder mana saja, jalankan.
2. Klik **PLUGIN** di aplikasi - plugin otomatis disalin ke
   `%LOCALAPPDATA%\Roblox\Plugins`.
3. Buka Roblox Studio, panel LiveChat muncul di toolbar.
4. Isi username TikTok di aplikasi, klik nyalakan, lalu sambungkan dari Studio.

Plugin juga bisa dipasang manual: salin `LiveChatPlugin.rbxmx` ke
`%LOCALAPPDATA%\Roblox\Plugins`.

## Update

Aplikasi memeriksa `https://github.com/BmsPlatform/plugin-livechat-update/releases/latest/download/version.json` saat dibuka.
Kalau ada versi baru, tombol **CEK** menampilkan catatan rilis, **PASANG**
mengunduh, memverifikasi SHA-256, lalu menukar exe dan menjalankan ulang.

## Rilis

Setiap rilis berisi tiga aset: `LiveChatUser.exe`, `LiveChatPlugin.rbxmx`,
`version.json`. `LiveChatAdmin.exe` (pembuat rilis) tidak dibagikan.
