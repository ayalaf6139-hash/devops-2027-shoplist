# שיעור 6 — ד10: שאלות

**1. למה `-t shoplist-backend:local` ולא השמות ש-Compose נתן? ומה בלי `imagePullPolicy: Never`?**
השמות ש-Compose נותן (`docker-backend`) תלויים בשם התיקייה של הפרויקט, ואין להם תגית קבועה (רק `latest`). שם ותגית שבחרנו בעצמנו קבועים וברורים, ולא משתנים אם התיקייה משנה שם. בלי `imagePullPolicy: Never`, ועם תגית כמו `local`, Kubernetes ינסה להוריד את ה-image מ-Docker Hub, לא ימצא אותו, וה-pod ייתקע ב-`ErrImagePull` ואחר כך ב-`ImagePullBackOff`.

**2. פענוח `POSTGRES_PASSWORD` מה-Secret, ומה זה אומר על האבטחה?**
הרצתי:

```shell
kubectl get secret postgres-secret -n shoplist -o jsonpath="{.data.POSTGRES_PASSWORD}"
echo c2hvcHBhc3M= | base64 -d
```

וקיבלתי `shoppass`. base64 הוא קידוד ולא הצפנה: כל מי שיכולה לקרוא את ה-Secret, יכולה לפענח אותו בשנייה. ההגנה האמיתית היא הרשאות (מי מורשית לקרוא Secrets), ולא הקידוד.

**3. מי אחראי לכך שהמוצרים נשארו, ואיזו פקודה כן הייתה מוחקת אותם?**
הקובץ `postgres-pvc.yml`: ה-PVC מבקש אחסון קבוע, שנשאר גם כשה-pod נמחק, וה-pod החדש מתחבר לאותו אחסון. מה שהיה מוחק את המוצרים: `kubectl delete pvc postgres-pvc -n shoplist` (או מחיקה של כל ה-namespace, `kubectl delete namespace shoplist`, שמוחקת גם את ה-PVC).

**4. אין `depends_on`. מה אם backend עולה לפני postgres, ומה מגן עליו?**
ה-backend עולה ו-Flask רץ, כי הוא מתחבר למסד רק כשמגיעה בקשה. בקשות שמגיעות לפני ש-postgres מוכן ייכשלו. ה-readinessProbe של postgres דואג שה-Service של postgres לא ישלח אליו בקשות לפני ש-`pg_isready` מצליח, וה-readinessProbe של backend דואג שה-Service של backend ישלח בקשות רק ל-pod שעונה ב-`/health`. בנוסף, אם משהו קורס, Kubernetes מפעיל אותו מחדש עד שהכל מסתדר.

**5. ד8: מה ראיתן, ולמה?**
בדפדפן הנורית של ה-backend הפכה לאדומה, והמוצרים לא נטענו (Nginx החזיר שגיאת 502). ה-pods של backend **לא** נפלו: ב-`kubectl get pods` הם נשארו `1/1 Running`. ב-`kubectl get endpoints backend` לא הופיעה אף כתובת (`<none>`), וב-`describe service` ה-Selector היה `app=backnd` ו-Endpoints ריק. הסיבה: ה-Service מוצא pods לפי מדבקה ולא לפי שם, ואין אף pod עם המדבקה `app: backnd`. אחרי התיקון ל-`app: backend` הכתובות חזרו והנורית חזרה לירוק.

**6. שיניתי ערך ב-`app-config` והרצתי `apply`, אבל backend רואה את הישן. למה?**
משתני סביבה נקראים רק כשה-container עולה. ה-pod שכבר רץ לא יודע שה-ConfigMap השתנה. הפתרון: להפעיל מחדש את ה-pods, עם `kubectl rollout restart deployment/backend -n shoplist`, וה-pods החדשים יקבלו את הערך החדש.

**7. כמה פעמים כתבתי `shoplist` כשם ה-namespace, ומה נצטרך לשנות בשביל `shoplist-test`?**
13 פעמים: `namespace: shoplist` ב-12 קבצים, ועוד `name: shoplist` ב-`namespace.yml`. בשביל עותק שני ב-`shoplist-test` צריך לשנות את כל 13 הקבצים (או להעתיק את כל התיקייה ולשנות בכל אחד). זו בדיוק הבעיה ש-Helm פותר: ערך אחד שמגיע מבחוץ, במקום להחליף ביד בכל קובץ.

## בונוס ד11 — frontend מ-multi-stage

כששיניתי את ה-image ל-`shoplist-frontend:multi` והחלתי, ה-Deployment ביצע rolling update: הוא יצר pod חדש עם ה-image החדש, וחיכה שיעלה, ורק אז מחק את ה-pod הישן. האפליקציה כמעט לא הפסיקה לעבוד. לחלוני זמן קצר מאוד, ייתכן שבקשה בודדת נכשלה, כי ל-frontend אין readinessProbe, ולכן ה-Service מתחיל לשלוח בקשות ל-pod החדש ברגע שה-container רץ, עוד לפני שבדקנו ש-Nginx באמת מוכן. בתחתית הדף הופיעה שורת `Build: <תאריך>`.

## בונוס ד12 — livenessProbe

אם backend נתקע (רץ, אבל לא עונה) ויש רק readiness: הבדיקה נכשלת, וה-Service מפסיק לשלוח אליו בקשות, אבל ה-pod נשאר תקוע לנצח, ואף אחד לא מפעיל אותו מחדש. אם יש גם liveness: אחרי 3 כישלונות (`failureThreshold: 3`) kubelet הורג את ה-container ומפעיל אותו מחדש, וה-pod חוזר לעבוד. אסור ש-liveness יבדוק את postgres, כי אם postgres נופל, כל ה-pods של backend ייכשלו בבדיקה וייהרגו שוב ושוב, למרות שהם עצמם תקינים. הפעלה מחדש של backend לא מתקנת את postgres, היא רק מוסיפה בלגן.
