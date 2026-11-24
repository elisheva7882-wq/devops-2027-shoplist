1. השתמשנו ב-shoplist-backend:local כי זה השם שנתנו ל-image שבנינו בעצמנו. בלי imagePullPolicy: Never, Kubernetes היה מנסה להוריד את ה-image מהאינטרנט במקום להשתמש ב-image המקומי.

2. השתמשנו בפקודה echo -n "the string" | base64 -d כדי לפענח את הסיסמה. גילינו ש-Secret לא מצפין את המידע אלא רק מקודד אותו ב-Base64.

3. הקובץ postgres-pvc.yaml אחראי לשמירת המידע גם לאחר מחיקת ה-Pod. הפקודה שהייתה מוחקת את האחסון היא kubectl delete pvc postgres-pvc.

4. אם ה-backend עולה לפני PostgreSQL, הוא עלול להיכשל בחיבור למסד הנתונים. Kubernetes לא מבטיח סדר עלייה. ה-readinessProbe בודק מתי ה-backend מוכן ורק אז מאפשר להעביר אליו בקשות.

5. כדי לענות על השאלה צריך לראות מה מופיע בסעיף ד8.

6. שינוי ב-ConfigMap לא מעדכן אוטומטית משתני סביבה שכבר נטענו ל-Pod. הפתרון הוא להפעיל מחדש את ה-Deployment בעזרת הפקודה kubectl rollout restart deployment shoplist-backend.

7. כתבנו את השם shoplist במספר מקומות בקבצים. אם נרצה ליצור עותק נוסף בשם shoplist-test, נצטרך לשנות את השם בקבצים הרלוונטיים. בשיעור הבא נלמד להשתמש ב-Helm כדי לנהל את הערכים במקום אחד.