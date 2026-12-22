# NHATKY — Ghi chú công việc

## Những gì đã thay đổi
- Xóa hoàn toàn tích hợp Firebase: telemetry (`data/telemetry/Telemetry.kt`), push news (`data/push/News.kt`), crashlytics/analytics.
- Xóa tính năng tự cập nhật tự sự (self-update): `data/update/*`, `ui/update/*`, `.github/scripts/notify_update.py`, `.github/scripts/release_notes.py`, `.github/workflows/release.yml`, `.github/workflows/notify-update.yml`.
- Xóa màn hình đồng ý riêng tư (`ui/privacy/PrivacyConsent.kt`, `ui/settings/PrivacySection.kt`) và các chuỗi văn bản liên quan trong `strings.xml`.
- Cập nhật `AndroidManifest.xml`: bỏ quyền `REQUEST_INSTALL_PACKAGES`, xóa khai báo `UpdateInstallReceiver`, xóa nhận xét Firebase cũ.
- Cập nhật `build.gradle.kts` và `gradle/libs.versions.toml`: xóa plugin `google-services`, `firebase-crashlytics` và thư viện Firebase.
- Thêm workflow CI `.github/workflows/build.yml`: build debug APK trên mỗi push/PR nhánh `master`, dùng JDK 17, chạy `chmod +x gradlew`, `./gradlew assembleDebug`, tải APK debug lên artifact.
- Không thay đổi mã Room (entities, DAO, migrations, `app/schemas/`).

## Những gì chưa được kiểm thử
- Không chạy `./gradlew assembleDebug` trên máy này (không có Java/Gradle cài sẵn), do đó chưa build-verify compiles sau khi xóa Firebase/self-update.
- Các kiểm tra tĩnh (grep, git status, git diff) đã qua, nhưng build thực tế và chạy unit test chưa được thực hiện.

## Bước tiếp theo
- Chạy `./gradlew assembleDebug` và `./gradlew testDebugUnitTest` trên máy có Android SDK để xác nhận project vẫn compiles và test xanh sau khi xóa các tính năng trên.
- Nếu build thành công, có thể déploy/phát hành APK debug qua artifact của GitHub Actions.
