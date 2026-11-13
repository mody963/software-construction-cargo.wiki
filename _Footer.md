De eisen die we stellen aan de framework:
* **Routing**: GET, POST, PUT en DELETE overzichtelijk verdelen over verschillende endpoints.
* **Validatie**: Controleren of bijvoorbeeld een order-ID geldig is en of de aangevraagde hoeveelheid klopt.
* **Error handling**: Correcte HTTP-statuscodes teruggeven, zoals 400, 404, 405 en 500.
* **Onderhoudbaarheid**: De bestaande grote main.py opsplitsen in kleinere onderdelen.
* **Integratie**: Onze bestaande modellen, databasecode en businesslogica zoveel mogelijk behouden.
* **Testing**: Onze bestaande pytest-tests kunnen blijven gebruiken of eenvoudig aanpassen en hiervan een pipeline maken.
* **Complexiteit**: Het framework moet haalbaar zijn om binnen het project te leren en te implementeren.

https://www.digitalapi.ai/blogs/top-10-api-frameworks-choose-your-best-fit-for-2026
de twee frameworks die het beste bij ons project paste na overleg zijn:
- FastAPI
- Flask-RESTful

fast api maakt eigenlijk al gebruik van python typehinting en pydantic( let ook weer op types en zet alles juist om (in ons geval handig voor de json bestanden), het heeft een basicmodel, via basesettings kun je ook makkelijk de env files uitlezen, het genereert swagger documentatie om de endpoints te kunnen bekijken. Het ondersteunt async wat handig is als je meerdere verzoeken tegelijkertijd kan hebben. nadelen: BaseHTTPRequestHandler vervangen door fast api routes, het team moet pydantic leren gebruiken dus vereist wel wat werk, tests mogelijk aangepast worden. 
https://fastapi.tiangolo.com/tutorial/

Flask-RESTful is een best lichtgewicht framework die veel vrijheid geeft bij het indelen van de code en makkelijk te leren en toepassen is. veel bestaande functies kunnen we houden alleen de routing moet wel aangepast worden. zorgt ook voor minder herhaaldelijke code, zorgt ook voor automatische json verwerking(De extensie zet Python-dictionaries en lijsten direct om naar geldige JSON-antwoorden.) de opzet zelf heeft een goede vangrail die gebruik maakt van api.add_resource() hierdoor zijn de resources en endpoints makkelijk te vinden. nadelen validatie en steriliatie minder goed dan fastapi. meer zelf letten op de http foutmeldingen en responses. Omdat er veel syntax vrijheid is zorgt het wel voor een risico dat dingen anders aangepakt kunnen worden per resource maar dat valt met de afspraken van eerder wel mee als nadeel. 



ANDERE FRAMEWORKS WAAR WE NAAR HEBBEN GEKEKEN EN WRM NIET:
* Django REST Framework
Is vrij uitgebreid voor onze applicatie. We zouden veel bestaande code moeten aanpassen en functionaliteiten gebruiken die we eigenlijk niet nodig hebben.
* Falcon
Heeft minder ingebouwde functionaliteiten voor validatie en foutafhandeling. Hierdoor moeten we alsnog veel zelf implementeren.
* Pyramid
Biedt veel flexibiliteit, maar vereist ook meer configuratie en kennis. Dit maakt het onnodig ingewikkeld voor onze huidige verbeterpunten.
* Bottle
Is erg eenvoudig, maar biedt weinig ondersteuning voor uitgebreidere API-functionaliteiten. We zouden daardoor veel validatie en foutafhandeling zelf moeten schrijven.
* Tornado
Is vooral gericht op asynchrone verwerking en veel gelijktijdige verbindingen. Dit is niet onze belangrijkste prioriteit, aangezien we vooral de structuur en betrouwbaarheid van onze code willen verbeteren.
* Eve
Werkt vooral goed met standaard CRUD-functionaliteiten en een schema-gedreven aanpak. Onze bestaande database en complexere order- en voorraadlogica sluiten hier minder goed op aan.
* Sanic
Richt zich voornamelijk op hoge prestaties en asynchrone verwerking. Dit voegt extra complexiteit toe terwijl onze belangrijkste problemen bij routing, validatie en foutafhandeling liggen.
* CherryPy
Kan onze huidige HTTP-server vervangen, maar biedt minder ingebouwde ondersteuning voor REST API-validatie en documentatie. Hierdoor moeten we alsnog veel zelf regelen.




---------------------------------------------------------
*DataBase*

Bij het ontwikkelen van de CargoHub API is het belangrijk dat de database aan verschillende eisen voldoet. De database is namelijk verantwoordelijk voor het opslaan, ophalen, aanpassen en verwijderen van gegevens, zoals orders, shipments, warehouses en inventories. Wanneer de database niet goed functioneert, heeft dit direct invloed op de werking van de API. Daarom moet de database aansluiten op de non-functionele requirements die voor het project zijn opgesteld.

Bij het project zijn er non functionele requerements opgesteld bij de keuze van de database moet hier ook rekening mee gehouden worden. Hier onder staan alle nonfunctionele requirements opgesteld en staat er bij wat daarbij van de database verwacht wordt

**Betrouwbaarheid en data-integriteit**
De database moet ervoor zorgen dat gegevens correct worden opgeslagen en dat relaties tussen tabellen behouden blijven. Binnen CargoHub zijn bijvoorbeeld orders, producten en voorraad aan elkaar gekoppeld. Met primary keys en foreign keys kunnen deze relaties worden gecontroleerd.

Daarnaast moet de database transacties ondersteunen. Wanneer een bestelling wordt geplaatst, moeten de bestelling en de voorraadwijziging allebei correct worden verwerkt. Als een van deze acties mislukt, moeten de wijzigingen worden teruggedraaid. Dit is belangrijk voor de Stability van het systeem.


**Performance en schaalbaarheid**
De database moet grote hoeveelheden gegevens efficiënt kunnen verwerken. Volgens onze non-functionele requirement Scalability moet de API bijvoorbeeld meer dan 5000 shipments kunnen verwerken, met een gewenste responstijd onder de 0,49 seconden.

Daarom moet de database indexen ondersteunen om gegevens sneller op te zoeken. Ook moet paginering mogelijk zijn, zodat niet alle gegevens tegelijk opgehaald hoeven te worden. Dit helpt om de API snel te houden wanneer de hoeveelheid data groeit.
Beschikbaarheid en stabiliteit
De database moet betrouwbaar beschikbaar zijn, zodat medewerkers zoals order pickers en receiving stations gebruik kunnen blijven maken van de API.

Daarnaast moet de database fouten kunnen opvangen en gegevens kunnen herstellen met bijvoorbeeld back-ups. Wanneer er iets misgaat met de database, moet de API deze fout netjes afhandelen zonder volledig te crashen. Dit sluit aan op Availability en Stability.


**Beveiliging**
De database moet beschermd zijn tegen ongeautoriseerde toegang. Binnen CargoHub wordt gebruikgemaakt van API-keys en Role-Based Access Control (RBAC), waarmee wordt bepaald welke gebruikers bepaalde acties mogen uitvoeren.

Daarnaast moeten databaseverbindingen veilig worden beheerd en moeten geparameteriseerde queries worden gebruikt om SQL-injectie te voorkomen. Dit ondersteunt de non-functionele requirement Security.


**Maintainability en Testability**
De database moet een duidelijke structuur hebben met logische tabellen, kolommen en relaties. Hierdoor kunnen ontwikkelaars de database makkelijker begrijpen en aanpassen.

Ook moet het mogelijk zijn om een aparte testdatabase te gebruiken. Hiermee kunnen Pytest-tests worden uitgevoerd zonder echte gegevens te veranderen. Door de databasetoegang gescheiden te houden van de API-logica wordt het systeem makkelijker te onderhouden en te testen. Dit sluit aan op Maintainability en Testability.


**Deployability en configuratie**
De database moet eenvoudig gebruikt kunnen worden in verschillende omgevingen, zoals ontwikkeling, testen en productie.

Daarom moeten databaseverbindingen via configuratiebestanden of omgevingsvariabelen ingesteld kunnen worden, in plaats van hardcoded paden. Ook moeten wijzigingen in de databasestructuur eenvoudig doorgevoerd kunnen worden, bijvoorbeeld met migrations. Dit sluit aan op 
Deployability.


**Traceability en logging**
Het moet mogelijk zijn om wijzigingen in de database te herleiden. Wanneer bijvoorbeeld een order wordt aangepast, moet duidelijk zijn wanneer dit is gebeurd en welke gebruiker hiervoor verantwoordelijk was.

Dit kan door tijdstempels en auditlogs bij te houden. De API moet daarnaast relevante verzoeken en fouten loggen, zonder gevoelige gegevens zoals volledige API-keys op te slaan. Dit ondersteunt Traceability.


**Concurrency**
De database moet meerdere verzoeken tegelijkertijd kunnen verwerken zonder dat gegevens onjuist worden aangepast.

Wanneer bijvoorbeeld twee medewerkers tegelijkertijd dezelfde voorraad proberen te reserveren, moet worden voorkomen dat er meer producten worden besteld dan beschikbaar zijn. Dit kan door transacties en locking te gebruiken, samen met voorraadcontroles in de API. Dit is belangrijk voor Stability en Scalability.


-------

Met de non functionele requirements in gedachten is er onderzoek gedaan naar verschillende databases, hieruit zijn de volgende databases gekomen: 


MongoDB, MongoDB wordt gebruikt door supermarkt ketens en is heel interessant voor ons cargoHUB project. Omdat super markt ketens ook gebruik maken van products, orders, stock. alberthein gebruik mongoDB voor microtransacties verdere voordelen van MongoDB zijn dat het gebruik maakt van flexible gegevens structuur en de schaalbaarheid is heel goed. Dit betekend dat MongoDB goed is voor het verwerken van logistieken gegevens. Ook slaat mongoDB gegevens op in json format en dat doet het project ook dat is een extra voordeel. 

Ook andere supermarktketens gebruiken MongoDB. Het Franse Carrefour gbruikt MongoDB voor het snel verwerken van digitale kassabonnen. Woolworths (een Australische supermarkt keten) gebruikt MongoDB Atlas sinds 2019 voor onder andere voorraadbeheer, bestellingen en leveringen. Vooral Woolworths en Alberthein zijn interessanten voorbeelden voor CargoHub, omdat MongoDB daar wordt ingezet voor vergelijkbare logistieke processen.

Nadelen: in ons huidige json verbanden schema zijn er veel relaties tussen de recourses mongoDB is hier minder geschikt voor. Al zouden we mongoDB kiezen moeten deze relaties opnieuw opgezet worden. Omdat mongoDB minder geschikt is als relationele databases moeten complexe relaties opnieuw geschreven worden en kunnen misschien weer voor problemen zorgen als deze relaties veranderen, dit sluit niet goed aan op de requirement van maintainability.

Bronnen:
https://www.mongodb.com/solutions/customer-case-studies/albert-heijn#results
https://www.mongodb.com/solutions/customer-case-studies/woolworths
https://www.mongodb.com/solutions/customer-case-studies/carrefour#solution


PostgreSQL, PostgreSQL is een relationele database die interesant is voor ons CargoHub-project. Omdat er binnen CargoHub veel word gewerkt met products, orders, shipments en stock, het is belangrijk dat de relaties tussen deze gegevens goed worden bijgehouden. PostgreSQL is hier geschikt voor omdat het gebruikmaakt van primary keys en foreign keys. Ook ondersteunt PostgreSQL transacties, waardoor bijvoorbeeld een order en de bijbehorende voorraadwijziging samen verwerkt kunnen worden. Dit sluit goed aan op onze requirements van Stability en Maintainability. Daarnaast kan PostgreSQL goed omgaan met meerdere gebruikers die tegelijkertijd gegevens aanpassen, wat belangrijk is voor Scalability.

Een bekend voorbeeld van PostgreSQL is Instagram. Instagram heeft PostgreSQL gebruikt om grote hoeveelheden gegevens en relaties tussen gebruikers op te slaan. Ook wordt PostgreSQL gebruikt door verschillende bedrijven die met API's en grote hoeveelheden data werken. Dit laat zien dat PostgreSQL niet alleen geschikt is voor kleinere projecten, maar ook voor grotere applicaties. Voor CargoHub is dit interessant omdat we een database zoeken die ook bij uitbreiding van het systeem goed blijft werken.

Nadelen: PostgreSQL heeft wel meer configuratie nodig dan bijvoorbeeld SQLite. Er moet een aparte databaseserver worden opgezet en onderhouden. Ook moeten we onze huidige databaseverbindingen aanpassen als we overstappen. Dit kost extra tijd en kan voor nieuwe problemen zorgen tijdens de ontwikkeling. Hierdoor sluit PostgreSQL iets minder goed aan op onze requirement Deployability, omdat het opzetten van de applicatie ingewikkelder wordt.

Bronnen:
https://www.postgresql.org/docs/current/mvcc.html
https://www.postgresql.org/docs/current/transaction-iso.html


SQLite, sqlite is een database die interessant kan zijn voor ons CargoHub-project. SQLite slaat alle gegevens op in één bestand en heeft geen aparte server nodig. Hierdoor is het makkelijk om de applicatie op te zetten en te testen. Ook ondersteunt SQLite relaties tussen tabellen en transacties, waardoor orders, shipments en stock betrouwbaar opgeslagen kunnen worden. Dit sluit goed aan op onze requirements van Deployability, Maintainability en Testability.

SQLite wordt ook gebruikt door bekende applicaties zoals Firefox en Adobe Lightroom. zij gebruiken SQLite om lokaal gegevens op te slaan. Dit toont aan dat SQLite een betrouwbare database is voor verschillende toepassingen. Voor CargoHub is het voordeel vooral dat SQLite eenigzins eenvoudig te implementeren is. Daarnaast kan SQLite prima duizenden shipments opslaan, waardoor onze eis van meer dan 5000 shipments niet direct een probleem hoeft te zijn.

Nadelen: SQLite kan minder goed omgaan met veel gelijktijdige requests. Er kan namelijk maar één schrijvende transactie tegelijk actief zijn. Wanneer meerdere order pickers tegelijkertijd de voorraad willen aanpassen, kunnen hierdoor vertragingen ontstaan. Dit kan invloed hebben op onze requirements van Scalability en de responstijd van 0,49 seconden. Ook is SQLite minder geschikt wanneer we de API later over meerdere servers willen verdelen. Hierdoor is SQLite vooral handig voor een kleinere applicatie, maar mogelijk minder geschikt voor toekomstige uitbreidingen.

Bronnen:

http://sqlite.org/isolation.html
https://www.sqlite.org/whentouse.html

------------------------
Hier is een vergelijking van vier van de meest populaire CI/CD-platforms, gevolgd door een onderbouwing die gebruikt wordt om de keuze voor GitHub Actions te verantwoorden.


1. GitHub Actions
GitHub Actions is een event-gedreven automatiseringsplatform dat standaard is ingebouwd in GitHub. Het stelt je in staat om code te bouwen, testen en deployen direct vanuit je repository door middel van YAML-bestanden.


•	Voordelen:


o	makkelijke integratie: Het zit standaard in GitHub. Je hoeft geen externe diensten te koppelen, webhooks te configureren of accounts aan te maken bij derde partijen.

o	Enorme Marketplace: De GitHub Actions Marketplace bevat tienduizenden kant-en-klare, door de community gemaakte acties (zoals actions/checkout of actions/setup-python). Hierdoor hoef je zelden zelf complexe bash-scripts te schrijven.

o	Geen onderhoud: GitHub levert volledig beheerde 'runners' (servers op Linux, macOS of Windows), dus je hoeft zelf geen infrastructuur te beheren.

o	Gebruiksvriendelijk voor beginners: De instapdrempel is erg laag; je hebt vaak binnen 15 minuten een werkende pijplijn draaien.

•	Nadelen:


o	Vendor Lock-in: Je CI/CD logica is sterk gekoppeld aan GitHub. Mocht de organisatie ooit overstappen naar GitLab of Bitbucket, dan moet alles herschreven worden.

o	Enterprise beperkingen: Voor zeer complexe enterprise-omgevingen mist het soms wat geavanceerde functies (zoals overkoepelende analyses over honderden projecten tegelijk) vergeleken met gespecialiseerde tools.

bronnen: https://github.com/marketplace?type=actions 
https://docs.gitlab.com/ci/ 

2. GitLab CI/CD
GitLab CI/CD is onderdeel van GitLab's alles-in-één DevOps platform, waarbij broncodebeheer, CI/CD en security scanning in één applicatie zitten.


•	Voordelen:


o	Alles-in-één platform: Security scans (SAST, DAST) en deployments zijn direct in het platform geïntegreerd zonder externe plugins.

o	Krachtige pijplijnen: Extreem flexibel voor complexe, grootschalige workflows, zoals dynamische 'child pipelines' en Kubernetes-integraties.

o	Zeer geschikt voor Self-Hosting: Bedrijven die hun code en servers strikt op hun eigen netwerk (on-premise) moeten houden, kiezen vaak voor GitLab.

•	Nadelen:


o	Steilere leercurve: De syntaxis van .gitlab-ci.yml en de workflow-concepten zijn voor beginners vaak iets lastiger te begrijpen dan die van GitHub Actions.

o	Kosten bij opschalen: De betaalde SaaS-versie kan per gebruiker snel in de papieren lopen als je premium CI/CD-functies nodig hebt.

3. Jenkins
Jenkins is de 'grootvader' van moderne CI/CD. Het is een gratis, open-source automatiseringsserver die je volledig zelf moet hosten en beheren.


•	Voordelen:


o	Ultieme flexibiliteit: Met meer dan 1.800 plugins kan Jenkins letterlijk met elke tool, cloud-provider of tech-stack praten.

o	Kosten (Software): De software zelf is 100% gratis, zonder licentiekosten of limieten op build-minuten.

o	Platform-onafhankelijk: Het maakt Jenkins niet uit waar je code staat (GitHub, Bitbucket, of een lokale server); het werkt met alles.

•	Nadelen:


o	Veel beheer en onderhoud: Je bent zelf verantwoordelijk voor het draaien van de server, het updaten van het besturingssysteem en het beheer van Jenkins zelf.

o	"Plugin Hell": Omdat het systeem zwaar leunt op plugins, zorgen updates regelmatig voor compatibiliteitsproblemen waardoor pijplijnen breken.

o	Verouderde interface: De UI voelt erg ouderwets aan vergeleken met moderne cloud-oplossingen.

bronnen: https://plugins.jenkins.io 
https://www.cloudbees.com   -> paid hell

4. CircleCI
CircleCI is een cloud-native CI/CD tool die specifiek is ontworpen voor maximale snelheid en eenvoud.


•	Voordelen:


o	Razendsnel: Focust enorm op performance, met functies zoals geavanceerde Docker caching en automatische test-splitsing om build-tijden te verkorten.

o	Geen infrastructuurbeheer: Net als bij GitHub Actions draait alles in de cloud en hoef je geen servers te onderhouden.

o	"Orbs": Maakt gebruik van herbruikbare configuratiepakketten genaamd Orbs (vergelijkbaar met GitHub Actions) om de setup simpel te houden.

•	Nadelen:


o	Prijsmodel: Het op verbruik gebaseerde prijsmodel kan onvoorspelbaar en erg duur worden voor teams die heel vaak en veel bouwen.

o	Docker beperkingen: Er gelden soms harde limieten (zoals het gebruik van slechts één primaire Docker image per taak), wat complexe workflows kan beperken.

bronnen: https://circleci.com/developer/orbs 


Conclusie & Verantwoording voor GitHub Actions: Voor dit project is GitHub Actions geselecteerd als de primaire CI/CD tool. Hoewel tools als Jenkins veel aanpassingsmogelijkheden bieden en GitLab CI/CD ideaal is voor grote enterprises, sluit GitHub Actions perfect aan bij de scope en de randvoorwaarden van dit project om de volgende redenen:


1.	Aansluiting op het lesmateriaal: De workshops en voorbeelden vanuit de opleiding maken standaard gebruik van GitHub Actions. Door dezelfde tool te gebruiken, voorkomen we onnodige wrijving en sluiten we direct aan bij de best practices die in de cursus worden onderwezen.

2.	Wrijvingsloze integratie: Omdat de broncode van dit project al op GitHub wordt gehost, biedt Actions een "zero-configuration" setup. We hoeven geen externe applicaties te autoriseren, geen API-tokens te beheren en geen externe servers op te zetten (zoals bij Jenkins wel het geval zou zijn).

3.	Hoge ontwikkelsnelheid: Door gebruik te maken van de GitHub Actions Marketplace kunnen we kant-en-klare, door de community geteste componenten gebruiken voor standaardtaken (zoals code uitchecken of een testomgeving klaarzetten). Dit bespaart veel tijd op het schrijven van complexe configuratiescripts.

4.	Geen infrastructuur-overhead: Omdat GitHub Actions een volledig beheerde SaaS-dienst is, levert GitHub de benodigde rekenkracht (runners) direct uit de doos. Hierdoor kan ons team zich 100% focussen op het schrijven van goede code voor de API, in plaats van tijd te verliezen aan het beheren van een CI/CD-server.



