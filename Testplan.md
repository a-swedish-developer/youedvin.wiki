## Testplan

Minst en gång i veckan kör jag mina automatiserade tester och manuella tester enligt denna testplan.

De automatiserade testerna är uppdelade i 3 filer: userTest.js, videoTest.js och VideoTestingTools.js. I userTest.js testas validering av uppgifter vid registrering av ny användare. I videoTest.js testas funktioner som videofilsfunktionaliteten bygger på. VideoTestingTools.js innehåller hjälpfunktioner och objekt för testning i videoTest.js.

Se test-mappen för källkoden till de automatiserade testerna. I huvudsak består dock min testning för närvarande av manuella testning. Se mer om min manuella testning i tabellen nedan:
 
### Manuella tester

**Scenario**|**Förväntat resultat**|**Kommentar**|**Status**
:-----:|:-----:|:-----:|:-----:
Öppna youedvin.com i en webbläsare|Få upp startsidan med https-certifiering||
Bläddra fram och tillbaka mellan alla sidorna|Att siduppdelningen funkar som den ska|Har nu (tillfälligt) bara 2 videos per sida, för att underlätta den testningen|
Klicka på "Surprise me!" 5 gånger | Slumpmässiga videoklipp ska spelas upp | Kolla igenom existerande klipp lite för att se att klippen valts ut slumpmässigt|
Sök efter del av ord i existerande videotitel| Videoklippslänkar ska renderas|-|
Sök efter något som inte existerar| "No matches found" ska det stå|-|
Försök öppna ej existerande resurs|404-sidan ska upp|-|
Besök index-sida som ej existerar|404-sidan ska upp|-|
Besök play-sida som ej existerar|404-sidan ska upp|-|
Registrera en användare|Ska bli registrerad|Jag gör inte den manuella testningen mer noggrannt än så eftersom jag har automatiskt test av valideringen|
Försök logga in med ej existerande användarnamn|Ska få upp felmeddelande|-|
Försök logga in med fel lösenord|Ska få upp felmeddelande|-|
Logga in ordentligt|Ska gå bra|-|
Ladda upp video|Ska gå bra|-|
Redigera bara titel på video|Ska gå bra|-|
Redigera bara videobeskrivning|Ska gå bra|-|
Redigera både titel och videobeskrivning|Ska gå bra|-|
Ta bort video|Ska gå bra|-|
Besök upload-sidan utan att vara inloggad|403-sidan ska upp|-|
Försök redigera videoinfo till videouppladdat med ett annat konto|403-sidan ska upp|Spara url till att redigera videoinfo|
Försök ta bort video uppladdat med ett annat konto|403-sidan ska upp|Spara url till att ta bort video|
Ändra lösenord|Ska gå bra||
**Test på localhost**|-||
Ladda upp med ogiltigt filformat|Få upp informativt felmeddelande|Bortkommentera tillfälligt accepterat format i html-formuläret, för att testa att uppladdningsfunktionen i sig har skydd för det.| Godkänt
Kolla videoAmount i databasen|Ska stämma med antal videofiler||
