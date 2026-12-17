# שיעור 3 — חלק 2: שאלות

**1. כמה containers ירוצו, וכמה images ייבנו?**
ירוצו שני containers, אחד לכל service. Compose בונה image לכל service שיש לו `build`, אז ייבנו שני images (`homework-greeter-he` ו-`homework-greeter-en`). הם נבנים מאותו Dockerfile ובאותה תיקייה, ולכן השכבות זהות: הבנייה השנייה כולה מה-cache, והתוכן של שני ה-images אותו דבר.

**2. מה יחזירו הכתובות?**
- `http://localhost:9001/hello/Rivka` מחזיר `{"message":"Shalom, Rivka!"}`
- `http://localhost:9002/hello/Rivka` מחזיר `{"message":"Hello, Rivka!"}`

**3. למה אי אפשר לתת את אותו פורט במחשב, אבל אפשר את אותו פורט ב-container?**
פורט במחשב יכול להיות תפוס רק על ידי תהליך אחד, אז שני containers לא יכולים לקבל את אותו פורט במחשב. לכל container יש רשת וכתובת משלו, אז בתוך כל אחד מהם הפורט 8000 פנוי, ושניהם יכולים להאזין בו בלי להפריע זה לזה.

**4. מה מוסיפים בשביל greeter שלישי בצרפתית?**
service נוסף, באותה הזחה כמו השניים האחרים:

```yaml
  greeter-fr:
    build:
      context: ../../02-docker-basics/homework/greeter
    environment:
      GREETING: Bonjour
    ports:
      - "9003:8000"
```

**5. למה greeter לא צריך volume, ו-postgres כן?**
greeter לא שומר שום מידע: הוא רק מחזיר ברכה לפי מה שמבקשים ממנו. אם מוחקים את ה-container ומקימים חדש, לא נאבד כלום. postgres שומר את הנתונים בתוך ה-container, ובלי volume הם נמחקים יחד עם ה-container. ה-volume שומר את הנתונים מחוץ ל-container, כך שהם שורדים מחיקה והקמה מחדש.
