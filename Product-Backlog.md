**Id**|**Krav**|**Typ**|**Prioritet**|**Status**|**Beroenden**
-----|-----|-----|-----|-----|-----
**1**|**Dokumentation**|**Projektkrav**|**Högsta**|**Påbörjat**| 
1.1|Vision|Projektkrav|Högsta|Klart| 
1.2|Product Backlog|Projektkrav|Högsta|Pågående| 
1.3|Risklista|Projektkrav|Hög|Klart|
1.4|Demonstrationsfilm|Projektkrav|Högsta|Påbörjat| 
1.5|Sprint backlog|Projektkrav|Högsta|Pågående| 1.2
1.6|Handledningsmöten|Projektkrav|Högsta|Klart| 
1.7|Slutrapport|Projektkrav|Högsta|Påbörjat|
**2**|**Publicering**|**Funktionskrav**|**Högsta**|**Klart**| 
2.1|Publik domän|Funktionskrav|Högsta|Klart| 
2.2|Https-certifiering|Funktionskrav|Högsta|Klart| 2.1
2.3|Vidarebefordra http-anrop till https-adressen|Funktionskrav|Högsta|Klart| 2.2
**3**|**Säkerhet**|**Kvalitetskrav**|**Högsta**|**Pågående**| 
3.1|Skydd mot xxs-attacker|Kvalitetskrav|Högsta|Pågående arbete, ha i åtanke vid alla nya formulär| 
3.2|Skydd mot csurf-attacker|Kvalitetskrav|Högsta|Klart| 
3.3|Skydd mot bruteforce-attacker|Kvalitetskrav|Hög|Ej påbörjat| 
3.4|Skydd mot ddos-attacker|Kvalitetskrav|Låg|Ej påbörjat| 
3.5|Validera att filer som laddas upp är av godkänd typ|Kvalitetskrav|Högsta|Klart|5.1
3.6|Ändra namn på uppladdade filer|Kvalitetskrav|Högsta|Klart|5.1
3.7|Bara inloggade användare ska kunna ladda upp videoklipp som renderas på webbplatsen|Kvalitetskrav|Högsta|Klart|5.1
3.8|Cookie ska vara satt till "secure: true" i produktionsläge|Kvalitetskrav|Hög|Klart|2.2
3.9|Hantera fel vid ogiltig csrf-token på bra sätt |Kvalitetskrav|Hög|Klart|3.2
**4**|**Användarhantering**|**Funktionskrav**|**Högsta**|**Klart**| 
4.1|Användare ska kunna registrera sig och logga in|Funktionskrav|Högsta|Klart| 
4.3|Användare ska kunna logga ut|Kvalitetskrav|Högsta|Klart| 4.1
4.4|Användare ska ej kunna registrera sig med redan registrerade användarnamn|Kvalitetskrav|Högsta|Klart| 4.1
4.5|Externa modulen bcrypt ska användas för saltning, hashning och validering av lösenord|Kvalitetskrav|Högsta|Klart|4.1
4.6|Användare ska kunna ändra lösenord|Kvalitetskrav|Medium|Klart|4.1
4.7|Längd på användarnamn ska begränsas|Kvalitetskrav|Medium|Klart| 4.1
**5**|**Videoklipp**|**Funktionskrav**|**Hög**|**Påbörjat**| 
5.1|Användare ska kunna ladda upp videoklipp|Funktionskrav|Hög|Klart|
5.4|Användare ska kunna sätta titel och beskrivning på sina uppladdade videoklipp|Funktionskrav|Hög|Klart| 5.1
5.5|Användare ska kunna radera sina videoklipp|Funktionskrav|Hög|Klart| 5.1
5.6|Användare ska kunna ändra titel och beskrivning på sina videoklipp|Funktionskrav|Hög|Klart| 5.4
5.7|Progress bar ska visas vid videouppladdning/laddning av videoklipp|Funktionskrav|Medium|Jag har tills vidare gjort en kompromiss, väntmeddelande|5.1
5.8|Informativa felmeddelanden vid misslyckad videouppladdning|Funktionskrav|Hög|Klart| 5.1
5.9|Videoklipp ska kunna spelas upp|Funktionskrav|Hög|Klart| 5.1
5.10|Videoklipp ska sparas i filsystemet istället för i en databas|Kvalitetskrav|Medium|Klart|5.1
5.11|Extenstion-name ska inte vara i url:en till videoklipp|Kvalitetskrav|Medium|Ej påbörjat|5.1
5.12|Vid videouppladdning ska flera thumbnails genereras och användaren ska kunna välja vilket av dessa som önskas|Funktionskrav|Medium|Ej påbörjat|5.1
**6**|**Kommentarer**|**Funktionskrav**|**Låg**|**Ej påbörjat**| 
6.1 |Användare ska kunna kommentera videoklipp |Funktionskrav |Låg|Ej påbörjat |5.1
6.2 |Användare ska på något sätt notifieras vid svar på deras kommentarer |Funktionskrav |Hög (om kommentarer införs)|Ej påbörjat |6.1
6.3 |Användare ska kunna ändra och radera sina kommentarer |Funktionskrav |Hög (om kommentarer införs) |Ej påbörjat |6.1
**7**|**Röstning**|**Funktionskrav**|**Medium**|**Ej påbörjat**| 
7.1|Användare ska kunna rösta upp/gilla videoklipp och kommentarer|Funktionskrav|Medium|Ej påbörjat| 5.1, 6.1
7.2|Användare ska kunna rösta ner/ogilla videoklipp och kommentarer|Funktionskrav|Låg|Ej påbörjat| 5.1, 6.1
7.3|(Om röstning/gillning implementeras): Användare ska kunna ändra radera röstningar de gjort|Funktionskrav|Hög|Ej påbörjat| 7.1, 7.2
7.4|(Om röstning/gillning implementeras): Användare ska ej kunna gilla/ogilla egna uppladdade videos|Funktionskrav|Hög|Ej påbörjat| 7.1, 7.2
**8**|**Framhävning av videoklipp**|**Funktionskrav**|**Medium**|**Påbörjat**| 
8.1|Thumbnails till videoklipp ska visa på startsidan|Funktionskrav|Medium|Klart| 5.1
8.2|Videoklippskategorisidor|Funktionskrav|Låg|Ej påbörjat| 5.1
8.3|Sökfunktion|Funktionskrav|Medium|Klart| 5.1
8.4|Thumbnails på startsidan och i kategorisidor ska, by default, sorteras efter antal visningar de senaste 24 timmarna.|Funktionskrav|Låg (Fallback: Sortering efter de senast uppladdade)|Ej påbörjat| 5.1
8.5|Besökare ska också kunna välja att sortera thumbnailsen efter nyaste, mest sedda någonsin och populäraste någonsin (antalet uppröstningar minus nedröstningar)|Funktionskrav|Låg|Ej påbörjat| 7.1, 7.2
8.6|På sidor för videoklipp ska thumbnails för rekommenderade/relaterade videoklipp visas|Funktionskrav|Låg|Ej påbörjat| 5.1
**9**|**“Surprise me”-sidan**|**Funktionskrav**|**Hög**|**Klart**| 
9.1|Vid klick på "surprise me"-länk ska ett slumpmässigt videoklipp visas|Funktionskrav|Hög|Klart| 5.1
9.2|Fler slumpmässiga videoklipp ska spelas upp automatiskt|Funktionskrav|Låg|Ej påbörjat| 5.1
**10** |**Notifikationer**|**Funktionskrav** |**Medium** |**Ej påbörjat**
10.1 |Notifikationer ska visas för användare|Funktionskrav |Medium |Ej påbörjat 	
10.2 |Användare ska notifieras vid svar på deras kommentarer |Funktionskrav |Medium |Ej påbörjat |6.1
10.3 |Användare ska notifieras vid kommentarer till videoklipp de gjort |Funktionskrav |Medium |Ej påbörjat |5.1	
**11** |**Spellistor** |**Funktionskrav** |**Låg** |**Ej påbörjat**
11.1 |Användare ska kunna spara klipp i spellistor |Funktionskrav |Låg |Ej påbörjat |5.1
11.2 |Användare ska kunna justera ordningen på klippen i sina spellistor |Funktionskrav |Låg |Ej påbörjat |5.1
**12**|**Felhantering**|**Funktionskrav**|**Högsta**|**Påbörjat**| 
12.1|Användare ska hänvisas till en 404-sida vid förfrågning av ej existerande resurs|Funktionskrav|Högsta|Klart| 
**13**|**Testning**|**Kvalitetskrav**|**Högsta**|**Pågående**|
13.1|Genomför testning|Kvalitetskrav|Högsta|Pågående|
**14**|**Webbplatsens design**|**Kvalitetskrav**|**Högsta**|**Pågående**|
14.1|Webbplatsen ska se bra ut|Kvalitetskrav|Hög|Pågående|
14.2|Resurser ska presenteras på ett praktikst, logiskt, lättillgängligt och snyggt sätt|Kvalitetskrav|Högsta|Pågående|
14.3|Automatisk siduppdelning vid många videos|Kvalitetskrav|Hög|Klart|
**15**|**Använd Redis**|**Kvalitetskrav**|**Medium**|**Påbörjat**|
**16**|**SEO**|**Kvalitetskrav**|**Hög**|**Ej påbörjat**|
16.1|Metataggar|Kvalitetskrav|Hög|Ej påbörjat|
16.2|Robots-fil|Kvalitetskrav|Hög|Ej påbörjat|
**17**|**Använd Sass**|**Kvalitetskrav**|**Medium**|**Påbörjat**|
**18**|**Välstrukturerad kod**|**Kvalitetskrav**|**Hög**|**Pågående**|
**17**|**Använd ett frontend framework**|**Kvalitetskrav**|**Medium**|**Ej påbörjat**|