# שיעור 7 — ד9: שאלות

**ד6: האפליקציה עבדה כשה-image של backend היה שבור?**
כן. ה-pod החדש של backend נתקע ב-`ErrImageNeverPull`, אבל ה-pods הישנים המשיכו לרוץ, והאפליקציה המשיכה לעבוד כרגיל.

**1. מה ההבדל בין chart ל-release?**
chart הוא החבילה, התבנית: התיקייה `helm/shoplist` עם `Chart.yaml`, `values.yaml` והתבניות. release הוא התקנה אחת של ה-chart ב-cluster, עם שם וערכים משלה. בשיעור, `shop` ב-namespace `shop` הוא release של ה-chart `shoplist`, ובבונוס `shop2` הוא release שני מאותו chart בדיוק.

**2. למה הסרנו את `namespace.yml` מה-chart, ומה מחליף אותו?**
כי ה-namespace לא אמור להיות כתוב בתוך ה-chart: כל release בוחר אותו בזמן ההתקנה, עם `-n`. במקום הקובץ, בכל תבנית כתוב `{{ .Release.Namespace }}`, ואת ה-namespace עצמו יוצר הדגל `--create-namespace`.

**3. מאיפה הגיעו כל שאר הערכים ב-`values-big.yaml`, למשל `nodePort`?**
מ-`values.yaml` של ה-chart. Helm תמיד מתחיל מ-`values.yaml`, וכל קובץ שמעבירים עם `-f` דורס רק את הערכים שכתובים בו. כל מה שלא כתוב ב-`values-big.yaml` נשאר כמו בברירת המחדל, כולל `nodePort: 30080`.

**4. בד6, למה האפליקציה עבדה גם עם image שבור?**
בגלל ה-rolling update וה-readinessProbe משיעור 6. ה-Deployment לא מוחק את ה-pods הישנים לפני שה-pods החדשים מוכנים. ה-pod החדש לא עלה בכלל, אז ה-readinessProbe שלו לא עבר, וה-Service המשיך לשלוח בקשות רק ל-pods הישנים והתקינים.

**5. למה אחרי ה-rollback יש 4 revisions ולא 2?**
Helm לא מוחק היסטוריה. rollback הוא פעולה חדשה: הוא לוקח את ההגדרות של revision 2 ומתקין אותן שוב בתור revision 4. כך רואים בהיסטוריה את כל מה שקרה, כולל הנפילה והחזרה, ואפשר לחזור גם ל-revision 3 אם רוצים.

**6. מה היה קורה למוצרים בד7 בלי `helm.sh/resource-policy: keep`?**
`helm uninstall` היה מוחק את ה-PVC יחד עם כל שאר המשאבים, ואיתו את כל הנתונים של postgres. בהתקנה מחדש היה נוצר PVC חדש וריק, ושלושת המוצרים היו נעלמים.

**7. חברה כתבה `{{ .Values.backend.replica }}`. מה קרה, ואיך מגלים?**
Helm לא מוצא את המפתח ומחזיר ערך ריק, בלי שגיאה. התוצאה היא `replicas:` בלי מספר, ו-Kubernetes מתייחס לזה כברירת המחדל, pod אחד, בלי קשר למה שכתוב ב-`values.yaml`. מגלים את זה עם `helm template`: רואים שורת `replicas:` ריקה. גם `--set backend.replicas=3` לא ישנה כלום, וזה רמז נוסף.

**8. מה קורה ל-postgres מעל 512Mi זיכרון, ומעל ליבה אחת של CPU?**
מעל 512Mi זיכרון, ה-container נהרג (`OOMKilled`) ו-Kubernetes מפעיל אותו מחדש. מעל ליבה אחת של CPU, הוא לא נהרג, אלא מואט (throttling): הוא מחכה בתור ומקבל רק את החלק שלו. ההבדל: אפשר "לקחת בחזרה" זמן CPU פשוט על ידי המתנה, אבל זיכרון שכבר נתפס אי אפשר לקחת בחזרה בלי להרוג את התהליך.

**9. למה הגיבוי הוא CronJob ולא Deployment?**
גיבוי הוא משימה שרצה ונגמרת, בזמן קבוע. CronJob יוצר Job בכל פעם שהשעה מגיעה, וה-Job מסתיים ב-`Completed`. אם הייתי כותבת אותו כ-Deployment, ה-pod היה מסיים את הגיבוי, וה-Deployment היה רואה שהוא "נפל" ומקים אותו שוב, שוב ושוב: גיבויים בלי הפסקה, כל הזמן ולא פעם בלילה, וה-pod נכנס ל-`CrashLoopBackOff`.

## בונוס ד10 — שתי ShopList

הפקודה להתקנה השנייה:

```shell
helm install shop2 ./helm/shoplist -n shop2 --create-namespace --set frontend.nodePort=30081
```

כל release ב-namespace משלו, עם PVC משלו, ולכן לכל אחת מוצרים משלה. הדלת `nodePort` חייבת להיות שונה, כי היא אחת לכל ה-cluster.
