# Hoe is dit getest?
## User test
Ik heb een scenario geschreven en de user test laten uitvoeren.
Dit is hier te zien :

https://github.com/ColindeGroot/pleasurable-ui/issues/5#issuecomment-2885941869

## Accessibility test
### Lighthouse 

![Image](https://github.com/user-attachments/assets/260c00a4-e4b3-461d-8642-d16144499385)

Tijdens een Lighthouse test op het gebied van toegangkelijkheid gaf Lighthouse aan dat dit contrast ratio van de knop niet voldoet aan de WCAG richtlijnen.

Ik heb met behulp van de Stark plugin in Figma een alternatieve kleur gevonden die voldoet aan deze richtlijnen.

![Image](https://github.com/user-attachments/assets/9ad62245-c117-493e-85c4-9bd7ce99071a)


### Schermlezer:

Toen ik de schermlezer door de pagina liet gaan viel mij een paar dingen op:

Bij de link naar de programmeringpagina zegt hij: "Logo van `naam van station, dynamisch` ".  De gebruiker weet nu niet war hij moet met dit logo, behalve dat het een link is. Het is logischer om hier op de afbeelding een alt tekst te plaaten met iets van: "Ga naar de programmeringspagina van `naam van station, dynamisch` , en dan wat nu bij alt staat naar de titel te verplaatsen.

Verder bij de social media icons spreekt hij alleen de naam van het social media platform uit. DI tmoet ik uitbreiden naar dat hij ook de naam van het radiostation hierin vermeld.

### Keyboard test

Hier kwam ik geen problemen tegen, alle buttons en links zijn te bereiken door te tabben, de volgorde klopt, en de focus states zijn duidelijk te zien.

Al deze wijzigingen heb ik doorgevoerd in https://github.com/ColindeGroot/pleasurable-ui/commit/0b25b64de8820dfec127e1efcb634f676ae5038b
 ## Performance test

Ik heb een performance Audit uitgevoerd op deze nieuwe homepagina.

Dit is gedaan op:
https://github.com/ColindeGroot/pleasurable-ui/issues/5#issuecomment-2884155918

 ## Responsive Design test

Ik heb een responsive test gedaan. Hierin kwam enkel het probleem voor dat de Bookmark button tegen de onderkant van het scherm stond.
Dit heb ik opgelost door meer margin toe te voegen

 ## Device test
Op oude devices kwam ik erachter dat de SVG's heel groot waren en dat de afbeeldingen van sommige radiologos wit waren terwijl de achtergrond ook wit was. Dit gebeurde als nesting niet werd ondersteund. Dit heb ik opgelost door een @supports selector(&) toe te voegen. Als nesting wel wordt ondersteund wordt de code hiervoor weer uitgezet.

 ## Browser test