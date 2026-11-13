De eisen die we stellen aan de framework:
* **Routing**: GET, POST, PUT en DELETE overzichtelijk verdelen over verschillende endpoints.
* **Validatie**: Controleren of bijvoorbeeld een order-ID geldig is en of de aangevraagde hoeveelheid klopt.
* **Error handling**: Correcte HTTP-statuscodes teruggeven, zoals 400, 404, 405 en 500.
* **Onderhoudbaarheid**: De bestaande grote main.py opsplitsen in kleinere onderdelen.
* **Integratie**: Onze bestaande modellen, databasecode en businesslogica zoveel mogelijk behouden.
* **Testing**: Onze bestaande pytest-tests kunnen blijven gebruiken of eenvoudig aanpassen en hiervan een pipeline maken.
* **Complexiteit**: Het framework moet haalbaar zijn om binnen het project te leren en te implementeren.

de twee frameworks die het beste bij ons project paste na overleg zijn:
- FastAPI
- Flask-RESTful

fast api maakt eigenlijk al gebruik van python typehinting en pydantic( let ook weer op types en zet alles juist om (in ons geval handig voor de json bestanden), het heeft een basicmodel, via basesettings kun je ook makkelijk de env files uitlezen, het genereert swagger documentatie om de endpoints te kunnen bekijken. Het ondersteunt async wat handig is als je meerdere verzoeken tegelijkertijd kan hebben. nadelen: BaseHTTPRequestHandler vervangen door fast api routes, het team moet pydantic leren gebruiken dus vereist wel wat werk, tests mogelijk aangepast worden. 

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


