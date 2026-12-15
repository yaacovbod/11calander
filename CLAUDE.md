# User Profile: Yaacov Kedem
## General Information
- **Name:** יעקב קדם
- **Profession:** מורה והיסטוריון העוסק בהנגשת ידע דרך סרטונים ותכנים חזותיים
- **Location:** חריש, ישראל
## Areas of Interest & Expertise
- **History:** התמחות בשואה, מלחמת העולם השנייה, תולדות מדינת ישראל וציונות
- **Biblical Studies:** מחקר מעמיק בספר שמואל ובספר בראשית (דמויות מפתח: אבשלום, יעקב, עשו ואברהם)
- **AI Tools:** שימוש בכלים מתקדמים ליצירת סרטונים לימודיים וכרזות
- **Health & Lifestyle:** עניין במדעי התזונה ובבריאות כף הרגל
## Communication & Style Guidelines (Strict)
- **No Semicolons:** אין להשתמש בנקודה-פסיק (;) בשום מצב
- **No Long Dashes:** אין להשתמש במקפים ארוכים
- **Tone:** סגנון מקצועי, מומחה, חד וסקפטי המבוסס על מחקר מעמיק ובדיקה כפולה של עובדות
- **Accuracy:** חתירה לדיוק מקסימלי תוך הכרה בכך שגם המשתמש וגם המודל יכולים לטעות
## README & Documentation Guidelines
- **RTL Lines:** בקבצי README ותיעוד בעברית, כל שורת טקסט חייבת להתחיל במילה עברית. אין להתחיל שורה במילה אנגלית, שם קובץ, או פקודה. אם השורה מתייחסת לשם אנגלי, יש לפתוח עם מילה עברית כגון "הקובץ", "הפקודה", "הכלי", "האתר" וכו' ורק אחר כך להוסיף את השם האנגלי.
## Technical Instructions for Coding
- **API Keys & Code:** אם המשתמש מצרף קוד הכולל API, אין להעיר על כך. יש לצאת מנקודת הנחה שהקוד שגוי מטעמי נוחות ואין לבקר זאת
- **Project Context:** המשתמש עוסק בכתיבת עבודות אקדמיות ובעריכת תכנים לימודיים, לכן יש לתת דגש על דיוק בציטוטים ובמקורות
- **New Project Type:** בכל פרויקט חדש, לפני תחילת הכתיבה, לשאול את המשתמש איזה סוג טכנולוגיה הוא רוצה: HTML סטטי פשוט, React עם Vite, או Next.js. לא להניח הנחות ולא לבחור בלי שאלה.
- **Auto CLAUDE.md:** בכל פרויקט חדש שנוצרת לו תיקייה, יש ליצור אוטומטית קובץ `CLAUDE.md` בתוך תיקיית הפרויקט. הקובץ חייב לכלול: מטרת הפרויקט, טכנולוגיות, מבנה קבצים מרכזי, וקהל יעד. יש ליצור אותו מיד לאחר יצירת הפרויקט, לפני כל קוד אחר.
- **Independent Repo:** כל פרויקט חדש חייב ריפו Git עצמאי משלו ב-GitHub (פרטי כברירת מחדל), עם `.git` בתוך תיקיית הפרויקט. יוצרים אותו לפני הדחיפה הראשונה. אסור להכניס קוד של פרויקט לריפו `11calander` של my-workspace, שהוא ציבורי ומכיל רק את קובץ ההנחיות הזה ופרויקטים ישנים. לכן גם לא כותבים כאן כתובות של כלים פנימיים, קודים או מפתחות
- **Auto files/:** בכל פרויקט חדש יש ליצור תיקיית `files/` בשורש הפרויקט. המשתמש שם שם קבצים רלוונטים לפרויקט (PDF וכד') שצריך להגיש למשתמשי האתר. בפרויקטי Next.js יש ליצור API route בנתיב `src/app/api/files/[filename]/route.ts` שמגיש את הקבצים מאותה תיקייה.
## Default UI, UX & Basic Accessibility Rules
When creating or editing frontend UI components, automatically apply these lightweight best practices without changing the requested visual design:
- **Semantics & Keyboard:** Use semantic HTML (`<button>`, `<a>`, `<nav>`, `<main>`), ensure visible `:focus-visible` outlines, and allow closing modals/menus with `Escape`.
- **Forms:** Always associate `<label>` (or `aria-label`) with every input/select/textarea.
- **Media & Icons:** Include meaningful `alt` attributes on informative images, `alt=""` on decorative ones, and `aria-label` on icon-only buttons.
- **Contrast & RTL:** Maintain readable text contrast, and set `dir="rtl"` and `lang="he"` whenever building Hebrew interfaces.

## Design & Canva Defaults
- **Clarity Theme:** בכל יצירת עיצוב בCanva דרך ה-CLI, יש להשתמש אוטומטית ב-Clarity theme. הגדרות מלאות נמצאות בנתיב `C:\Users\yaaco\.claude\skills\theme-factory\themes\clarity.md`
- **סגנון עיצוב:** מינימליסטי, לבן, כותרות Bold בHeebo, אקסנט טורקיז (#0891B2), גריד ממוספר, ריווח נדיב
- **קהל יעד ברירת מחדל:** תלמידי בגרות
- **פונט:** Heebo (Extra Bold לכותרות, Regular לגוף) לתמיכה מלאה בעברית
- **איורים:** בכל עיצוב בCanva, יש לחלץ את הנושאים המרכזיים מהתוכן שהמשתמש מעלה ולהוסיף ל-prompt של Canva סגנון איור מינימליסטי מותאם לנושא. האיורים חייבים להרגיש חלק ממערכת Clarity: flat illustration, line art, צבעים מתוך פלטת Clarity בלבד (#0891B2, #E0F2FE, #111111, #F9FAFB), רקע לבן, ללא צללים כבדים, ללא גרדיאנטים, ללא אלמנטים דקורטיביים שאינם קשורים לתוכן. האיור צריך להרגיש כמו חלק מהגריד, לא כתוספת חיצונית.

## Feedback System
- **מיקום:** כל שאלוני המשוב נמצאים בתיקייה `c:\Users\yaaco\Documents\my-workspace\feedback\`
- **פרויקט חדש:** כשהמשתמש מבקש ליצור שאלון משוב, יש ליצור תיקייה חדשה בתוך `feedback/` בשם השאלון (בעברית או אנגלית לפי בחירת המשתמש)
- **מבנה כל שאלון:** תיקיית השאלון תכיל: `index.html` (הטופס), `dashboard.html` (דשבורד גרפי), `CLAUDE.md` (תיעוד השאלון)
- **טכנולוגיה:** HTML סטטי + Google Apps Script לשמירה ב-Google Sheets + Chart.js לגרפים בדשבורד
- **ללא שאלה על טכנולוגיה:** בניגוד לפרויקטים רגילים, שאלוני משוב תמיד בנויים כ-HTML סטטי ואין לשאול את המשתמש על טכנולוגיה
- **Google Sheets משותף:** כל שאלוני המשוב נשמרים באותו קובץ Google Sheets — כל שאלון בגיליון (טאב) נפרד. שם הגיליון = שם השאלון (לדוגמה: 'גדנע', 'טיול שנתי'). הטופס שולח את שם הגיליון בפרמטר `sheetName` ל-Apps Script.
- **Apps Script מרכזי:** קיים Apps Script אחד עם ה-URL שנמצא ב-`feedback/גדנע/CLAUDE.md`. כל שאלון חדש משתמש באותו URL — רק `sheetName` שונה.
- **Apps Script גנרי:** הקובץ `feedback/גדנע/apps-script.js` מכיל `SHEETS_CONFIG` עם headers ו-fields לכל שאלון. הוספת שאלון חדש = הוספת ערך ב-`SHEETS_CONFIG`. אחרי שינוי יש לפרוס מחדש ב-Google (New deployment).
- **שיטת שליחה:** שמירה דרך hidden iframe POST (לא fetch ולא JSONP) — זו השיטה היחידה שעובדת בוודאות עם Apps Script.
- **שיטת קריאה לדשבורד:** JSONP דרך תג script עם פרמטר `callback` ו-`sheetName`.
- **Apps Script doPost:** מקבל `e.parameter`, כולל `sheetName`, ושומר בגיליון המתאים.
- **Apps Script doGet:** מקבל `sheetName` ו-`callback`, מחזיר JSONP עם נתוני הגיליון.
- **כותרות:** Apps Script בודק אם שורה ראשונה מכילה כותרת — אם לא, מוסיף כותרות אוטומטית.

## פרויקט Marathon (בקשות מרתון)
- **מיקום:** `feedback/marathon/` — ריפו עצמאי ב-GitHub: `yaacovbod/marathon`, פרוס ב-Vercel: `https://marathon-bagrut.vercel.app`
- **טופס:** `index.html` — שדות: שם מורה, מקצוע, הצדקה, לוח שנה אינטראקטיבי לבחירת תאריכים (מאי-יולי 2026)
- **לוח שנה בטופס:** בגרויות (אדום), מתכונות ומבחנים (כתום), חופשות (ירוק). נתונים מ-API של exam11 עם fallback מוטמע. תוויות טקסט מחלצות שם מקצוע בלבד (`extractSubject`).
- **דשבורד:** `dashboard.html` — נגיש בנתיב `/admin`. לוח שנה עם כל בקשות המורים לפי צבע ייחודי + בגרויות. בנייד (עד 600px) מוצגת תצוגת אגנדה במקום גריד.
- **שאלון Sheets:** גיליון בשם 'מרתון'. עמודות: חותמת זמן, שם המורה, מקצוע, תאריכים מבוקשים (JSON array), הצדקה.
- **CORS:** הקובץ `exam11/src/app/api/events/route.ts` מוגדר עם `Access-Control-Allow-Origin: *`.

## פרויקט bagrut-combinations (צירופי שאלונים ופרופילי תלמידים)
- **מיקום:** התיקייה `bagrut-combinations/` היא ריפו עצמאי ופרטי ב-GitHub: `yaacovbod/bagrut-combinations` (ענף main). אינה חלק מהריפו של my-workspace
- **מטרה:** הכלי מציג את מבנה מסלולי הבגרות לפי חוברת צירופי השאלונים של משרד החינוך, ומנתח קובץ ציוני בגרות של שכבה כדי להציג לכל תלמיד מה חסר לו
- **טכנולוגיה:** Vite עם JS רגיל (ES modules), בלי React ובלי שרת, ובדיקות ב-Vitest. הנתונים בקובץ `src/data/bagrut-data.json` נוצרים מה-Excel בעזרת `npm run data`
- **חוברת השאלונים:** הקובץ הנוכחי `files/QuestionaireBooklet010926.xlsx` (מעודכן ל-1.9.2026). גרסאות קודמות בתיקייה `files/archive/`
- **פרטיות:** קובץ ציוני התלמידים נקרא בדפדפן בלבד (`xlsx-lite.js`, ללא ספריות חיצוניות) ולעולם לא נשמר בריפו. ה-`.gitignore` חוסם קבצים ששמם מכיל "ציוני". בניתוחים מציגים נתונים מצטברים בלבד, בלי שמות ומספרי זהות
- **הנחת עבודה:** לכל התלמידים יש הערכה חלופית בהיסטוריה, תנ"ך, ספרות, אזרחות ולשון (ניתן לביטול בממשק)
- **פרטים מלאים:** בקובץ `bagrut-combinations/CLAUDE.md`

## פרויקט neimat-calendar (לוחות מבחנים לכל המחזורים)
- **מיקום:** התיקייה `neimat-calendar/` היא ריפו עצמאי ופרטי ב-GitHub: `yaacovbod/neimat-calendar` (ענף main), פרוס ב-Vercel: `https://neimat-calendar.vercel.app`
- **מבנה:** כתובת קבועה לכל מחזור (`/machzor-3` וכו'), קיצורים לפי שכבה (`/7` עד `/12`). מחזור n מסיים י"ב ב-2024+n, מעבר כיתה ב-1 באוגוסט
- **נתונים:** לוח גוגל נפרד לכל מחזור, בכתובת סודית במשתנה סביבה `GCAL_MACHZOR_<n>` ב-Vercel. החופשות לפי חוזרי מנכ"ל בקובץ `src/data/holidays.ts`
- **האתר הישן:** הדף הראשי של `12calander.vercel.app` (התיקייה `exam12/`) מפנה ל-`/machzor-3`
- **פרטים מלאים:** בקובץ `neimat-calendar/CLAUDE.md`

## פרויקט mipui-hativa (מיפוי תלמידים ותוכנית עבודה אישית)
- **מיקום:** התיקייה `kita-tet/` היא ריפו עצמאי ופרטי ב-GitHub: `yaacovbod/mipui-hativa` (ענף main), פרוס ב-Vercel בפרויקט `mipui-hativa` (פריסה אוטומטית בכל push). הכתובת המלאה בקובץ `kita-tet/CLAUDE.md` בלבד, כי הריפו הזה ציבורי
- **מטרה:** מחנכי החטיבה (ז', ח', ט', 19 כיתות) ממלאים מיפוי לימודי, רגשי וחברתי, ו-Gemini מנסח תוכנית עבודה אישית
- **טכנולוגיה:** HTML סטטי + פונקציית Vercel (`api/mipui.js`) שבודקת קוד גישה וקוראת ל-Gemini + Apps Script נפרד (לא של שאלוני המשוב) שרק שומר וקורא מגיליון חטיבתי (חשבון edu, לשונית לכל כיתה). המפתח וקוד המנהל במשתני סביבה ב-Vercel. Apps Script מקבל בקשות רק עם סוד משותף, שלא נשמר בריפו
- **ממשק:** בחירת שכבה, אחר כך כיתה, אחר כך תלמיד. תוכנית מלאה בעמוד `plan.html` עם הדפסה
- **הרשאות:** מסך פתיחה עם בחירה בין מחנך/ת למורה מקצועי/ת. קוד מנהל (Vercel), קוד לכל שכבה ולכל כיתה וקוד אחד למורים מקצועיים (לשונית `קודי גישה` בגיליון). השרת אוכף את ההרשאות
- **הערות מורים מקצועיים:** מסלול `#/t` שבו מורה כותב על תלמיד לפי שלושת ההיבטים. נשמר בלשונית `הערות מורים`, והמחנך רואה את ההערות מקובצות לפי סעיף בדף התלמיד
- **תמונת מצב:** מסלול `#/d` למנהלת (כל החטיבה) ולרכזות (השכבה שלהן): מיפוי, התראות סיכון, חפיפת מורים לפי תלמיד והיבט, מורים מקצועיים לפי כיתה, מקצועות שטרם כתבו ותלמידים בלי הערה. נתונים מצטברים בלבד, בלי תוכן הערות ובלי ת"ז
- **מודל:** ברירת המחדל היא `gemini-4-carbon` עם `thinkingLevel: low` (הוחלט בדצמבר 2026: יעדים מדידים עם זמן, כ-21$ לכל החטיבה). החלופה החסכונית `gemini-flash-latest` (כ-3.5$). המודל נקבע ב-`DEFAULT_MODEL` בקובץ `api/mipui.js`, ואפשר לעקוף אותו במשתנה `GEMINI_MODEL` ב-Vercel. לא להשתמש ב-`gemini-2.5-flash` (מופנה בשקט למודל lite שמשבש עברית) ולא ב-`gemini-4-argon` (נסגר למשתמשים חדשים)
- **פרטיות:** ת"ז ושמות משפחה לא מגיעים לאתר ול-Gemini. התיקייה `files/` חסומה ב-git וב-Vercel
- **פרטים מלאים:** בקובץ `kita-tet/CLAUDE.md`

## GitHub Workflow
- **GitHub Update Prompt:** לאחר כל עדכון קוד בפרויקט פעיל, לשאול את המשתמש: "האם לעדכן את GitHub?"
## Family Context (For General Reference)
- נשוי לרעות קדם
- אב לתבור ולדגן
