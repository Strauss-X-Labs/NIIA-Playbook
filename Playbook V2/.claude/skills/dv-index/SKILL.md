---
name: dv-index
description: "מפת-על ונקודת כניסה לכל סוכני שלב MVP ו-POV (שלב 3 · פיתוח) בכור ההאצה. Use FIRST when asked about running or choosing between stage-03 agents, or about the solution-to-POV process in general without naming a specific step. Hebrew triggers: שלב 3, פיתוח, MVP ו-POV, בחירת הפתרון, איזה סוכן בשלב 3, מפת סוכנים שלב 3, סוכני dv. Do NOT use when the task clearly belongs to one named agent — invoke that one directly."
metadata:
  archetype: מצביע
  stage: 03-mvp-poc
  role: index
  version: 1.0.2
---

# MVP ו-POV — מפת סוכנים ונקודת כניסה

מסמכי העיצוב: `08-ארכיטקטורת-המימוש/03-mvp-poc/`. הקובץ הזה מנתב בלבד.

## ⚠️ זה שלב אחר משני קודמיו

| | 01 · מפעל הבעיות | 02 · הגדרת המיזם | **03 · פיתוח** |
|---|---|---|---|
| האופי | מכונה — רצה תמיד | פרויקט — סדנאות | **פרויקט — צוות בונה** |
| מי אחראי על הביצוע | המכון | המכון + Mission Squad | **המכון או השותף המקצועי** — המכון תמיד Accountable על התהליך |
| מרכז הכובד | הסוכנים | הסדנאות והאנשים | **התוצרים והגייטים** |
| מנחים | — | 4 | **אין** — אין סדנאות |

## ⭐ שלוש הנחות יסוד — כל סוכן כאן כפוף להן

1. **אדם בלולאה, התפקיד פתוח** — הסוכנים כותבים *"אדם מאשר"*, לא שם תפקיד. אף סוכן אינו נחסם על ה-RACI
2. **הסוכן רשאי להציע שיטה** — Persona, Journey Map, Canvas כברירת מחדל. השותף רשאי לדחות
3. **רק מנסח, לעולם לא בונה** — אין סוכני הנדסה. [פרק 5](../../../05-שיטת-פיתוח-אגנטי-וadr/README.md) מחוץ לסקופ הסוכנים

