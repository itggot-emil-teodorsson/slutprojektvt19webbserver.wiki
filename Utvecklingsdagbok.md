# 22/5-19

## Vad har du gjort?
Jag har gjort resten av all den komplettering jag behövde göra. Jag dokumenterade alla mina funktioner och routes, jag gjorde en många till många relation i min databas, jag tog bort all sessions från min model och jag gjorde så att man inte kan registrera ett konto utan att fylla i några registreringsfält.

## Vilka problem stötte du på?
De flesta problemen jag stötte på var när jag skulle få bort alla sessions ifrån min model, eftersom jag hade ganska många variabler som använde sig av sessions, men det mesta gick att lösa med params istället.

## Vad ska du göra nästa gång?
Förhoppningsvis blir det ingen nästa gång, då jag har gjort klart allt jag behöver innan slutbedömningen.


# 16/5-19

## Vad har du gjort?
Jag hade betygssamtal och började med att försöka få bort alla sessions från min model.

## Vilka problem stötte du på?
Det var svårt att veta hur man skulle få bort alla sessions, men efter betygssamtalet så fattade jag.

## Vad ska du göra nästa gång?
Jag ska fortsätta med att få bort sessions från min model.


# 9/5-19

## Vad har du gjort?
Jag har påbörjat dokumentationsarbetet.

## Vilka problem stötte du på?
Det var lite klurigt att veta exakt hur man skulle skriva och vad som var relevant, men jag tror att jag har fattat det.

## Vad ska du göra nästa gång?
Jag ska fortsätta dokumentera och kanske även börja jobba på komplettering.


# 2/5-19

## Vad har du gjort?
Jag gjorde så att man kan se upvotesarna på inläggen från startsidan och även upvote:a eller downvote:a därifrån. Jag har även gjort både redigera- och ta bort-funktionerna, så att man kan redigera och ta bort inlägg som man själv har skapat.

## Vilka problem stötte du på?
Jag var tvungen att ändra min upvote/downvote funktion lite, eftersom man inte hade ett post id på samma sätt från startsidan som när man visade dem individuellt. Sedan så var det ganska straight forward att göra redigera och ta bort funktionerna.

## Vad ska du göra nästa gång?
Vi får se om det blir en nästa gång, men om det blir det så ska jag troligtvis göra så att man kan kommentera på inläggen.


# 28/4-19

## Vad har du gjort?
Jag gjorde om min mappstruktur lite eftersom jag kom på att jag skulle ha med bilder på min sida. Sedan så gjorde jag så att man kan up/downvote:a ett inlägg genom att tycka på + eller - på sidan.

## Vilka problem stötte du på?
Jag skulle från början haft pilar som representerade up- eller downvoteringen men bilderna visades inte på sidan. Div:en var där, så det var inget fel på css:n. Jag antar att det har någonting med att bilden ska ligga i en dynamisk route, eftersom jag hade ett liknande problem med min css-länkning på de routs:en. Det var även lite problem med hur jag skulle göra så att man kom tillbaka till det individuella inlägget efter att man hade tryckt på upvote-knappen och routen hade gjort sitt. Det funkade inte att lägga in symbolen för post-id:t i redirecten, eftersom att den då trodde att det var själva texten och inte vad som fanns i symbolen. Tillslut, efter lite sökande på internet, så fick jag reda på att man kunde skriva "redirect back" för att komma till sidan som man precis var på. Detta löste mitt problem och jag hade nu ett fungerande up-/downvote system.

## Vad ska du göra nästa gång?
Jag ska möjligtvis lägga till en gräns för hur många upvotes eller downvotes man kan göra, så att man bara kan göra ett per konto. Om jag inte gör det, eller hinner klart med det, så ska jag börja på redigera och ta bort funktionerna.


# 25/4-19

## Vad har du gjort?
Jag löste problemet med användarnamnet i headern genom att göra en ny header i index över den i layout, så nu kan man bara se det från index-sidan. Jag började och kom ganska långt på sidan där man kan visa individuella inlägg.
Senare under dagen så fortsatte jag med individuella inlägg sidan och man kan nu se texten och vem som har lagt upp den.

