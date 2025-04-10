# Step 1.
The Somekone can be localised by translating the files located in [/public/locales/en](../tree/main/public/locales/en). The JSON files store keys on the left-hand-side and the text to be translated on the right-hand-side. Create a new directory with the appropriate language [ISO code](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes).

# Step 2.
Enable the new translations by modifying two files:

1. [i18n.ts](../blob/main/src/i18n.ts) - add the language code to `supportedLngs` on line 23.
2. [LangSelect](../blob/main/src/common/components/LangSelect/LangSelect.tsx) - add an entry to the language selection interface.

# Step 3.
Create a pull request in github with the changes.

# Step 4.
If you want to also localise the tags on the images in the data set then create a github issue (or e-mail me) with the following tag list translated. The example below is for the Finnish language.

```json
"fi": {
    		"sports": "urheilu",
    		"food": "ruoka",
    		"animals": "eläimet",
    		"everydaylife": "arki",
    		"fashion": "tyyli",
    		"landscapes": "maisemakuvat",
    		"hobbies": "harrastukset",
    		"entertainment": "huvit",
    		"home": "koti",
    		"trip": "reissussa",
    		"outdoors": "ulkona",
    		"friends": "ystävät",
    		"rodents": "jyrsijät",
    		"fish": "kalat",
    		"cats": "kissat",
    		"dogs": "koirat",
    		"birds": "linnut",
    		"farmanimals": "maatilaneläimet",
    		"reptiles": "matelijat",
    		"wildanimals": "villieläimet",
    		"vehicles": "ajoneuvot",
    		"fishing": "kalastus",
    		"crafts": "käsityöt",
    		"books": "kirjat",
    		"media": "media",
    		"music": "musiikki",
    		"gaming": "pelaaminen",
    		"art": "taide",
    		"city": "kaupunki",
    		"summer": "kesä",
    		"sprint": "kevät",
    		"forest": "metsä",
    		"beach": "rannalla",
    		"autumn": "syksy",
    		"winterscene": "talvi",
    		"holiday": "ulkomailla",
    		"breakfast": "aamiainen",
    		"treats": "herkut",
    		"drinks": "juomat",
    		"baking": "leipominen",
    		"fastfood": "pikaruoka",
    		"restaurant": "ravintolassa",
    		"streetstyle": "katutyyli",
    		"shoes": "kengät",
    		"makeup": "meikit",
    		"hats": "päähineet",
    		"cozystyle": "rentotyyli",
    		"cutestyle": "söpötyyli",
    		"darkstyle": "tummatyyli",
    		"colorfulstyle": "värikästyyli",
    		"horseracing": "hevosurheilu",
    		"teamsports": "joukkueurheilu",
    		"martialarts": "kamppailulajit",
    		"racketsports": "mailapelit",
    		"motorsports": "moottoriurheilu",
    		"wintersports": "talviurheilu",
    		"watersports": "vesiurheilu",
    		"individualsports": "yksilöurheilu"
    	}
```
