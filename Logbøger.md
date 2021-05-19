## Referat 19/05/2021
Alt der er taget, skal vi huske at give credits for.
- Fx: Det vi har taget fra Jan - referer til Jan, skriv inde i filen, at han er author.

Forord - husk at tak Mads for hans sublime vejledning :-)

Standardisere det  - Komponenters interconnection
Brug events - Lav din egen eventtype
Laver et venteobjekt som den sender ind i game
Andre komponenter der "venter" på komponenter 
- Kan nævne det i diskussion, lavere dependency depth mm. - men for sent at gå i gang med nu.
LCHC

Bombe og eksplosion giver god mening at de kender hinanden, men har player behov for at kende til bomben via eksplosionen? - inddirekte dependencies 
Eksplosion og bombe - objekttype / entiteter, bombe der tjekker for entiteter.

Brug energi på at få rundet det(spillet) af og skrevet rapporten 
- Forståelse af, at vi ved det kunne være fedt at gå i forskellige retninger med selve udviklingen af spillet

Feedback (2 arbejdsdage) sendes senest søndag aften 


## Jan - Final demo 19/05/2021
Aflevering skal indeholde:
- Rapport
- Videodemo
- Kildekode
- Skal afleveres af én person, samlet som gruppe

## Referat 12/05/2021

Finde ud af debugger med pax - Hvornår tilføjer den de forskellige ting/elementer

Bombs - spørg Jan til hjælp

Evt. lave nyt bomb modul -træk gamle klasser over, generer ny POM fil.

Implementeringsafsnit:

Hold fokus på kravene
Vælg features som er vigtige for spillet eller must.
Skriv om AI

Implementere og optimere det vi har tid til, ellers skal det på en to-do til senere.

Hvis vi ikke når ting, vi har snakket om i design - husk at få det med i rapporten.

Tests - Unit tests - Mockito

Black box test AI - Skriver implementationsafsnittet ud fra dette - rød tråd mellem implementation og test
Test på hvert enkelt krav, helst - hvis vi kan nå det.
Stort test afsnit, meget ender som billag - vi ender bare med at referere til det, så pas på med at skriv for meget

## Referat 28/4/2021
Diagram eller model må aldrig stå alene
Intro til diagram
Vis diagram
Forklar noget om diagram

Kig på diagram igen, Common og core??
Stop med Interconnection mellem så mange af vores komponenter 

Hvis man fjerner bomb sprænger hele løsningen
Ikke pointen at have så mange connections 
Godt med sekvensdiagram, ser rigtigt ud (y) 

I design skal vi "KUN" forklare hvorfor vi bruger OSGi
Ikke beskiv netBeans i 4.6 medmindre vi vil beskrive begge frameworks og argurmentere for vores valg af OSGi 
	- hold det skarpt 
Diskussion af framework rykkes ned i diskussionsafsnit 
Pas på med at tage for meget ind, bare for at tage det ind

4.6 havde været vigtigt hvis det var kurset :DD

4.7 
Fint at beskrive hvad for en AI vi har, godt valg.

Beskrive andre search algorithms? Måske bare beskrive den vi bruger mere i dybden
Kan bruge begge to fx. - Test afsnit, teste de forskellige algoritmer op imod hinanden.

AI algoritmer, begynde at snakke om de forskellige algoritmer, hvis vi laver to implementationer kan vi få lidt kød til 4.8 Data Structures 
Passe på ikke at bruge for meget tid på det (4.7 & 4.8)

Indbygget gogo shell i deres UI, ville være fedt hvis vi fik det med, men ikke noget vi SKAL lave. Vi skal selv prioritere vores features.

Brug af microservices - kan bruge det, men hvis vi ikke forstår det 110% procent, kan det hurtigt blive noget bøvl. 

### TODO til d. 28/4/2021
* Implementeret sit område fra sprint 1 backloggen

## Referat 21/4/2021
* Startet implementering af player og map
* Færdiggjort design afsnit (i grove træk)
* Lavet product backlog og sprint 1 backlog

### TODO til d. 21/4/2021
* Kode: Anders - Myg og Emil
* CBSE afsnit: Theis
* AI afsnit: Andreas
* Arkitektur afsnit: Juste
* Data strukturer afsnit: Lind og Theis

