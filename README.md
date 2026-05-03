# Smart Trash Bin - React Native App

## Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Lengkapi firebaseConfig.js
Buka `firebaseConfig.js` dan isi:
- `messagingSenderId` → Firebase Console → Project Settings → General → Your apps → messagingSenderId
- `appId`             → Firebase Console → Project Settings → General → Your apps → appId

### 3. Pastikan Firebase Realtime Database rules mengizinkan read
```json
{
  "rules": {
    ".read": true,
    ".write": "auth != null"
  }
}
```

### 4. Jalankan
```bash
npx expo start
```
Scan QR code dengan Expo Go (Android/iOS).

---

## Struktur Firebase yang dibutuhkan
```
/organik/presentase   → number (0–100)
/anorganik/jmlh       → number (jumlah botol)
```

## Notifikasi
- Organik  ≥ 90%  → push notif "Hampir Penuh"
- Anorganik ≥ 20 botol → push notif "Penuh"
- Notif hanya kirim sekali per siklus (tidak spam)
- Reset otomatis saat nilai turun di bawah threshold

## Catatan
- Notifikasi hanya berjalan di device fisik (bukan emulator)
- Izin notifikasi akan diminta saat pertama kali buka app
# rebox
