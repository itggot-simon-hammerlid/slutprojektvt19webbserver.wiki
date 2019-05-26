# Dagbok

## 2019-05-26

### Vad har du gjort?

Jag gjorde några fler sekvensdiagram till de funktioner som inte hade sekvensdiagram än. Bland dem är min login funktion. Jag fixade också mitt er-diagram eftersom min databasstruktur har ändrat sen jag senast gjorde er diagrammet. Jag tog bort min comments tabell i min databas eftersom jag inte implementerade kommentarer.  

### Vilka problem jag hade:

Jag behövde ändra mitt er-diagram eftersom jag ändrat hur min sida fungerade. Hade då glömt vad vissa saker betydde i er-diagram. 

### Vad jag ska göra nästa gång:

Finns ingen nästa gång, betygsätts imorn.


## 2019-05-25

### Vad har du gjort?

Jag tog bort några onödiga slim filer som alter.slim eftersom jag inte använde den. Jag fixade också i min posts.slim så att alter funktionen kan hantera bilder(genom att specificiera enctype och "id".). I posts.slim hänvisades funktionen också fel. Det stod alter/:id innan men jag bytte ut det mot /alter/#{post['id']}. Jag behövde också ändra i min alter så att specifika bilder kunde ändras. Detta gjorde jag genom att lägga till params['id'] till min db.execute i alter. Jag bytte ut mina return true och false mot t.ex result[:error]. Ändrade också dokumentationen i app.rb så att returns inte står med, @option params byttess ut mot endast @param och så tog jag också bort @param [Hash] params från varje funktion i app.rb. Gjorde också så att felmeddelande visas om du inte lyckas använda alter funktionen.

### Vilka problem jag hade:

Jag trodde att min alter funktion gick igenom min alter.slim,(detta beror på att jag sporadiskt bytte mellan att jobba på den funktionen och annat) så jag förstod inte riktigt varför min alter funktion inte fungerade. Jag märkte detta och kunde då börja fixa funktionen.

### Vad jag ska göra nästa gång:

Göra sista sakerna, typ sekvens och er-diagram. Köra dokumentations kommandet.

## 2019-05-23

### Vad har du gjort?

Jag har fixat klart min validering. Jag fixade så att det går inte att gå in på inloggad sidan genom att söka till den om man ej är inloggad. Jag har också lagt till felmeddelande på min login sida samt på min "inloggad" sida. Jag fixade module/ model för att fixa min mappstruktur och sedan fixade jag så att det stod model vid @see. Jag gjorde också klart min dokumentering för mina DoTings funktioner. Jag bytte också namn på min "inloggad" sida så att det skall vara enklare att förstå vad den är.

### Vilka problem jag hade:

Jag visste inte hur jag skulle fixa module/model i början.

### Vad jag ska göra nästa gång:

Dokumentera klart och en slutgiltig borttagning och sånt som ligger kvar som inte behövs


## 2019-05-16

### Vad har du gjort?

Idag har jag fixat validering för inloggning och registrering. Jag har också dokumenterat klart min app.rb. Utöver detta höll jag ett betygsamtal med David. Jag har också fixat ett antal funktion namn så att det är enklare för andra att förstå vad de gör. Tog bort redirect från en funktion i min module. Lade till att någon måste skriva in något i username och password i login och register.

### Vilka problem jag hade:

Jag visste från början inte hur jag skulle validera, glömde att skicka in en input i en funktion i min module när jag tog bort redirect.

### Vad jag ska göra nästa gång:
Jag måste fixa ett par till valideringar, t.ex så går det att komma till en sida som står att man är inloggad även om man inte är det. Måste dokumentera klart.


## 2019-05-09

### Vad har du gjort?

Jag har dokumenterat i app.rb filen och laddat ner git

### Vilka problem jag hade:

I början visste jag inte hur man skulle göra om en get funktion inte använde params. Jag gjorde också fel i början med hur jag "refererade" till var funktionen låg, då jag inte skrev see efter @. Visste heller inte i början om jag skulle skriva params id eller om jag skulle skriva namnet saken har i databasen.

### Vad jag ska göra nästa gång:

Fixa model och dokumentera klart


## 2019-05-02

### Vad har du gjort?

Idag har jag börjat fixa mappstruktur för mina post funktioner. Jag har också fixat min alter funktion så att jag kan ändra tags. Har fixat alter funktionen utöver det så att den faktiskt funkar dessutom.

### Vilka problem jag hade:

Min alter redirectade fel. Min sida kraschade när jag försökte ändra och redigera filer när jag inte var inloggad.

### Vad jag ska göra nästa gång:

Fixa min taglista och fixa till det sista problemet med alter funktionen. Bli klar med att fixa mvc struktur.


## 2019-04-25

### Vad har du gjort?

Idag har jag fixat min mappstruktur för min login-funktion. Jag har också infört tags samt gjort en sida som länkar till de olika tags-en. Tags-en är något som delar in posts i olika kategorier. Utöver det har jag också börjat med att lägga till möjligheten att redigera inlägg. Försökte fixa så att författare av inlägg visas rätt.

### Vilka problem jag hade:

I början funkade inte login för att min if funktion hade ett logiskt fel. Vem som helst kan redigera inlägg, inte bara den som gjort inläggen. Min taggsida är inte tillgänglig just nu heller.

### Vad jag ska göra nästa gång:

Nästa gång skall jag fixa min tagsida, redigerings funktionen och att författare visas på inlägg.


## 2019-04-11

### Vad har du gjort?

Börjat fixa mappstruktur

### Vilka problem jag hade:

Visste inte hur jag skulle göra

### Vad jag ska göra nästa gång:

Försöka fixa bra mappstruktur


## 2019-04-04

### Vad har du gjort?

Jag har gjort ER diagram, gjort min projektplan samt skrivit lite kod så att det skall vara möjlig att se skribenter.

### Vilka problem jag hade:

Visste inte riktigt hur ER diagram skulle se ut från början

### Vad jag ska göra nästa gång:

Nästa gång skall jag fixa min struktur och lägga funktioner i functions mappen.


## 2019-03-28

### Vad har du gjort?

Fixat databas och lagt grunden för projektet

### Vilka problem jag hade:

...

### Vad jag ska göra nästa gång:

Börja fixa hur replies och taggar skall fungera