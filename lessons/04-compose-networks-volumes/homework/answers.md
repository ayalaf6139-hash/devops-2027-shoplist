# שיעור 4 — ד10: שאלות

**1. ל-backend אין `ports`. איך stats מגיע אליו? ואיך הדפדפן מגיע אליו?**
stats נמצא באותה רשת ש-Compose יצר, ופונה ל-backend לפי שם ה-service: `http://backend:5000`. בתוך הרשת לא צריך `ports`. הדפדפן לא מגיע ל-backend ישירות: הוא פונה ל-Nginx ב-`localhost:8080/api/...`, ו-Nginx מעביר את הבקשה ל-backend דרך הרשת הפנימית.

**2. `down` ואחר כך `up`: המוצרים נשארו? ומה עם `down -v`?**
אחרי `down` ו-`up` המוצרים נשארים, כי הם שמורים ב-named volume `postgres-data`, ו-`down` מוחק containers ורשת, אבל לא named volumes. `down -v` מוחק גם את ה-volume, ולכן המוצרים נמחקים, ובהפעלה הבאה postgres מתחיל עם מסד ריק ומריץ שוב את `init.sql`.

**3. השורה `../sql/init.sql:/docker-entrypoint-initdb.d/init.sql`: איזה סוג volume זה?**
זה bind mount. יודעים לפי זה שהצד השמאלי הוא נתיב במחשב (מתחיל ב-`.` או ב-`/`), ולא שם של volume. אם משנים את `init.sql` אחרי שהמסד כבר נוצר, לא קורה כלום: postgres מריץ את הקבצים ב-`docker-entrypoint-initdb.d` רק כשתיקיית הנתונים ריקה, בהפעלה הראשונה. כדי שהשינוי ייכנס צריך `down -v` ואז `up`, וזה מוחק את הנתונים.

**4. מה שם הרשת ומה שם ה-volume?**
הרשת: `docker_default`. ה-volume: `docker_postgres-data`. Compose נותן לכל מה שהוא יוצר קידומת לפי שם הפרויקט, ושם הפרויקט הוא שם התיקייה שבה נמצא הקובץ, `docker`. לרשת שהוא יוצר לבד הוא קורא `default`, וה-volume מקבל את השם שכתבנו בקובץ, `postgres-data`.

**5. `Dockerfile.multistage`: מה יש ב-image הסופי ומה אין? למה אין `CMD`? ולמה ל-stats לא צריך multi-stage?**
ב-image הסופי יש רק Nginx, הקבצים הבנויים מ-`dist` (`index.html`, `app.js`, `style.css`) ו-`nginx.conf`. אין בו Node, אין את `build.js` ואין את קבצי המקור. אין `CMD` כי ה-image של nginx כבר מגדיר `CMD` שמפעיל את Nginx, ואנחנו יורשות אותו. ל-stats לא צריך multi-stage כי אין לו שלב בנייה: אין חבילות להתקין ואין מה לקמפל. הוא צריך Node גם בזמן ריצה, אז אין כלים "מיותרים" להשאיר מאחור.

**6. שלושת הגדלים, ולמה `multi` כמעט בגודל של `single`?**
- `single`: בערך 50MB
- `multi`: בערך 50MB
- `kitchen`: בערך 170MB

(הערכים מקורבים. המספרים המדויקים מופיעים בפלט של `docker images shoplist-frontend`, ובצילום `sizes.png`.)
`multi` כמעט זהה ל-`single`, כי שניהם מבוססים על אותו `nginx:1.30-alpine` ומכילים אותם שלושה קבצים קטנים. ההבדל היחיד הוא שב-`multi` הקבצים עברו דרך `build.js`, וזה כמה בייטים. כל Node נשאר בשלב ה-`build`, שלא נכנס ל-image הסופי. `kitchen` גדול בהרבה כי הוא ה-image של Node עם כל הכלים.

**7. `nginx.conf`: למה `/api/stats` מגיע ל-stats? ומה קורה ל-`/api/products` בגלל הלוכסן?**
כשכמה `location` עם prefix מתאימים לבקשה, Nginx בוחר את ההתאמה הארוכה ביותר. `/api/stats` ארוך יותר מ-`/api/`, ולכן הבקשה הולכת ל-stats. כש-`proxy_pass` מסתיים בלוכסן, `http://backend:5000/`, Nginx מחליף את החלק שהתאים ל-`location` (`/api/`) בלוכסן הזה. לכן `/api/products` מגיע ל-backend בתור `/products`, שזה הנתיב ש-Flask מכיר.
