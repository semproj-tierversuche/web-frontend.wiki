# Search Page
Die Search Page Komponente besteht diesen Komponenten:
* search-field
* confirmation-component

## search-field
Die search-field Komponent beinhaltet ein Suchfeld und eine Liste von Beispiel Ids, welche für die Suche benutzt werden können.
Gibt man eine Id ein und feuert ein Such-Request ab, bekommt man eine Ladeanimation, welche dann von der confirmation-component gefolgt wird.

## confirmation-component
In der Confirmation-component bekommt man relevante Informationen zu seinem Such-Request, wie z.Bsp. Titel der Publikation und Abstract der Publikation.
Ist man mit der angezeigten Publikation einverstanden, kann man in der Component das bestätigen und wird nun zur result-page weitergeleitet.