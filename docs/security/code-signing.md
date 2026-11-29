# חתימת קוד והפצה מאובטחת — ארכיטקטורה

## שלוש שכבות משלימות

| שכבה | מטרה | מנגנון |
|---|---|---|
| חתימה טבעית של מערכת ההפעלה | EXE, DLL, APP, APK, RPM | Authenticode, `codesign`, `rpmsign`, חתימת APK |
| חתימת הפצה עצמאית של `otzaria.org` | כל קובץ הפצה (ZIP, JSON, DB, ארכיונים) | OpenPGP על `SHA256SUMS` ועל מניפסט ההפצה |
| GitHub Artifact Attestations | מקור הבנייה והתוצר הסופי | `actions/attest`, זהות OIDC זמנית |

חתימת ההפצה העצמאית נשארת לצמיתות, גם אחרי קבלת תעודה מסחרית: היא אינה תלויה בספק.

> **תעודה עצמאית אינה מוכרת** ל-Windows ול-Apple. היא מזהה את המפרסם ומאפשרת אימות
> מול טביעת אצבע ידועה; היא לא נותנת אמון אוטומטי ולא מסירה אזהרות SmartScreen/Gatekeeper.
> אין להציג אותה כמוכרת.

## זהות

`CN=otzaria.org`, `O=Otzaria Project`, `C=IL`, גיבוב SHA-256, EKU חתימת קוד.
המקור היחיד לערכים: [`tool/signing/policy.json`](../../tool/signing/policy.json).

## מפתחות נפרדים לכל פלטפורמה

Windows, macOS, חתימת ההפצה (OpenPGP), RPM ו-Android הם מפתחות שונים. אין מפתח אחד
לכולם. Attestations משתמשים בזהות OIDC זמנית ולכן אין להם מפתח קבוע.
פירוט ושמות הסודות: [`key-management.md`](key-management.md).

## ממשק ספקים

כל מנגנון חתימה הוא `SigningProvider` ([`tool/signing/common/provider.py`](../../tool/signing/common/provider.py)):
`initialize`, `validate_configuration`, `sign`, `verify`, `get_signer_identity`, `cleanup`.
הצינור בוחר ספק לפי `policy.json`:

```json
"signing": {
  "windows": { "provider": "self_signed", "identity": "otzaria.org" },
  "macos":   { "provider": "self_signed", "identity": "otzaria.org" },
  "linux":   { "provider": "openpgp" },
  "android": { "provider": "existing_keystore" },
  "release_manifest": { "provider": "openpgp" }
}
```

כללים מחייבים:

- **אין נסיגה שקטה** לחתימה חלשה יותר: `allowFallbackToWeakerProvider` חייב להיות `false`
  (נאכף בבדיקות) וספק לא מוכר הוא שגיאה.
- `cleanup` נקרא תמיד, גם בכישלון, ומוחק מאגרי מפתחות זמניים.
- `verify` דורש שהחותם מורשה לפי טביעת אצבע, לא רק שהחתימה תקינה.

מה קיים כיום: הממשק, מאמת ה-policy, ספק `existing_keystore` (Android, אימות בלבד).
ספקי Windows/macOS/OpenPGP ייכנסו ב-PR 2 ו-PR 3. תוספת ספק מסחרי: ראו
[`certificate-migration.md`](certificate-migration.md).

## סביבות הרצה

| הרצה | חתימה |
|---|---|
| PR רגיל / ממזלג | בלי סודות. רק `signing_guard.yml` (בדיקות, בלי חתימה) |
| CI רגיל | בלי חתימה או מפתח בדיקות |
| Release רשמי | חתימת production, בסביבת GitHub Environment `production-signing` עם מאשרים |

## כלים ומבנה

```
tool/signing/
  policy.json          # מקור האמת לתצורה (JSON ולא YAML: stdlib בלבד, בלי תלות ב-PyYAML)
  common/              # provider, policy, secret_guard, key_expiry
  providers/           # existing_keystore (נוכחי); self_signed/openpgp (PR 2-3)
  keys/                # מפתחות ציבוריים ו-keyring.json בלבד
  scripts/             # יצירת מפתחות חד-פעמית: new_openpgp_keys.sh, new_windows_certificate.ps1, new_macos_identity.sh
  tests/               # unittest
```

הרצת הבדיקות מהשורש: `python3 -m unittest discover -s tool/signing/tests -t tool -v`.

## Android: שני מפתחות ומה אפשר לאמת

מבוסס על הקוד הנוכחי: `android/app/build.gradle`, ה-jobs `build_android` ו-`build_android_full` ב-
`build-and-announce.yml`, ו-`deploy-google-play.yml`. **המפתח הקיים לא משתנה ולא מוחלף**: מכשיר מתקין
עדכון רק אם הוא חתום באותה תעודה (הוכחה אמיתית במבחן האמולטור למטה).

