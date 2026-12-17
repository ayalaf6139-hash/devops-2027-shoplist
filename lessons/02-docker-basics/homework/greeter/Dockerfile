# מתחילים מ-image של Python בגרסה מדויקת וקטנה
FROM python:3.11-slim

# תיקיית העבודה בתוך ה-container, כל הפקודות הבאות רצות ממנה
WORKDIR /app

# מעתיקים קודם רק את רשימת התלויות, כדי שה-cache של ההתקנה יישמר
COPY requirements.txt .

# מתקינים את התלויות, בלי לשמור קבצי cache של pip, עם דגלים שעובדים גם ברשת של נטפרי
RUN pip install --no-cache-dir --trusted-host pypi.org --trusted-host files.pythonhosted.org -r requirements.txt

# רק עכשיו מעתיקים את הקוד, ששינוי בו לא יגרום להתקנה מחדש
COPY app.py .

# מתעדים שהשרת מאזין בפורט 8000
EXPOSE 8000

# הפקודה שמריצה את השרת כשה-container עולה, בצורת exec
CMD ["python", "app.py"]
