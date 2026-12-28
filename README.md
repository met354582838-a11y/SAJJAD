# Udhari Khata - Sajjad Mallah Kariyana Shop

Karyana shop ke liye udhari (credit) ka khata. Android APK ke taur par.

## Folder structure (yahi upload karein)

```
udhari-app-final/
├── www/index.html            <- poori app
├── assets/icon.png           <- app ka icon (1024x1024)
├── icon-options/             <- icon ke 3 options (sirf dekhne ke liye)
├── .github/workflows/build-apk.yml
├── capacitor.config.json
├── package.json
├── .gitignore
└── README.md
```

## 1. GitHub par upload

1. Purani repository ki sari files delete karein (ya nayi repository banayein).
2. Is folder ki SAARI files aur folders upload karein, bilkul isi structure mein.
3. Commit karein.

## 2. APK banayein

1. **Actions** tab kholein.
2. **Build APK** par click karein. Green tick aane par (taqreeban 5 se 8 minute).
3. **Artifacts** se `udhari-khata-apk` download karein.
4. Zip ke andar `app-debug.apk` hogi.

## 3. Phone par install

1. APK phone par bhejein.
2. Phone mein **Install unknown apps** allow karein.
3. APK par tap karke install karein.

## Notes

- Ye debug APK hai. Play Store ke liye release signing alag se hogi.
- Backup file phone ke Documents folder mein save hoti hai.
- Icon badalna ho to `assets/icon.png` ko naye 1024x1024 PNG se replace karein.
