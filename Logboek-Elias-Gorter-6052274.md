Programmeer Project Logboek

Dag 1 - Maandag 1 juni:

- Readme.md / Proposal geschreven.
- Aantal ideeën voor uiterlijk app geschetst.

Dag 2 - Dinsdag 2 juni:

- Op internet gezocht naar manieren om Wikitravel API (Wikimedia) te gebruiken in app.
- Begonnen met volgen van een tutorial waarin een iTunes API met een table view wordt gebruikt.
- Schetsen voor proposal gemaakt en aan proposal toegevoegd.
- Nieuw XCode project aangemaakt en op Github gezet.

Dag 3 - Woensdag 3 juni:

- Verder gegaan met API tutorial.
- Begonnen met maken van eerste versie UI van eigen app (prototype).
- Kan naam van nieuwe guide invoeren (pop-up) en drukken op guide opent nieuwe view.
- Uitgezocht welke API invoer nodig is om door artikelen WikiTravel te zoeken.

Dag 4 - Donderdag 4 juni

- App geeft nu titels van WikiTravel artikelen weer in table gebaseerd op zoekterm (hardcoded).
- Nieuwe naam aan project gegeven: MyWikiTravel.
- Door omzetting naam moest nieuw project worden aangemaakt en code worden overgezet.
- Aparte class gemaakt voor alle methods die werken met MediaWiki API.
- Begonnen met Design.md / Technical Design Document .

Dag 5 - Vrijdag 5 juni

- Design.md / Technical Design Document afgemaakt.
- Eerste presentatie (Design Doc doornemen).
- Swift file gemaakt met struct Article, nu bestaat een Article alleen nog uit een titel.
- Method om array met Articles te maken uit json data in Article.swift gezet.

Dag 6 - Maandag 8 juni

- Searchbar toegevoegd aan zoekscherm, zoekterm kan nu in de app zelf worden ingevoerd.
- Nieuwe view toegevoegd met een textview om artikelen weer te geven.
- Op zoekresultaat drukken geeft nu de (onbewerkte) inhoud van dat artikel weer in de textview van ArticleViewController.

Dag 7 - Dinsdag 9 juni

- Commentaar toegevoegd, verder weinig gedaan wegens werk

Dag 8 - Woensdag 10 juni

- Nieuwe Guide.swift file gemaakt met struct guide.
- Gezocht naar manieren om data op te slaan in NSUserdefaults, is niet mogelijk voor structs.
- Deleten door swipen van table cells toegevoegd

Dag 9 - Donderdag 11 juni

- Core Data tutorials gevolgd en bijbehorende apps gemaakt.
- Eerste Core Data model gemaakt met "Guide" entity, slaat guides correct op in core data.

Dag 10 - Vrijdag 12 juni

- Core Data entity "Article" gemaakt, met relation met Guide entity.
- Save knop toegevoegd aan articleViewController, app slaat nu artikelen op bij bijbehorende guide.

Dag 11 - Maandag 15 juni

- Fout verbeterd bij zoeken met meerdere zoektermen (spaties vervangen door %20 zoals moet bij api).
- Opgeslagen artikelen worden weergegeven in de tableview van de geselecteerde guide.
- Artikelen kunnen worden verwijderd, verwijderen van hele guide verwijdert ook alle artikelen in deze guide.
- Tekst van opgeslagen artikelen kan worden weergegeven in textview.

Dag 12 - Dinsdag 16 juni

- Tutorials gevolgd en ingelezen over manieren waarop je tableviews er aantrekkelijker uit kunt laten zien.

Dag 13 - Woensdag 17 juni

- Methods om thumbnails van afbeeldingen van Wikitravel.org te halen toegevoegd aan MediaWikiAPI.swift.
- Nieuwe struct "Searchresult" toegevoegd, om alle data voor zoekresultaten cells te bevatten.
- Verschillende manieren geprobeerd om afbeeldingen thumbnails aan Searchresult toe te voegen, zonder succes.

Dag 14 - Donderdag 18 juni

- Hele dag geprobeerd om afbeeldingen van wikitravel als thumbnails weer te geven bij zoekresultaten, niet gelukt.
- Begonnen met "mooi maken" van user interface

Dag 15 - Vrijdag 19 juni

- Presentatie van beta
- Verder gegaan met mooier maken van UI

Dag 16 - Maandag 22 juni

- Interface voor guides overzicht af, met custom cells
- Niet meer mogelijk om meerdere guides met precies dezelfde naam te maken (voorkomt bug)
- Verbeterde zoekfunctie (laat meer resultaten zien)

Dag 17 Dinsdag 23 juni

- Werk

Dag 18 Woensdag 24 juni

- Afbeeldingen ophalen van wikitravel.org en weergeven in imageview boven artikelen.
- Platte tekst van wikitravel.org wordt bewerkt zodat de headers groter zijn dan de rest van de tekst en onnodige elementen worden uit de tekst verwijderd.

Dag 19 Donderdag 25 juni

- Oude zoekfunctie teruggezet omdat meerdere zoektermen niet meer werden geaccepteerd.
- Afbeeldingen bij artikelen worden nu ook bij het artikel opgeslagen voor offline gebruik.
- README.md en LICENSE.md aangepast en gemaakt. 
- Begonnen aan Report.md.
- Opschonen code.