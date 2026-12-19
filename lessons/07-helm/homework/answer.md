האפליקציה עדיין עובדת, כי שני ה-Pods הישנים של ה-Backend ממשיכים לפעול למרות שה-Pod החדש נכשל.kubectl get pods -n shop

ד9 — שאלות
לענות ב-lessons/07-helm/homework/answers.md, במילים שלכן. שתיים-שלוש שורות לכל שאלה.

מה ההבדל בין chart ל-release? תנו דוגמה מהשיעור.
למה הסרנו את namespace.yml מה-chart, ומה מחליף אותו?
בד5 כתבתן ב-values-big.yaml רק שני ערכים. מאיפה הגיעו כל השאר, למשל nodePort?
בד6, האפליקציה עבדה גם כשה-image היה שבור. למה? (רמז: שיעור 6)
אחרי ה-rollback יש 4 revisions ולא 2. למה Helm לא פשוט חוזר ל-revision 2?
מה היה קורה לשלושת המוצרים בד7 בלי השורה helm.sh/resource-policy: keep?
חברה כתבה בטעות {{ .Values.backend.replica }}. Helm לא נתן שגיאה. מה כן קרה, ואיך היא הייתה מגלה?
מה יקרה ל-postgres אם ישתמש ביותר מ-512Mi זיכרון? ומה יקרה אם ישתמש ביותר מליבה אחת של CPU? למה ההתנהגות שונה?
למה הגיבוי הוא CronJob ולא Deployment? מה היה קורה אם הייתן כותבות אותו כ-Deployment?