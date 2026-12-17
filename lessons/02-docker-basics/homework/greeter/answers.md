# שיעור 2 — חלק 2: לחשוב על הפקודות

**1. בנייה של image בשם `greeter` עם התגית `v1`, מהתיקייה הראשית של הריפו:**

```shell
docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter
```

**2. הרצה ברקע, בשם `greeter`, כך שנגיע אליו דרך `http://localhost:9000`:**

```shell
docker run -d --name greeter -p 9000:8000 greeter:v1
```

השרת מאזין בתוך ה-container בפורט 8000, ולכן מחברות את פורט 9000 במחשב לפורט 8000 ב-container.

**3. כדי שהברכה תהיה `Shalom`:** מוסיפות משתנה סביבה עם `-e`:

```shell
docker run -d --name greeter -p 9000:8000 -e GREETING=Shalom greeter:v1
```

**4. מה תחזיר `http://localhost:9000/hello/Rivka`:**

```json
{"message":"Shalom, Rivka!"}
```

**5. שיניתי שורה ב-`app.py` ובניתי שוב:**
השלבים `FROM`, `WORKDIR`, `COPY requirements.txt` ו-`RUN pip install` יסומנו `CACHED`, כי שום דבר שהם תלויים בו לא השתנה.
השלב `COPY app.py` ירוץ מחדש, כי הקובץ השתנה, וכל מה שאחריו (`EXPOSE`, `CMD`) נבנה מחדש, כי כל שלב תלוי בשלב שלפניו. בגלל זה מעתיקות את `requirements.txt` ומתקינות לפני שמעתיקות את הקוד: ההתקנה הארוכה לא חוזרת בכל שינוי קטן בקוד.
