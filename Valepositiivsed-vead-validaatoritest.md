# Järgnevad vead on valepositiivsed validaatorite kasutamisel:

* Page2.HTML validaatorist läbilastes tagastab WCAG AA taseme puhul vea "embed element missing noembed element" ning noembed-i lisamisel kaob see viga, kuid HTML validaator esitab noembedi veana, sest tegelikkuses seda sinna niimoodi asetada ei saa, nagu WCAG validaator soovib. Üks või teine validaator annab vea, hetkel lahendust ei tea.
* Bootstrap annab mitmes validaatoris valepositiivseid vigu. Neid ignoreerida.