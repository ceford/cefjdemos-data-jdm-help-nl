<!--
{
  "source": "https://guide.joomla.org/help-pages-references/workflows/workflow-editor",
  "title": "Workflow-editor",
  "description": "",
  "author": ""
}
-->

## Beschrijving

De workflow-editor toont een workflow als diagram. De stadia zijn blokken en de overgangen zijn de lijnen ertussen. Je kunt stadia en overgangen in het diagram toevoegen, bewerken, verplaatsen en verwijderen, in plaats van in de aparte lijsten.

### Handleidingen

* [Publishing Workflow](jdocmanual?article=user/workflows/workflow).
* [Workflow Scenario's](jdocmanual?article=user/workflows/workflow-scenarios).

### Verwante hulppagina's

* [Workflows](jdocmanual?article=help/workflows/workflows).
* [Stadia](jdocmanual?article=help/workflows/stages-basic-workflow).
* [Overgangen](jdocmanual?article=help/workflows/transitions-basic-workflow).

## Hoe Toegang Verkrijgen

- Schakel Workflows in via **Inhoud → Artikelen → Opties → Integratie Tab** vanuit het Beheerdermenu. Vervolgens...
- Selecteer **Inhoud → Workflows** in het Beheerdermenu.
- Selecteer de knop in de kolom **Grafiek** van de workflow.

## Screenshot

![workflow-editor met drie stadia en drie overgangen](../../../nl/images/workflows/workflow-editor/01-workflow-editor.png)

## Het diagram

Boven het diagram zie je de naam van de workflow, of deze is ingeschakeld, en het aantal stadia en overgangen.

- **Stadium** Een blok met de naam van het stadium en de status: Ingeschakeld of Uitgeschakeld. Het stadium voor nieuwe items is gemarkeerd met Standaard.
- **Overgang** Een lijn met een pijl van het huidige stadium naar het doelstadium. De naam van de overgang staat op de lijn. Een uitgeschakelde overgang heeft een stippellijn.
- **Van elk** Dit paarse blok is geen stadium. Lijnen vanuit dit blok zijn overgangen die in elk stadium gebruikt kunnen worden.

## Een stadium toevoegen

1. Selecteer **Fase toevoegen**.
2. Vul het formulier in en selecteer **Opslaan & sluiten**.
3. Sleep het nieuwe stadium naar de juiste plaats.

## Een overgang toevoegen

Dit kan op twee manieren:

- Wijs een ingeschakeld stadium aan. Aan de rand verschijnen groene punten. Sleep van een punt naar een ander ingeschakeld stadium. Het formulier opent met beide stadia al ingevuld.
- Selecteer **Transitie toevoegen** en kies in het formulier de **Huidige fase** en de **Doelfase**. Kies **Alle** als huidig stadium voor een overgang vanuit elk stadium.

Vul de rest van het formulier in en selecteer **Opslaan & sluiten**. In het formulier stel je ook in wat de overgang doet en wie deze kan gebruiken.

## Een stadium of overgang bewerken of verwijderen

Wijs het stadium of de naam van de overgang aan en selecteer de knop met de drie puntjes. Kies daarna voor bewerken of verwijderen.

![menu van een stadium met de opties Bewerk Fase en Verwijder fase](../../../nl/images/workflows/workflow-editor/02-workflow-editor-menu.png)

- Het standaardstadium kan niet worden verwijderd. Maak eerst een ander stadium de standaard.
- Een stadium met overgangen kan niet worden verwijderd. Verwijder eerst de overgangen.
- Verwijderde stadia en overgangen gaan naar de prullenbak en worden niet meer in het diagram getoond. Om ze te herstellen of definitief te verwijderen, open je de lijst met stadia of overgangen, selecteer je **Filteropties** en kies je de status **Verplaatst naar prullenbak**.

## Het diagram indelen

- **Een stadium verplaatsen** Sleep het stadium. De nieuwe positie wordt na een paar seconden automatisch opgeslagen. Wacht op de melding **Alle wijzigingen opgeslagen.** rechtsboven voordat je de editor sluit.
- **De weergave verplaatsen** Sleep de achtergrond, of sleep in het kleine overzicht linksonder.
- **Zoomen** Gebruik de plus- en minknop rechtsonder. De knop daaronder, **Weergave aanpassen**, toont het hele diagram.
- **Overzicht** Selecteer de knop bij het overzicht om het te verbergen of te tonen.

De posities veranderen alleen hoe het diagram eruitziet, niet hoe de workflow werkt.

## Het diagram bekijken in een artikel

Auteurs en redacteuren kunnen het diagram ook zien, zonder de workflow te kunnen wijzigen. Open een artikel in de beheeromgeving of op de site en selecteer **Grafiek weergave** naast **Workflow fase**. Het diagram laat zien waar het artikel hierna naartoe kan.

## Werkbalk

- **Sluiten** Gaat terug naar de lijst met workflows.
- **Help** Opent deze hulppagina.
- **Snelkoppelingen** Toont de sneltoetsen.

## Sneltoetsen

| Toets | Actie |
| --- | --- |
| Alt + N | Een stadium toevoegen |
| Alt + M | Een overgang toevoegen |
| Tab | Naar de volgende groep: knoppen, stadia, overgangen |
| Pijltoetsen | Naar het volgende of vorige item in de groep |
| Enter of spatiebalk | Het stadium of de overgang selecteren en het menu openen |
| E | Het geselecteerde stadium of de geselecteerde overgang bewerken |
| Delete of Backspace | Het geselecteerde stadium of de geselecteerde overgang verwijderen |
| Shift + pijltoetsen | Het geselecteerde stadium verplaatsen. Als er niets is geselecteerd: de weergave verplaatsen |
| Escape | De selectie opheffen |
| `+` of `=` | Inzoomen |
| `-` of `_` | Uitzoomen |
| F | Het hele diagram passend in beeld brengen |

## Tips

- Wat je kunt doen, hangt af van je rechten. Als je geen items in de workflow mag maken, worden de knoppen **Fase toevoegen** en **Transitie toevoegen** niet getoond.
- De editor is beschikbaar vanaf Joomla 6.1.
