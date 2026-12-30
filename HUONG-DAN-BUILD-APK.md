# Build APK Study League (Capacitor)

Yêu cầu: Node.js 18+, Android Studio (có Android SDK), JDK 17.

1. Trong thư mục này, cài Capacitor:
   npm init -y
   npm install @capacitor/core @capacitor/cli @capacitor/android
   npx cap add android
2. Sao chép bản web vào app (file www/index.html đã có sẵn):
   npx cap sync android
3. Mở project Android:
   npx cap open android
4. Trong Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
   APK nằm ở android/app/build/outputs/apk/debug/app-debug.apk

Lưu ý:
- Giọng Piper (plugin PiperTts) không nằm trong gói này. Nếu không có plugin, app tự dùng giọng máy.
- Để dùng Piper, lấy plugin và các file giọng từ file _unchecked_StudyLeague-APK-giong-piper.zip gốc, sau khi bạn tự kiểm tra nguồn.
