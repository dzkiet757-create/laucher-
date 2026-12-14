# GTASANVN Launcher Android

Du an Launcher Android doc lap, khong can sua hay build Launcher PC.

## Build APK Debug
1. Mo thu muc nay bang Android Studio.
2. Cho Gradle Sync hoan tat.
3. Chon Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK debug duoc tao tai `app/build/outputs/apk/debug/app-debug.apk`.

## Cau hinh can hoan tat truoc khi chay that
Mo `app/build.gradle.kts`:
- `API_BASE`: dia chi API danh rieng cho Launcher Android.
- `DEFAULT_HOST` va `DEFAULT_PORT`: dia chi/cang game.
- `GAME_PACKAGE`: package cua client GTA SA multiplayer tren Android.
- `WEBSITE`, `DISCORD`, `FACEBOOK`: cac lien ket cong dong.

Launcher Android hien goi API voi `platform = "android"`. Backend phai ho tro cac endpoint dang nhap/dang ky, tao phien game, trang thai server va tin tuc.