| | מפתח חתימת האפליקציה (App Signing Key) | מפתח ההעלאה (Upload Key) |
|---|---|---|
| מה זה | המפתח שהמכשיר מאמת בהתקנה ובעדכון | המפתח שחותם את ה-AAB שאוצריא מעלה ל-Google Play |
| מי מחזיק | **APK ישיר (GitHub, חבילת FULL):** אוצריא, ה-Keystore הקיים. **התקנה מ-Google Play:** Google (Play App Signing), המפתח לא נמצא אצלנו ואינו במאגר | אוצריא: אותו Keystore |
| איך נחתם | Gradle `signingConfigs.release` (`flutter build apk --flavor direct`) | אותו `signingConfigs.release` (`flutter build appbundle --flavor play`) |
| סוג החתימה | APK Signature Scheme v2/v3 (+v1) | **v1 (JAR) בלבד**: ל-AAB אין בלוק חתימה של APK |
| מה רואה המשתמש | `apksigner verify --print-certs otzaria-android.apk` | כלום: ה-AAB לא מופץ למשתמשים |

**עובדות מהקוד.** (1) בשני ה-flavors (`direct`, `play`) ה-`buildTypes.release` משתמש באותו `signingConfigs.release`,
והסודות `ANDROID_KEYSTORE_*` זהים ב-`build_android` וב-`deploy-google-play.yml`. לכן מפתח ההעלאה הוא **אותו מפתח**
כמו של ה-APK הישיר (טביעת האצבע `3F8F3260…74F3` ב-`keyring.json`). (2) מה שהמכשיר מאמת בהתקנה מ-Google Play הוא
מפתח Play App Signing, ש-Google מחתימה בו מחדש את מה שהיא מפיצה. **הוא לא נקרא מהמאגר ולא ניתן לקבוע אותו מ-CI**:
הוא נראה רק ב-Play Console (Setup, App signing: "App signing key certificate" לעומת "Upload key certificate").
אם בעת ההצטרפות ל-Play App Signing הועלה ה-Keystore הקיים, שני המפתחות זהים; אם Google יצרה מפתח חדש, ה-APK שמגיע
מ-Play נושא תעודה אחרת מה-APK שב-GitHub, ומעבר בין המקורות דורש הסרה והתקנה מחדש (איבוד נתונים).

**מה מאומת ב-CI (הקבצים ש-CI מייצר):**

| קובץ | איפה | בדיקה | כלי |
|---|---|---|---|
| `otzaria-android.apk` | `build_android` | חתימה v2/v3 תקינה, החותם = טביעת האצבע המורשית, קריאת התעודה בשיטה בלתי תלויה מסכימה עם `apksigner`; הקובץ שאומת = הקובץ שנרשם כמועלה לשחרור (SHA-256) | `cli.py verify-android [--uploaded-record]` |
| `otzaria-android-full*.zip` | `build_android_full` | ה-APK שבתוך כרכי ה-ZIP זהה ב-SHA-256 ל-APK שאומת, חתום במפתח המורשה, ושמו `otzaria-android.apk` | `cli.py verify-android-zip --apk-name` |
| `app-play-release.aab` | `deploy-google-play.yml` | `jarsigner -verify` (כל רשומה חתומה, אין רשומות לא חתומות), קריאת התעודה ב-Python ו-`keytool -printcert` מסכימים, חותם יחיד, החותם = מפתח ההעלאה המורשה; Attestation של הקובץ שמועלה | `cli.py verify-android-aab` |

**כל מסלולי הבנייה של Android ב-`.github/workflows`:**

| workflow / job | מה נבנה | תוצר רשמי? | אימות חתימה | Attestation |
|---|---|---|---|---|
| `build-and-announce.yml` / `build_android` | APK `direct`, חתום ב-Keystore הקיים | כן: נכס בטיוטת ה-Release | `verify-android` + `--uploaded-record` | כן (`attest-release-record`) |
| `build-and-announce.yml` / `build_android_full` | חבילת FULL (APK + כרכי ספרייה) | כן: נכס בטיוטת ה-Release | `verify-android` על ה-APK שירד, `verify-android-zip --apk-name` על הכרכים | כן (`attest-release-record`) |
| `deploy-google-play.yml` | AAB `play`, חתום במפתח ההעלאה | כן: Google Play production | `verify-android-aab` | כן: `actions/attest` ישירות על ה-AAB (דורש `id-token`/`attestations` גם ב-job הקורא) |
| `android_app_updates.yml`, `pdf_mobile_export_android.yml`, `android_webview_startup_probe.yml`, `installed_plugin_probe_android.yml` | APK debug לבדיקות | לא: ארטיפקט בדיקה, חתימת debug, בלי סודות | לא נדרש | לא נדרש |
| `android_code_size_audit.yml` | APK release עם Keystore זמני שנוצר ב-job (`audit.jks`) | לא: מעלה רק דוח גודל | לא נדרש | לא נדרש |
| `bundle_size_audit.yml` | לא בונה: מוריד את ה-APK שפורסם להשוואת גודל | לא | — | — |

