# שיעור 9 — ד6: שאלות

**1. למה ה-pipeline ב-GitHub לא יכול להריץ `helm upgrade` על ה-cluster שלי?**
ה-runner של GitHub רץ בענן, וה-cluster שלי רץ ב-Docker Desktop במחשב בבית, מאחורי הנתב, בלי כתובת שאפשר להגיע אליה מהאינטרנט. וגם אם היה אפשר, הייתי צריכה לשמור ב-GitHub מפתח עם הרשאות מלאות ל-cluster, וזה מסוכן. ב-GitOps הכיוון הפוך: Argo CD, מתוך ה-cluster, מושך את השינויים מ-Git.

**2. מה ההבדל בין Sync status ל-Health status? דוגמה ל-Synced וגם Degraded.**
Sync status עונה על השאלה "האם מה שב-cluster זהה למה שכתוב ב-Git?". Health status עונה על השאלה "האם מה שרץ באמת עובד?". דוגמה: ב-`values-registry.yaml` כתובה תגית שלא קיימת ב-`ghcr.io`. Argo CD החיל בדיוק את מה שכתוב, אז הוא Synced, אבל ה-pods תקועים ב-`ImagePullBackOff`, אז ה-Health הוא Degraded.

**3. למה `helm list -n shop` ריק, למרות ש-ShopList רץ?**
Argo CD לא מריץ `helm install`. הוא משתמש ב-Helm רק כדי לייצר את ה-YAML (כמו `helm template`), ומחיל את התוצאה בעצמו. לכן Helm לא שומר release ב-cluster, ו-`helm list` לא רואה כלום. מי שמנהל את ShopList עכשיו זה Argo CD, לא Helm.

**4. מה היה קורה בד4 בלי `selfHeal`?**
ה-`kubectl scale` היה נשאר: 4 pods של stats. Argo CD היה מסמן את האפליקציה כ-OutOfSync, כי ב-Git כתוב 2, אבל לא היה מתקן לבד. המצב היה נשאר כך עד שמישהי לוחצת SYNC, או עד השינוי הבא ב-Git.

**5. למה חוזרים אחורה עם `git revert`, ולא עם `helm rollback` או הכפתור ב-Argo CD?**
כי Git הוא מקור האמת. `helm rollback` לא קיים כאן (אין release של Helm), וחזרה דרך הכפתור משנה רק את ה-cluster: עם סנכרון אוטומטי, Argo CD יחזיר מיד את מה שכתוב ב-Git, והחזרה תתבטל. `git revert` משנה את Git עצמו, נשאר בהיסטוריה עם הסבר מי ומתי, ו-Argo CD מסנכרן אליו.

**6. ה-job של deploy עושה push. למה זה לא מפעיל את ה-pipeline שוב, בלולאה?**
GitHub לא מפעיל workflows מאירועים שנוצרו עם `GITHUB_TOKEN`, בדיוק כדי למנוע לולאות כאלה. ה-push של ה-bot נעשה עם ה-token הזה, ולכן לא נוצרת ריצה חדשה.

**7. למה ה-job של deploy צריך `needs: build`?**
כדי שהתגית החדשה תיכתב ל-Git רק אחרי ששלושת ה-images כבר נמצאים ב-`ghcr.io`. בלי זה, deploy יכול לרוץ במקביל ל-build ולכתוב תגית שעוד לא קיימת. Argo CD יסנכרן מיד, וה-pods ייכשלו ב-`ImagePullBackOff`. ואם ה-build נכשל, תיכתב ל-Git תגית שלא תהיה קיימת לעולם.

**8. "מה רץ עכשיו ב-cluster?" איך עונים בלי `kubectl`?**
מסתכלים ב-Git: ב-`helm/shoplist/values-registry.yaml` כתובה התגית שרצה, וה-commit האחרון מסוג `Deploy <תגית>` אומר מתי היא נכנסה ומאיזה commit של קוד. אפשר גם להסתכל באתר של Argo CD, שמראה שהאפליקציה Synced ל-commit מסוים, ואת כל ההיסטוריה ב-HISTORY AND ROLLBACK.
