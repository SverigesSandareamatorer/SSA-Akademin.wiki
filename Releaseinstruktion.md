Release-instruktion för **KonCEPT för amatörradiocertifikat**.
För att göra release av tryckoriginal av KonCEPT ska följande steg göras:

## Beslut om release
För att besluta om release ska man i gruppen vara överens om att inga akuta brister i format och innehåll återstår.
Processen startas oftast av att kansliet har slut på tryckta böcker.

## Beslut om versionsnummer
Normalt ska trycknings-versionen uppdateras, så att t.ex. stegningen från
andra upplagan tredje tryckningen (v2.2.0) till andra upplagan fjärde
tryckningen ger v2.3.0.

## Uppdatering av tryckort-sidan
Uppdatera filen [`koncept/tryckort.tex`](https://github.com/SverigesSandareamatorer/SSA-Akademin/blob/master/koncept/tryckort.tex) att beskriva t.ex. ”Andra upplagan, fjärde tryckningen”.

Uppdatera vid behov tryckort och tryckår.

## Uppdatering av version
Uppdatera filen [`VERSION.txt`](https://github.com/SverigesSandareamatorer/SSA-Akademin/blob/master/VERSION.txt) till att innehålla den numeriska versionen, t.ex. ”2.3.0”.

## Förordet
Kontrollera om förordet behöver ändras.

## Uppdatering av ändringsloggen
Lägg till viktiga förändringar sedan förra tryckningen i filen [CHANGELOG.md](https://github.com/SverigesSandareamatorer/SSA-Akademin/blob/master/CHANGELOG.md).
Se till så länkarna i dokumentet pekar till rätt versioner.

## Gör commit av förändringarna
Gör en <kbd>git commit</kbd> av alla förändringar med versionsnumret, t.ex. ”v2.3.0”, som commit-meddelande.

## Tagga med GitHub-release
Versionen ska sedan taggas genom att spara en
[ny release](https://github.com/SverigesSandareamatorer/SSA-Akademin/releases/new)
i GitHub. Bifoga PDF-filen från rätt Actions-körning.

## Tryckning
Skicka PDF-fil för tryckning. Kansliet hjälper till med detta.

## Förbered för fortsatt utveckling
Ändra [`VERSION.txt`](https://github.com/SverigesSandareamatorer/SSA-Akademin/blob/master/VERSION.txt) till att innehålla den gissade nästa versionen med tillägget ”-pre”, t.ex. ”2.4.0-pre”.
Skapa en [milestone](https://github.com/SverigesSandareamatorer/SSA-Akademin/milestones) för versionsnumret (utan -pre).