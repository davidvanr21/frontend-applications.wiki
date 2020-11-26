_This page will partly be in Dutch because my client is a newspaper from The Netherlands. I will have my final assessment in Dutch and therefore I need to have Dutch research questions._

# "Cars in the city"
At the beginning of the project we've got a talk form Joris Tieleman en Xander van Uffelen. They both work at the Volkskrant and explained the concept of the project to us. "Cars in the city" is the subject we're going to focus on the coming weeks. With different kinds of data we are going to make a visualisation with interesting relations between several variables. 

Together my support-group I've made two mindmaps about all the things we thought about the subject. In the first one we've written all the things around the head subject. 

The first one is a global scope to generate some different perspectives about the theme:
![De auto in de stad - mindmap algemeen](https://github.com/davidvanr21/frontend-data/blob/main/documentFiles/De%20auto%20in%20de%20stad.jpg)

With the second mindmap we visualize the stakeholders: 
![De auto in de stad - mindmap stakeholders](https://github.com/davidvanr21/frontend-data/blob/main/documentFiles/De%20auto%20in%20de%20stad_stakeholders.jpg)

To come up with a good research question, I want to generate as much as possible subbquestions:
- What is the impact of the oldtimers on the environment?
- Is OV the solution to the car problem?
- Are electric cars really better? After how long are they better?
- Effect from "milieuzone" in different cities?
- Is there a possibility to park free for the whole day when visiting a city?
- Searching the cheapest route to a city from the same location (including PT)

## Concept V1.0
I've wrote some different kinds of themes in my notebook also, and I come up with two subjects I want to investigate. These two are:
- Parking tickets
- Busy roads during covid

The first one I like the most. So let's see if I can find some data about parking tickets.
The things I want to visualize are:
- Increasement of average ticket prises
- In which region are the most fines issued
- In which region are the most expensive fines issued

I was looking for data in the RDW-dataset first.
- RDW parking data [general](https://opendata.rdw.nl/browse?category=Parkeren)
- [License plate](https://opendata.rdw.nl/Voertuigen/RDW-kenteken-verwerking/d4mv-vhzc) data

I did not find something useful, so I was searching in [CBS](https://opendata.cbs.nl/statline/portal.html?_la=nl&_catalog=CBS) and another resource I've fount was on the [Nationaal Dataportaal Wegverkeer](http://opendata.ndw.nu/).

Finally I asked the "data-inzicht" channel if anyone have seen some data on this subject, but Laurens reacted that it is maybe a subject that is too private. Because I didn't find any data, I also think it's not public data and I can not work with it. Now I'm going to do some research about the 2nd subject.

Some resources I found when looking for data:
Many sites refer towards the [Nationaal Dataportaal Wegverkeer](http://opendata.ndw.nu/) but I can't find very good data myself.

Usefull resources:
- An amazing visualisation of live-data is [wegbeeld](https://wegbeeld.nl). It's very easy to see where it is busy or not on the road.
- Busy roads in [Noord-Brabant](https://www.omroepbrabant.nl/nieuws/3273161/snelwegen-veel-drukker-dan-tijdens-eerste-coronagolf-hoe-komt-dat). They also get their data from NDW.

I'm going to look for interesting variables in the given RDW-dataset to find some relations between them. Maybe I will come up with a concept faster.

# Data inzichten

- 7974 parkeergelegenheden totaal in de dataset (dynamische)
- Het meest voorkomende probleem van een auto tijdens een keuring door de RDW is een kofferbak die niet goed open en dicht kan.

## Resources:

RDW

- [Capacity](https://dev.socrata.com/foundry/opendata.rdw.nl/b3us-f26s) of parkingplaces

Overheid: [https://data.overheid.nl/datasets?facet_classification[0]=national_coverage&sort=sys_modified desc&facet_theme[0]=http%3A//standaarden.overheid.nl/owms/terms/Verkeer_(thema)](https://data.overheid.nl/datasets?facet_classification%5B0%5D=national_coverage&sort=sys_modified%20desc&facet_theme%5B0%5D=http%3A//standaarden.overheid.nl/owms/terms/Verkeer_%28thema%29)

CBS: [https://opendata.cbs.nl/statline/#/CBS/en/navigatieScherm/thema](https://opendata.cbs.nl/statline/#/CBS/en/navigatieScherm/thema)

[https://docs.google.com/spreadsheets/d/1NtJCWFFtU9uT7gTxwtwLk92W4K0QROnn3d8jaVOUew0/edit#gid=0](https://docs.google.com/spreadsheets/d/1NtJCWFFtU9uT7gTxwtwLk92W4K0QROnn3d8jaVOUew0/edit#gid=0)

API bij ANWB checken voor drukte op wegen > files 

Files 

Noodplan voor concept:

- Variabelen inzien bij RDW en dan leuke combi's vinden

Presentatie volkskrant:

Hebben steden genoeg parkeerplaatsen voor  hun aantal auto's?

Variabelen nodig: 

Opkomst parkeergarages: een visualisatie waarin te zien is hoe er tussen 2000 en 2020 parkeergarages zijn bijgekomen in steden. Combineren met de totaal aantal auto's in Nederland.

Artikelen

[https://www.ad.nl/auto/coronacrisis-doet-files-verdwijnen-als-sneeuw-voor-de-zon~a94246ef/](https://www.ad.nl/auto/coronacrisis-doet-files-verdwijnen-als-sneeuw-voor-de-zon~a94246ef/)

[https://www.cbs.nl/nl-nl/nieuws/2017/15/a13-blijft-drukste-rijksweg#:~:text=11-4-2017 02%3A,over de periode 2011-2016](https://www.cbs.nl/nl-nl/nieuws/2017/15/a13-blijft-drukste-rijksweg#:~:text=11%2D4%2D2017%2002%3A,over%20de%20periode%202011%2D2016).

[https://de6.nl/de-6-drukste-rijkswegen-van-nederland/](https://de6.nl/de-6-drukste-rijkswegen-van-nederland/)

overtredingen

[https://www.cjib.nl/nieuws/bijna-27-miljoen-verkeersovertredingen-tweede-tertiaal-2020](https://www.cjib.nl/nieuws/bijna-27-miljoen-verkeersovertredingen-tweede-tertiaal-2020)

[https://autoriteitpersoonsgegevens.nl/nl/onderwerpen/internationaal-gegevensverkeer/passagiersgegevens](https://autoriteitpersoonsgegevens.nl/nl/onderwerpen/internationaal-gegevensverkeer/passagiersgegevens)

CONEPT v220

Ik kwam erachter dat mijn code niet zo handg was omdat ik het echt overe en bepald etijd wilde vereijken ,m aar di edta had ik niet tot mijn beschikking

Dus ik gooi mijn concept over een andere boeg en ga kijken naar de jkeuren van auto's

Ik wil dit in een bepaald eprijscategorie doen

Ik zie


## Volkskrant Pitch
The day of the pitch, I decided to make a digital sketch of my ideas of my concept. I've put them in a short presentation which you can follow here.

<img src="https://github.com/davidvanr21/frontend-data/blob/main/documentFiles/volkskrant-pitch/slides/volkskrantPitch-slide1.png" alt="slide1" width="whatever" height="300">

I began with referring to 'destadgroeit.nl' where you can see the upcoming buildings that are build in Utrecht, a city in the Netherlands. I was very inspired by this visualisation because it is so clear to see what is happening while the time moves foreword. It inspired me to make a 

<img src="https://github.com/davidvanr21/frontend-data/blob/main/documentFiles/volkskrant-pitch/slides/volkskrantPitch-slide2.png" alt="slide2" width="whatever" height="300">

p

<img src="https://github.com/davidvanr21/frontend-data/blob/main/documentFiles/volkskrant-pitch/slides/volkskrantPitch-slide3.png" alt="slide3" width="whatever" height="300">

p

<img src="https://github.com/davidvanr21/frontend-data/blob/main/documentFiles/volkskrant-pitch/slides/volkskrantPitch-slide4.png" alt="slide4" width="whatever" height="300">

p

<img src="https://github.com/davidvanr21/frontend-data/blob/main/documentFiles/volkskrant-pitch/slides/volkskrantPitch-slide5.png" alt="slide5" width="whatever" height="300">

p

<img src="https://github.com/davidvanr21/frontend-data/blob/main/documentFiles/volkskrant-pitch/slides/volkskrantPitch-slide6.png" alt="slide6" width="whatever" height="300">

p

<img src="https://github.com/davidvanr21/frontend-data/blob/main/documentFiles/volkskrant-pitch/slides/volkskrantPitch-slide7.png" alt="slide7" width="whatever" height="300">

p

<img src="https://github.com/davidvanr21/frontend-data/blob/main/documentFiles/volkskrant-pitch/slides/volkskrantPitch-slide8.png" alt="slide8" width="whatever" height="300">

p

<img src="https://github.com/davidvanr21/frontend-data/blob/main/documentFiles/volkskrant-pitch/slides/volkskrantPitch-slide9.png" alt="slide9" width="whatever" height="300">

p