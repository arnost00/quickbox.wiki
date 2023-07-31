# poradani zavodu z IOF Eventoru v QE

## Potup importu zavodu
* Z Eventoru je potreba ulozit si XML soubory :
   * General downloads from Eventor
      * Export organisation register (kluby)
      * Export person register (registrace zavodniku - neni 100% nutna)
   * Event-specific downloads from Eventor
      * Export event (zaklad zavodu)
      * Export classes (kategorie)
      * Export entries (prihlasky)
* Nacist soubory do QE :
   * Otevrit QE, pripoji DB ale neotvirat zavod
   * `File` -> `Import` -> `Import IOF XML 3.0`
   * Vybrat soubor `event_xyz.xml` nacist ho a vytvorit zavod
   * Jako dalsi nacist stejnym zpusobem v poradi : `organisations.xml`, `competitors.xml` - to je zaklad
   * Nyni nacteme data zavodu v poradi : `classes_xyz.xml`, `entries_xyz.xml`
* Nyni je mozno dale s zavodem pracovat, umoznuje :
   * Import udaju o zavodnikovi pres  `File` -> `Import` -> `Import CSV (key is Iof ID)`
   * Export XML startovek pro Eventor
   * Tisky (doporucuji na 1 sloupec). Pro spravne tisky startovek je nutne pridat upravene reporty (_tady bude odkaz_)


## Odkazy
* [IOF Eventor](https://eventor.orienteering.org/)
* [Eventor - Help&Support](https://eventor.orienteering.org/Home/HelpAndSupport)
* [Eventor API documentation](https://eventor.orienteering.org/api/documentation)