## Format
Voorbeeld staat onder aan het pagina.

File Format:
| Field name | Description |
|------------|-------------|
| Title      | Naam voor pack|
| Description| Beschrijving voor pakket|
| Author     | Auteur van het pakket|
| AuthorUrl  | Linkje naar jouw site, of social media|
| Missions   | Array van missie objecten |
| SubMissions| Array van submissie objecten |

Missie objecten:
| Field name | Description |
|------------|-------------|
| MissionText| Text voor de missie met placeholders `{0}` voor elke subject (speler) |
| Subjectcount| Aantal spelers benoemd in deze opdracht |
| TakesDrinks | Tekst voor aantal slokken, met `{0}` als placeholder voor het aantal|
| FinishesGlass | Tekst voor legen glas (adtje)|

Submissie objecten:
| Field name | Description |
|------------|-------------|
| Activation | Tekst voor als de missie/regel in gaat |
| Deactivation | Tekst voor als een submissie/regel weer afgelast wordt |
| SubjectCount | Aantal subjects/spelers waar deze regel voor geldt |

## Voorbeeld
```json
{
  "Title": "Template",
  "Description": "Template voor een pack",
  "Author": "naam",
  "AuthorUrl": "link.nl/naam",
  "Missions": [
    {
      "MissionText": "{0} en {1} spelen steen-papier-schaar.",
      "SubjectCount": 2,
      "TakesDrinks": "De verliezer neemt {0} slokken.",
      "FinishesGlass": "De verliezer drinkt zijn glas leeg."
    },
    {
      "MissionText": "Iedereen die een zwart shirt draagt",
      "SubjectCount": 0,
      "TakesDrinks": "neemt {0} slokken.",
      "FinishesGlass": "drinkt zijn glas leeg."
    }
  ],
  "SubMissions": 
  [
    {
      "Activation": "{0} en {1} zijn nu drinkmaatjes! Als een van de twee een slok neemt, dan moet de ander ook een slok nemen.",
      "Deactivation": "{0} en {1} zijn geen drinkmaatjes meer.",
      "SubjectCount": 1
    },
    {
      "Activation": "Bijnaam! {0} mag een bijnaam bedenken voor {1}. Als iemand {1} niet bij deze bijnaam noemt, moet hij of zij drinken.",
      "Deactivation": "{1} heeft geen bijnaam meer. Thanks, {0}!",
      "SubjectCount": 1
    }
  ]
}
```