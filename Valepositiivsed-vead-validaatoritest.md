# Järgnevad vead on valepositiivsed validaatorite kasutamisel:

* Page2.HTML validaatorist läbilastes tagastab WCAG AA taseme puhul vea "embed element missing noembed element" ning noembed-i lisamisel kaob see viga, kuid HTML validaator esitab noembedi veana, sest tegelikkuses seda sinna niimoodi asetada ei saa, nagu WCAG validaator soovib. Üks või teine validaator annab vea. Õige on ilma noembedita, sest seda enam ei kasutata ega toetata enamus veebilehitsejates.
* Bootstrap annab mitmes validaatoris valepositiivseid vigu. Neid ignoreerida.
* page2 HTML annab valepositiivse vea "Bad value /contractgen?id={{ID}}#toolbar=0&navpanes=0&scrollbar=0 for attribute src on element embed: Illegal character in query: { is not allowed.", kuid {{id}} on seal Handlebars template kasutamiseks.