## Vilka problem stötte du på?
Det var lite svårt med de dynamiska routsen som behövs för att effektivt kunna visa alla inlägg separat, men jag fick lite hjälp av en kompis, så det löste sig tillslut. Det var också struligt med separata-inlägg-sidan. Eftersom den använder sig av dynamiska routes så trodde koden att en del av adressen till sidan var en del av länken till css:n, så css koden funkade därför inte på den sidan. Det tog ett tag att lista ut att det var det som var problemet och det enda man var tvungen att göra var att vara mer specifik med länkningen till css:n, d.v.s skriva "../css/main.css" inte bara "css/main.css".

## Vad ska du göra nästa gång?
Jag tror att jag ska börja med att göra upvote/downvote-funktionen, och sedan redigera och ta bort funktionerna.


# 24/4-19

## Vad har du gjort?
Jag började med att göra så att du måste skriva in ditt lösenord två gånger när du registrerar dig. Jag skapade även ett felmeddelande om man försöker registrera sig med ett användarnamn som redan är använt. Sedan så gjorde jag så att man kan se sitt användarnamn i headern om man är inloggad, och jag gjorde även så att man kan logga ut. Sedan så gick jag över och började på inläggs-funktionen. Jag skapade sidan och gjorde så att bara inloggade kan komma in på den delsidan, och sedan gjorde jag även så att man kan se alla inlägg ifrån startsidan.

## Vilka problem stötte du på?
Det fanns många småproblem, men det största var nog problemen som jag fick när jag försökte göra så att man ska kunna se sitt användarnamn i headern när man är inloggad. Detta är eftersom headern ligger i layout-filen och när jag läser in vilken användare som är inloggad, så gör jag det utifrån index-filen och det funkar inte om jag gör det utifrån layout-filen. Detta innebär att jag skulle behöva läsa in det varenda gång man går in på en ny delsida, t.ex skapa-inläggs sidan, och det verkar väldigt krångligt. Så för tillfället ligger den i index-filen, så att man bara kan se den där, och jag får lösa det med lite hjälp från lärare.

## Vad ska du göra nästa gång?
Jag ska göra så att man ska kunna upvote:a inlägg, och möjligtvis börja göra så att man ska kunna visa inlägg separat.


# 23/4-19

## Vad har du gjort?
Jag har börjat med första sidan, bara basic-strukturen, och så har jag gjort mestadels av login- och registreringssystemet.

## Vilka problem stötte du på?
Det är alltid lite jobbigt att börja på ett nytt projekt, och det tar ett litet tag innan man kommer in i det. Det var lite svårt att få MVC-strukturen att fungera, eftersom man måste kalla på funktioner från en annan ruby-fil, och jag är inte så van vid det. Men efter lite strul så fick jag pli på det.

## Vad ska du göra nästa gång?
Jag ska slipa färdigt på login- och registreringssystemet, sedan ska jag gå vidare och göra inläggsfunktionen, tror jag.


# 11/4-19

## Vad har du gjort?
Jag har beskrivit min mappstruktur och skissat ER-diagram.

## Vilka problem stötte du på?
Det var lite svårt att förstå hur programmet som skapade ER-diagram fungerade, men det gick tillslut.

## Vad ska du göra nästa gång?
Jag ska börja börja att programmera applikationen.


# 4/4-19

## Vad har du gjort?
Jag har skissat "skapa inlägg" sidan, "registrera" sidan och "logga in" sidan. Jag har även gjort samtliga sekvensdiagram till startsidan och profilsidan, "visa inlägg" sidan, "kommentera" funktionen, "redigera inlägg" funktionen, "ta bort inlägg" funktionen, "upvote" funktionen, "skapa inlägg" sidan, "registrera" sidan och "logga in" sidan.

## Vilka problem stötte du på?
Det var inte svårt att skissa, det var dock väldigt tråkigt.

## Vad ska du göra nästa gång?
Jag ska skissa min mappstruktur och göra ER-diagrammen.


# 28/3-19

## Vad har du gjort?
Jag har formulerat en idé, skrivit en projektbeskrivning och kommit igång med att skissa delsidorna.

## Vilka problem stötte du på?
Det fanns inga riktiga problem idag.

## Vad ska du göra nästa gång?
Jag ska fortsätta skissa.