docker-stats:latest                      244MB         62.5MB        
postgres:15                              633MB          164MB    U   
postgres:15-alpine                      417MB          116MB        
postgres:16                           642MB          166MB    U   
postgres:16-alpine                     420MB          117MB    U   
provectuslabs/kafka-ui:v0.7.2          449MB          154MB    U   
shoplist-frontend:kitchen               193MB         48.4MB        
shoplist-frontend:multi              92.7MB         26.1MB        
shoplist-frontend:single             92.7MB         26.1MB   


1 stats מגיע ל־backend דרך הרשת הפנימית של Docker Compose, בכתובת http://backend:5000
הדפדפן מגיע דרך ה־frontend בכתובת http://localhost:8080
2 docker compose down ואחר כך up כי הvolume לא נמחק אבל אם עושים down -v אז הvolume נמחק ואז עושים initsql מההתחלה
3 זהו bind mount, כי הצד השמאלי  הוא נתיב לקובץ במחשב המארח.ולא ישנה
4    docker_default                זה מה שcompose יוצר אוטמטית
docker_postgres-data השם שהוגדר בקובץ Compose.
5 ב-Dockerfile.multistage נבנה האתר בשלב ראשון עם Node, ובאימג' הסופי נכנסים רק קבצי dist והגדרות Nginx, בלי Node ובלי build.js, ולכן הוא קטן. אין צורך ב-CMD כי הוא נורש מ-Nginx, ול-stats לא עושים multi-stage כי הוא שרת JavaScript שצריך Node גם בזמן ריצה.
6 multi כמעט בגודל של single כי שניהם מבוססים על אותו image של Nginx Alpine ומכילים רק קובצי אתר קטנים והגדרות Nginx
7 בקשה /api/stats מגיעה ל־stats כי Nginx בוחר את ה־location עם ההתאמה המדויקת ביותר
בבקשה ל־/api/products, הלוכסן בסוףגורם להחלפת הקידומת /api/ ב־/. לכן ה־backend מקבל בקשה ל־/products.