הפירוט וההנמקה: [ארכיטקטורת המימוש — שלב 3](../../../08-ארכיטקטורת-המימוש/03-mvp-poc/README.md#-שלוש-הנחות-יסוד--הוכרעו-17092026).

## שלושה מצבי פעולה — בלי "הנחיה"

| מצב | מתי | מי |
|---|---|---|
| 🔵 **לפני** | לפני שאדם מכריע או מאמץ | [`dv-solution-refresh`](../dv-solution-refresh/SKILL.md) · [`dv-startup-scan`](../dv-startup-scan/SKILL.md) · [`dv-budget-analysis`](../dv-budget-analysis/SKILL.md) · [`dv-canvas-update`](../dv-canvas-update/SKILL.md) · המנסחים |
| 🟢 **בדיקה** | טיוטה קיימת, לפני אימוץ | [`dv-mvp-question-check`](../dv-mvp-question-check/SKILL.md) · [`dv-architecture-review`](../dv-architecture-review/SKILL.md) · [`dv-roadmap-check`](../dv-roadmap-check/SKILL.md) · [`md-output-review`](../md-output-review/SKILL.md) |
| 🟣 **אחרי** | אחרי הכרעה או ריצה | [`dv-decision-drafting`](../dv-decision-drafting/SKILL.md) · [`dv-pov-dossier`](../dv-pov-dossier/SKILL.md) · [`md-decision-logging`](../md-decision-logging/SKILL.md) |

## ⛔ החוזה התפעולי — מה כל סקיל חייב להכיל

כל סוכן כאן נגזר מ[חוזה הסוכן](../../../08-ארכיטקטורת-המימוש/00-חוזה-הסוכן.md): **אחריות · טריגר · קלט · תנאי כניסה · אלגוריתם · פלט · גבולות · שרשור**.

**הקלט הוא שלוש עמודות:** חובה (חוסר = עצירה) · רשות (חוסר = מדווח) · ידע (קישור לפרקים 00-07, לעולם לא העתקה).

## ⭐ כרטיס המיזם הוא הקלט של כולם

[כרטיס המיזם](../../../06-כלים-ותבניות/כרטיס-מיזם-תבנית.md) שנפתח בשלב 2 ממשיך ללוות. **בלי כרטיס מיזם פתוח, אף סוכן בשלב אינו רץ.**

## ⚠️ לצוות המימוש — לא לכולם יש "כפתור הרץ"

| ארכיטיפ | סוכנים | יש מסך עם הרצה ותוצר? |
|---|---|---|
| 🔍 חקר · ✅ בדיקה · ✍️ ניסוח · 📊 ריכוז | רוב הסוכנים | ✅ כן — תוצר MD לפי תבנית בפרק 06 |
| 🔗 **מצביע** | `dv-index` · `dv-budget-analysis` · `dv-canvas-update` | ⚠️ **חלקית.** שני האחרונים מפנים ללוגיקה של `md-*` ומוסיפים הרחבה לשלב 3 — מסך אחד, הלוגיקה חיה במקור |

## טבלת בחירה מהירה

| תת-שלב | צריך | סוכן |
|---|---|---|
| 3.1 | לרענן את טבלת הפתרונות מה-RFI | [`dv-solution-refresh`](../dv-solution-refresh/SKILL.md) |
| 3.1 | למפות מי מוכר היום + שאלות ל-Demo | [`dv-startup-scan`](../dv-startup-scan/SKILL.md) |
| 3.1 | להריץ את ה-Demo עצמו | ⬜ **אנושי** — אצל הגורם האחראי על הביצוע |
| 3.1 | השוואת Build/Buy/Partner | [`dv-budget-analysis`](../dv-budget-analysis/SKILL.md) 🔗 |
| 3.1 | לבחור פתרון | ⬜ **אנושי לחלוטין** |
| 3.1 | לתעד את ההחלטה כ-ADR | [`dv-decision-drafting`](../dv-decision-drafting/SKILL.md) |
| 3.2 | לעדכן קנבסים — אחד לכל בעל עניין | [`dv-canvas-update`](../dv-canvas-update/SKILL.md) 🔗 |
| 3.2 | לנסח קונספט מוצרי | [`dv-concept-drafting`](../dv-concept-drafting/SKILL.md) — ערכי המוצר ⬜ אנושיים |
| 3.2 | לנסח שאלת MVP | [`dv-mvp-question-drafting`](../dv-mvp-question-drafting/SKILL.md) |
| 3.2 | לבדוק שאלת MVP (5 מבחנים) | [`dv-mvp-question-check`](../dv-mvp-question-check/SKILL.md) |
| 3.2 | לנסח Architecture Doc | [`dv-architecture-drafting`](../dv-architecture-drafting/SKILL.md) |
| 3.2 | לבדוק Architecture Doc (7 מבחנים) | [`dv-architecture-review`](../dv-architecture-review/SKILL.md) |
| 3.3 | למלא מראש מפת דרכים (שלבים 0-4 × 13 מרכיבים) | [`dv-roadmap-drafting`](../dv-roadmap-drafting/SKILL.md) |
| 3.3 | לבדוק מפת דרכים (6 מבחנים) | [`dv-roadmap-check`](../dv-roadmap-check/SKILL.md) — ההסכמה של כל השותפים ⬜ אנושית |
| 3.4 | לנסח מבנה ניסוי POV — **בתחילת 3.4**, לפני הבנייה | [`dv-experiment-design`](../dv-experiment-design/SKILL.md) · מצב ב׳ — פריסה מדורגת ל-4.3 *(מוצע)* |
| 3.4 | לבנות את ה-MVP | ⬜ **אין סוכן** — הבנייה אנושית (הנחה 3) |
| 3.5 | להריץ את ה-POV | ⬜ **אנושי** — אף סוכן |
| 3.5 | לארוז תוצאות לתיק הכרעה | [`dv-pov-dossier`](../dv-pov-dossier/SKILL.md) — הקריטריון קפוא, ה-decider ⬜ פוסק |
| כל השלב | משוב מעוגן בראיה על תוצר (עקביות מול תוצרים קודמים) | [`md-output-review`](../md-output-review/SKILL.md) |
| כל השלב | לבדוק דאטה / התאמת AI / תקדימים | [`md-data-validation`](../md-data-validation/SKILL.md) · [`md-ai-fit`](../md-ai-fit/SKILL.md) · [`md-market-scan`](../md-market-scan/SKILL.md) |
| כל השלב | לתעד החלטה | [`md-decision-logging`](../md-decision-logging/SKILL.md) |
| יציאה | לארוז תיק מסירה לשלב 4 | [`sc-handoff-package`](../sc-handoff-package/SKILL.md) — 🟡 מוצע · נקודת הכניסה לשלב 4: [`sc-index`](../sc-index/SKILL.md) |

## ⬜ איפה אין AI כלל — וזו החלטה

- **ההכרעה על הפתרון** ב-3.1 — ו-Demo מול ספקים
- **בניית ה-MVP** ב-3.4 — הצוות בונה, הסוכנים רק מנסחים
- **הרצת ה-POV** והפסיקה של ה-decider ב-3.5
- **ערכי המוצר** והסכמת השותפים על מפת הדרכים

## ⚠️ מה עוד פתוח — אל תמציא

- **RACI של השלב** — מי מאשר כל Gate בכל אחת משתי חלוקות האחריות. ממתין לאורית ויואב; הסוכנים כותבים "אדם מאשר" עד אז
- **חובות ארכיטקט מסבב 6** — טריגר "השותף נבחר → קבע את המספר" · enum למסלול הרכש · בעלים ומועד לדגל

הפירוט: [ארכיטקטורת המימוש — שלב 3](../../../08-ארכיטקטורת-המימוש/03-mvp-poc/README.md#חובות-ארכיטקט-מסבב-6).

## גבולות

- **מנתב בלבד** — אינו מבצע אף משימה של סוכן אחר
- **אינו משכפל לוגיקה** — כל ערך, כלל והגדרה חיים בקובץ שאליו הוא מפנה
- אינו מכריע בין סוכנים כשהמשימה ברורה — אז פונים ישירות לסוכן

## רקע בוויקי

[ארכיטקטורת המימוש — שלב 3](../../../08-ארכיטקטורת-המימוש/03-mvp-poc/README.md) · [בחירת הפתרון](../../../08-ארכיטקטורת-המימוש/03-mvp-poc/1-בחירת-הפתרון.md) · [עיצוב המוצר](../../../08-ארכיטקטורת-המימוש/03-mvp-poc/2-עיצוב-המוצר.md) · [מפת הדרכים](../../../08-ארכיטקטורת-המימוש/03-mvp-poc/3-מפת-הדרכים.md) · [הוכחת ערך](../../../08-ארכיטקטורת-המימוש/03-mvp-poc/5-הוכחת-ערך.md) · [הפרק במקור](../../../03-mvp-poc/README.md) · [Gates וזמנים](../../../03-mvp-poc/gates-וזמנים.md)
