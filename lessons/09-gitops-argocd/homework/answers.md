1. ה-cluster רץ ב-docker על המחשב שלי, ואין לו כתובת באינטרנט, אז ה-runner של github לא יכול להגיע אליו.

2. sync אומר אם מה שרץ זה כמו מה שכתוב ב-git. health אומר אם מה שרץ עובד. לדוגמה: אם ב-git כתובה תגית של image שלא קיים.

3. argo cd לא מריץ helm install, הוא רק משתמש ב-helm בשביל לייצר את קבצי ה-yaml. לכן אין release.

4. argo cd היה מסמן שמה שרץ לא תואם למה שכתוב ב-git, אבל לא היה מתקן, רק מחכה. ככה היה נשאר הבדל בין מה שיש ב-git למה שבאמת רץ.

5. כי git revert מחזיר את הגרסה ב-git, ו-argo cd מסתכל על git ושם ב-cluster את מה שכתוב בו, כי git הוא הנכון.

6. ה-push של deploy נעשה עם github_token, שזו הרשאה שנותנת ל-pipeline לעשות push, ו-push כזה לא מפעיל ריצה של ה-workflow.

7. needs: build אומר ש-deploy יכול לרוץ רק אחרי שה-images נבנו. בלי זה, argo cd היה מנסה למשוך image שעוד לא היה.

8. מסתכלים ב-git: ב-values-registry.yaml כתובה התגית שרצה עכשיו. אפשר גם לראות באתר של argo cd לאיזה commit הוא synced.
