# בוחן שיעור 3: אילה פרידמן

1. ב
2. ג
3. שרת שעומד בכניסה, מקבל את כל הבקשות מהדפדפן, ומעביר כל אחת לסרוויס המתאים מאחוריו לפי הנתיב, כך שהדפדפן מכיר רק כתובת אחת.
4. ב
5. היא מגיעה ל-backend בנתיב `/products`. ב-`nginx.conf` כתוב `proxy_pass http://backend:5000/` עם לוכסן בסוף, ולכן Nginx מוריד את החלק שהתאים ל-`location /api/` ומחליף אותו ב-`/`.
6. כי אף אחד מבחוץ לא צריך לפנות אליו ישירות. הדפדפן מגיע אליו דרך Nginx, ו-stats דרך הרשת הפנימית של Compose, לפי השם. בלי `ports` הוא לא חשוף, וזה יותר בטוח.
7. `down` מוחק את ה-containers ואת הרשת, אבל ה-named volumes נשארים, ואיתם הנתונים. `down -v` מוחק גם את ה-volumes, כלומר את כל המוצרים.
8. ב
9. `depends_on` לבד רק מחכה שה-container של postgres יתחיל לרוץ, לא שמסד הנתונים מוכן לקבל חיבורים. postgres צריך עוד כמה שניות לעלות. לכן מוסיפים `healthcheck` ל-postgres ו-`condition: service_healthy` ב-backend.
10. ב
11. הראשון הוא named volume: Docker מנהל אותו ושומר בו את הנתונים של postgres, כדי שישרדו מחיקה של ה-container. השני הוא bind mount: קובץ מהמחשב שלי מוצג בתוך ה-container, כאן כדי ש-postgres יריץ את `init.sql` בהפעלה הראשונה.
12. ב
13. `docker compose config`. היא קוראת את הקובץ ומדפיסה אותו מלא, ואם יש שגיאה היא אומרת איפה.
14. כי הקובץ נשמר ב-Git, וכל מי שרואה את הריפו רואה את הסיסמה. במקום זה שמים את הסיסמה בקובץ `.env` שלא עולה ל-Git (נמצא ב-`.gitignore`), ובקובץ ה-Compose כותבים `${POSTGRES_PASSWORD}`.
15. כי ב-`nginx.conf` יש `proxy_pass` ל-`backend` ול-`stats`. כשהוא רץ לבד, בלי Compose, השמות האלה לא קיימים ברשת, ו-Nginx נכשל בעלייה עם `host not found in upstream`.