מה שאינו מאומת: ה-APK ש-Google Play מפיצה למשתמש. כדי שגם הוא ייבדק מול המאגר, בעל הפרויקט יקרא ב-Play Console את טביעת
ה-SHA-256 של "App signing key certificate" וירשום אותה ב-`keyring.json` כרשומה `purpose: android` עם השדה האופציונלי
`"artifacts": ["play-app-signing"]` (רשומה כזו לעולם אינה מתקבלת כחותם של APK ישיר או של AAB). בלי השדה, רשומת `android`
פירושה `apk` ו-`aab-upload` (כך הרשומה הקיימת, שלא שונתה). משתמש יכול אז להשוות: `adb shell pm path org.otzaria.otzaria`,
`adb pull`, `apksigner verify --print-certs`.

**מה משתמש יכול לאמת על ה-APK שב-GitHub:** `apksigner verify --print-certs otzaria-android.apk` ← טביעת ה-SHA-256 חייבת
להיות `3F8F3260622BCC744645700AD9A0E802BD0AB222E865D51310B82347D23774F3`; `SHA256SUMS` החתום ו-`gh attestation verify`
על הקובץ (ראו `release-verification.md`).

**בדיקות אמיתיות** (`.github/workflows/signing_android_verify.yml`, אפליקציית דוגמה קטנה ומפתחות test): בנייה וחתימה של AAB
עם `aapt2` + `bundletool`, אימותו והכשלת AAB חתום במפתח אחר, לא חתום, עם בית אחד ששונה, עם רשומה שנוספה אחרי החתימה,
עם שני חותמים, וחבילה חתומה ש-`bundletool validate` דוחה; חבילת FULL רב-כרכית שנארזה בסקריפט האמיתי; ועל אמולטור אמיתי
(API 34, KVM): v2 באותו מפתח מותקנת מעל v1 עם `adb install -r` והנתונים שורדים; v3 במפתח אחר נדחית ב-
`INSTALL_FAILED_UPDATE_INCOMPATIBLE`. ה-APK האמיתי שפורסם מותקן, עולה, ונושא את טביעת האצבע של ה-keyring.
**נשאר לבעל המפתח:** אותה בדיקת עדכון עם ה-APK האמיתי חתום במפתח הייצור (אי אפשר לחתום מחדש עם מפתח בדיקה).

## Linux: אימות החבילות

| חבילה | חתימה מובנית | שלמות מאומתת באמצעות |
|---|---|---|
| RPM (`*.x86_64.rpm`, `*.aarch64.rpm`) | `rpmsign` במפתח ה-RPM הנפרד (`purpose: linux-rpm`) | `rpmkeys --checksig` ובנוסף `SHA256SUMS` החתום |
| DEB (`*-linux.deb`, `*-linux-arm64.deb`) | **אין.** apt סומך על מטא-דאטה חתומה של מאגר, ואוצריא אינה מפרסמת מאגר apt | `SHA256SUMS` + חתימת OpenPGP עליו + Attestation |
| `otzaria-linux-full*.tar.zst`, מסייע ההורדה (`tar.gz`), חבילות העדכון | אין | `SHA256SUMS` החתום, ה-SHA-256 שבמניפסט `otzaria-release-manifest.json`, Attestation |

**אימות RPM עם המפתח הציבורי בלבד:** מאגר rpm נקי, ייבוא המפתח, בדיקה, ובדיקת הטקסט ולא רק קוד היציאה:

```
db=$(mktemp -d); rpmkeys --dbpath "$db" --import <public-rpm-signing-key.asc>
rpmkeys --dbpath "$db" --checksig --verbose otzaria-*.rpm      # חייבת להופיע שורת "signature ... : OK"
```

