# Projektplan

## Projektbeskrivning
En forumsida där man kan logga in, göra inlägg, kommentera inlägg, upvote:a eller downvote:a, sortera mellan t.ex "mest gillade". Inläggen ska åtminstone kunna ha text, vet inte om jag kan fixa bilder dock. Den ska ha en profilsida där man kan se alla inlägg från just den användaren. Man ska även kunna välja ett inlägg och se det på en separat sida där man även kan , om det är ens eget inlägg, redigera eller ta bort det.


## Arkitektur (Beskriv filer och mappar)
I själva projektmappen kommer det att finnas fyra mappar: databas-mappen, misc-mappen, public-mappen och views-mappen. De två filerna kommer att vara ruby-filer, där den ena kommer att innehålla alla funktioner som har med databasen att göra, och den andra kommer att innehålla alla kommunikationer med själva applikationen. Databas-mappen kommer att innehålla databasen med alla värden på t.ex användarnamn och lösenord, misc-mappen kommer att innehålla alla bilder på skisserna, public-mappen kommer att inehålla css-mappen med css-filer och views-mappen kommer att inehålla alla slim-filer.