## Referat 14/4/2021
* Vi har lavet user stories
* Komponent diagram
* Komponent kontrakt

Plan til i mojn (d. 15/4/2021)
* Bliv færdig med user stories (user story list), komponent diagram og komponent kontrakter
* Begynd på afsnit til "Development", "AI" og "Data Structures"
* Lav designklassediagram med de sidste metoder og rettelser (eventuelt også på analyseklassediagrammet)

## TODO: 14/4/2021
* User stories
  * List of user stories
* Komponent diagram (Lollipop notation)
* Komponent kontrakter (slides fra Jans fag)
* Designklassediagram

## Referat 07/04/2021
* Vi har lavet verb/noun analyse på solution domain og detaljerede brugsmønstre
* Lavet flere detaljerede brugsmønstre
* Lavet sekvensdiagrammer
* Lavet analyseklassediagram og startet på designklassediagram

Plan til næste uge (uge 15)
* Bliv færdig med design afsnittet
  * Herunder komponent diagram
  * Komponent kontrakter
* Opsætning af OGSi projekt til Gitlab
* Begynd på sprint backlog til implementering

## TODO: 07/04/2021
* Verb/noun analyse
* Analayseklassediagram
* Detaljeret brugsmønster på U1.1 - Enemy Collision
* Sekvensdiagram - Use Case: Bombs og Enemy Collision
* Designklassediagram


## Referat 17/03/2021
* Vi har lagt resten af rapporten ind i latex
* Vi har omskrevet solution domain
* Udkast til komponent diagram
  
Fra Vejledermøde:
* Hvor skal man linke til i "analyse" i requirements tabel? 
  * til introduktionen, hvor kravet kommer fra
  * Han synes det er mærkeligt, men what are you gonna do

  
Plan til næste uge (uge 12)
* Mere analyse?
* Få påbegyndt design
* Få øvet spiludvikling i Java ( https://www.youtube.com/watch?v=qik60F5I6J4&list=PLXY8okVWvwZ0qmqSBhOtqYRjzWtUCWylb&index=2&ab_channel=dermetfan )



## Referat 10/03/2021 
* Vi har puttet vores tekst ind i vores rapport docs
* Vi har udviklet krav fra analyse og projektbeskrivelsen
* Påbegyndt at rykke alt rapport over på OverLeaf og LaTeX istedet for docs

**Plan til næste uge (uge 11)**
* Få alt rapport ind i OverLeaf
* Skriv afsnit til hvordan vi benytter MoSCoW
* Skrevet analyse afsnit ind til kravene
* Fiks ID på funktionelle og ikke funktionelle krav
* Omskrevet Solution Domain
* Diagrammer?

## Referat 03/03/2021 
* Vi har kigget på analyse
* Startet på krav

**Plan til næste uge (uge 10)**
* Eventuel feedback fra Mads
* LaTeX?
* Lav kravliste færdig (Ud fra vores analyse)
* Start på introduktion / Problemanalyse
* Muligvis begynd på nogle diagrammer

## Referat 24/02/2021 16:00 - Fælles ya boiii
* Brug LibGDX, da vi får undervisning i det
* Hold os til Java
* Spring
* OSGi / NetBeans Module System - choose one, preferably

**Plan til næste uge (uge 9)**
* Analyse af løsning, og hvad vi vil lave af spil -> Ende ud med problemformulering

## Referat 17/02/2021 14:30
* LibGDX er ikke et krav – anbefales dog at bruge det, da vi får undervisning det i det løbende.
* Ikke et krav at alle møder op til gruppevejledning
* Vejledning afholdes hver onsdag i tidsrummet 16-20 – Møder skal bookes i 15 minutters intervaller på forhånd
* Hvis gruppen vil have feedback fra vejleder på noget håndterbart, skal dette sendes til vejleder senest to dage før.
* Efter hvert endt vejledermøde skal der sendes referat af dette til vejleder. Dette skal herefter godkendes af vejleder, således både gruppe og vejleder er enige om, at vi har samme udlægning af, hvad mødet omhandlede.
* Logbog er ikke et krav, men - Management del bliver typisk skrevet ud fra logbog, derfor – skriv logbog.