חבילה **לא חתומה** מחזירה קוד יציאה 0 ופלט של גיבובים בלבד (`Header SHA256 digest: OK`): ללא שורת ה-signature היא לא מאומתת.
בדיקה אמיתית ב-Fedora 42 (x86_64 ו-aarch64) הראתה: חבילה חתומה במפתח A מאומתת; חתומה במפתח B, בלי מפתח, לא חתומה, ועם בית ששונה
בכותרת או ב-payload: נדחות; `dnf install` עם `localpkg_gpgcheck=1` דוחה את כולן. רשימת הקבצים, ההרשאות, ה-payload וגיבוב הכותרת
זהים בין החבילה החתומה ללא חתומה. בתים בראש הקובץ (ה-lead ורווח הריפוד של כותרת החתימה) אינם חלק מאף גיבוב ושינוי בהם אינו נתפס:
זה תכונה של פורמט RPM ולא של ההתקנה שלנו.

**ממצאים ממבחן ההתקנה בקונטיינרים נקיים** (`signing_install_linux.yml`, גרסה 0.9.98.3):

1. **ה-RPM שפורסם אינו ניתן להתקנה ב-Fedora 42** (`dnf` נכשל: `nothing provides libcurl.so.4(CURL_OPENSSL_4)`): נבנה על Debian ו-libcurl שלה מייצאת גרסת סמלים ש-Fedora אינה מספקת. בנוסף, rpm פרסם כ-`Provides` של המערכת את כל ~230 הספריות הפרטיות שבחבילה (libxml2, libunwind, libsqlite3, ...), ולכן `dnf` לא התקין את הספריות האמיתיות לחבילות אחרות (אחרי התקנת אוצריא, Xvfb נכשל ב-`libunwind.so.8: cannot open shared object file`). ולבסוף, `libGLESv2.so.2` נטענת עם dlopen ולכן אינה ב-Requires: באוצריא על Fedora מינימלי האפליקציה קורסת בעלייה (`Couldn't open libGLESv2.so.2`). תוקן: `tool/signing/linux/patch_rpm_spec.sh` (נקרא מ-`build_linux` אחרי הכנסת ה-WPE ולפני `rpmbuild`) לא מפרסם Provides מהתיקייה הפרטית, לא דורש את הספריות הפרטיות ואת גרסת הסמלים של libcurl, ומוסיף את `requires:` שב-`linux/packaging/rpm/make_config.yaml` (`libGLESv2.so.2()(64bit)`); `assert_rpm_private_libs.sh` מכשיל את הבנייה אם המסנן לא עבד. מוכח על אותו payload של 0.9.98.3 ארוז מחדש ב-`rpm 4.18` על debian:bookworm (כמו הבנייה האמיתית) ומותקן ב-Fedora: `dnf` פותר את כל התלויות, `ldd` נקי והאפליקציה עולה. הערה: מסנן שנכתב עם `\.` ו-`\(` לא עבד, כי מאקרו של rpm "אוכל" רמת backslash אחת; לכן התבניות כתובות עם `[.]` ו-`[(]`.
2. ה-DEB שפורסם מצהיר רק `libgtk-3-0, libsecret-1-0, libharfbuzz-icu0`; על Ubuntu 24.04 מינימלי חסרות `libcurl.so.4` ו-
   `libwayland-server.so.0`. רשימת התלויות הנוכחית ב-`linux/packaging/deb/make_config.yaml` כבר סוגרת את הפער (נבדק) והיא תיכנס בבנייה הבאה.
3. ההתקנה, ה-symlink `/usr/bin/otzaria`, ההרשאות, `otzaria info` ללא תצוגה, עלייה של ה-GUI תחת Xvfb, התקנה מחדש, הסרה והסרה מלאה
   (`apt purge`, `dnf remove`) ללא קבצים תועים: עברו ב-DEB (Ubuntu 24.04, Debian bookworm) וב-RPM, על x86_64 ועל aarch64.
4. `otzaria-linux-raw*` (ארטיפקט פנימי של Actions, לא נכס שחרור) מאבד הרשאות הרצה ו-symlinks בהעלאה/הורדה: צרכן שלו (בניית האינדקס
   ב-SeforimLibrary) חייב `chmod +x`, או שהארטיפקט צריך להיות tar.
5. עדכון Linux של התקנת חבילה (deb/rpm) הולך דרך מנהל החבילות (`pkexec apt/dnf install`, `lib/update/linux_installer.dart`); עדכון
   במקום של חבילת FULL/נייד מחליף את עץ היישום אטומית (`tool/updater/atomic_tree_swap.c`, `renameat2(RENAME_EXCHANGE)`): נבדק עם עץ
   אמיתי: הרשאות וקישורים נשמרים, אפשר לחזור אחורה בהחלפה נוספת, עדכון חסר או מערכת קבצים אחרת משאירים את ההתקנה כמות שהיא, וקורא
   שלא מפסיק לקרוא לא רואה עץ חסר או חצי-מוחלף.
