# KeyLauncher – לאנצ'ר למכשירי אנדרואיד מקשים

לאנצ'ר (מסך בית) בג'אווה לחבילת `com.example.keylauncher`, שנועד למכשירי אנדרואיד עם מקלדת פיזית / כפתורי ניווט (D-pad) – כולל מכשירי Android 4.4 (API 19).

## יכולות

- גריד אפליקציות עם ניווט באמצעות מקשים פיזיים וסימון פוקוס ברור
- תיקיות, שינוי שם, הסתרה, הסרה והעברת פריטים בפריסה
- תמיכה בווידג'טים של אנדרואיד דרך `AppWidgetHost`
- חיפוש אפליקציות (`AppSearchDialog`)
- מצב עכבר וירטואלי (`MouseSettings`)
- שמירה מתמשכת של פריסת שולחן העבודה (`DesktopLayoutManager`, `DesktopSerializer`)
- מסך הגדרות (`SettingsActivity`): הגדרות שולחן עבודה, תצוגה, מקשים, תיקיות, וידג'טים, עכבר וגיבוי

## מבנה

| רכיב | תפקיד |
|---|---|
| `MainActivity` | מסך הבית, טעינת אפליקציות, ניווט מקשים |
| `AppLoader`, `LauncherAdapter`, `LauncherItem` | טעינת וציור רשימת האפליקציות והפריטים |
| `DesktopLayoutManager`, `DesktopSerializer`, `DesktopItem` | ניהול ושמירת פריסת השולחן |
| `SettingsManager` + `*Settings` | שכבת העדפות מודולרית (תצוגה, מקשים, תיקיות, וידג'טים, עכבר, גיבוי) |

## בנייה

ה-workflow `.github/workflows/main.yml` מריץ `gradle assembleDebug` ומעלה את ה-APK כ-Artifact. אפשר גם לפתוח את הפרויקט ב-Android Studio.
