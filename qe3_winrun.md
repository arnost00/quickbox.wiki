# QE3, Windows
Nespusti se `quickevent.exe` buildovany v actions.

Vyzkouseno:
* prechod runneru z Win2022 -> Win2025
* pouziti SSL3 misto SSL1


Posledni poznatky :

Dle callstacku pri padu, se zda ze to upadne pri vytvateni statickych dat v `quickbox\quickbox\libqf\libqfqmlwidgets\src\reports\processor\reportpainter.cpp`
nejspise nekde kolem radku 25 - `const QString ReportItemMetaPaint::pageCountReportSubstitution ...`
![Window_2025-01-29_13-46-51](https://github.com/user-attachments/assets/efe72535-28cb-4b09-9f94-0abb025dc8ed)
