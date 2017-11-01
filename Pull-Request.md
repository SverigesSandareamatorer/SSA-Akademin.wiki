# Pull Requests

> :bulb: Den här artikeln antar att läsaren har en hum om vad Git är, vad repository innebär, grundläggande terminalkunskaper i Bash och har Git installerat på datorn.

## Vad är en Pull Request?

En Pull Request (PR) är en begäran ifrån (oftast) en användare till (oftast) ett projekt för att projektägarna ska dra (eng. *pull*) förändringar ifrån användarens repository (repo) till projekt-repot. PR används för att kunna hämta in bidrag till projekt vare sig det kommer ifrån en annan branch i samma repo eller om det är ett externt bidrag ifrån någons privata repo.

## Hur används Pull Requests?

Pull Requests används som ett sätt att på ett kontrollerat sätt låta folk komma med förbättringar och bidra till ett projekt men utan att ge dom rättigheten att direkt skicka sina förändringar till projektet. 

## Guide: Skapa en Pull Request

Låt oss till en början säga att du vill tillföra något till SSA-Akademins projekt på GitHub där du har registrerat en användare vid namn *user*. Den här guiden antar att du har språk "Engelska" på GitHub.

1.  Logga in och besök projektets GitHub-sida (i vårt fall https://github.com/SverigesSandareamatorer/SSA-Akademin)

2.  > Eftersom vi inte har rättigheter att skriva till projektets repo så måste vi göra vår egen, så kallade, *fork* (typ klon) av projektets repo.

    Klicka på knappen "Fork" uppe till höger.

3.  > När du har gjort det så ser du upptill på sidan att det inte längre står `SverigesSandareamatorer/SSA-Akademin` utan att det nu står `user/SSA-Akademin`. Det är för att vi nu är inne på din egen fork (klon) av projektets repo. Här kan du göra vad som helst utan att det påverkar någon annan och det är en av styrkorna med Git.
    > 
    > Det vi har skapat nu är ett fjärr repository på GitHub som vi kan använda för att göra Pull Requests (vilket vi kommer till senare) men först måste vi ansluta fjärr repot till ett repo vi har lokalt på datorn så att vi kan jobba med förändringarna. Det är viktigt att komma ihåg att dessa är två olika repon som vi flyttar förändringarna emellan genom kommandona `git pull <repo>` och `git push <repo>`.

    När du är på din egen fork av projektrepot (i vårt exempel med användare *user*: https://github.com/user/SSA-Akademin), kolla till höger så ska det finnas en klargrön knapp med texten "*Clone or Download*"

5.  ...

> :warning: WORK IN PROGRESS!!!