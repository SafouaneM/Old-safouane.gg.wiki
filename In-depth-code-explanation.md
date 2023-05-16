<h1>Deep code dive 🤿</h1>
![](https://file.notion.so/f/s/dd8af620-a896-418f-b263-9b67e8958a7f/Screenshot_2023-03-09_at_05.17.35.png?id=1d3cbf60-8849-42c3-9345-4841b3c5ab2d&table=block&spaceId=f40270c7-fe4d-46b3-a3f4-437fe94d2055&expirationTimestamp=1684332002730&signature=9U5CeRGZFEaNkiSCeo23N_n8EVmjL6FbwVonJjrDats&downloadName=Screenshot+2023-03-09+at+05.17.35.png)
<p>Na je geblessed te hebben met deze absoluut waardevolle achievement leek het mij handig om wat aandacht te besteden aan de code die ik de afgelopen weken heb beschreven.</p>
<h3>Mappenstructuur</h3>
<p>Laten we eerst bij het “simpele” gedeelte beginnen, de mappenstructuur</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dc5362ee-f5f5-4eeb-8e8f-cdfe6bb17b5a/Screenshot_2023-03-09_at_05.22.26.png" alt="Screenshot 2023-03-09 at 05.22.26.png"></p>
<p>Zoals je ziet werken we in de spa map, deze map bestond al voordat we maar ook 1 wijziging hadden gemaakt aan ons project dus daar gaan we niet verder op in.</p>
<p>Ik heb gewerkt in 2 “hoofdmappen”, de temp map en de final map, en we zien ook een losse index.html en style.css die heeft geen map meer omdat die melk ging halen en niet meer terug kwam. Maar goed als jij het je nog goed kan herinneren heb je ongeveer 5 minuten geleden gelezen, dat ik werkte in een soort van testing-playground. Dit is de losse index.html die je ziet, vervolgens ging ik wat daar werkte uitvoeren in de temp map(de mobiele applicatie). En tot slot heb ik alles gebundeld van de temp map in de final map.</p>
<p>Ik zal even kort uitleggen wat mijn bedoeling was van deze mappen.</p>
<pre><code>final/
├── assets/ Hier gingen alle media bestanden in
├── fetch/ Hier verzamelde ik al mijn fetch requests
├── handlers/ Hier verzamelde ik al mijn &quot;grote&quot; logica van mijn app
├── helpers/ Hier verzamelde ik handige helpers, waardoor ik mezelf niet zoveel hoefde te herhalen
├── app.js Het brein en hoofdbestand van onze app
├── webapp.html En de html
└── main.css En bijbehorende css
(styling.css word niet gebruikt en moet worden verwijderd)

</code></pre>
<h3>Fetches</h3>
<p>Hier zien we ons fetch mapje bijvoorbeeld</p>
<pre><code class="language-jsx">fetch/ Uitgeklapte fetch hoofdmap
├── fetchChampions.js 
├── fetchElo.js
├── fetchMasteryBySummoner.js
├── fetchSingleChampion.js
├── fetchSummoner.js

</code></pre>
<p>Ik pak er even 2 uit.</p>
<ol>
<li>fetchSummoner.js</li>
</ol>
<pre><code class="language-jsx">import { getKey } from '/spa/src/api.js';

const key = getKey();

const fetchSummoner = async (summonerName) =&gt; {
    try {
        const summonerDataResponse = await fetch(`https://euw1.api.riotgames.com/lol/summoner/v4/summoners/by-name/${summonerName}?api_key=${key}`);
        if(!summonerDataResponse.ok) {
            throw new Error('No response between range 200-299');
        }
        const summoner = await summonerDataResponse.json();
        console.log(summoner)
        return summoner
    } catch (error) {
        console.error('error: username does not exist')
    }

};

export default fetchSummoner;
</code></pre>
<p>Hier zien we eigenlijk de belangrijkste fetch van de applicatie, de fetchSummoner. Dit is een relatief simpele fetch. We vragen eerst onze api key op dit doen we doormiddel van de import, deze import is alleen mogelijk als je type=module aangeeft bij de script tag anders werkt het niet.</p>
<pre><code class="language-jsx">&lt;script type=&quot;module&quot; src=&quot;app.js&quot;&gt;&lt;/script&gt;
</code></pre>
<p>Vervolgens zien we in onze fetch dat het een asynchrone functie is en een summonerName graag wilt hebben. Doormiddel van de backticks maken we template literals of template strings whatever you prefer. Die geven ons de mogelijkheid om variables te gebruiken in een string doormiddel van de ${}. Verder zien we een vrij simpele try catch, ik zelf wist eerst niet wat de .ok methode deed. Maar ik kwam er dus achter dat hij checkt of je response in de range zit tussen 200 en 299 en dat zou prima moeten zijn. En als het dus !niet waar is, dan kan het zijn dat hij tussen deze responses zit</p>


400 | Bad request
-- | --
401 | Unauthorized
403 | Forbidden
404 | Data not found
405 | Method not allowed
415 | Unsupported media type
429 | Rate limit exceeded
500 | Internal server error
502 | Bad gateway
503 | Service unavailable
504 | Gateway timeout


<p>En verder een simpele error in de console als de gebruiker niet bestaan, dan werkt verassend genoeg de hele app ook niet.</p>
<ol>
<li>fetchElo.js</li>
</ol>
<pre><code class="language-jsx">import { getKey } from '/spa/src/api.js';

const key = getKey();
const fetchElo = async (summonerId) =&gt; {
    const summonerDataEloResponse = await fetch(`https://euw1.api.riotgames.com/lol/league/v4/entries/by-summoner/${summonerId}?api_key=${key}`);
    const summonerElo = await summonerDataEloResponse.json();

    const filteredElo = summonerElo.filter(elo =&gt; {
        //rito pls waarom is het niet RANKED_FLEX_5x5 dit koste mij weer 10 minuten ;(
        //have fail state in front end when placements are not finished for either :)
        return elo.queueType === 'RANKED_SOLO_5x5' || elo.queueType === 'RANKED_FLEX_SR';
    });

    switch (true) {
        case filteredElo.some(elo =&gt; elo.queueType === 'RANKED_SOLO_5x5') &amp;&amp; filteredElo.some(elo =&gt; elo.queueType === 'RANKED_FLEX_SR'):
            // Both queue types are present in filteredElo, return the array
            console.log(filteredElo);
            return filteredElo;
        case filteredElo.some(elo =&gt; elo.queueType === 'RANKED_SOLO_5x5'):
            // Only RANKED_SOLO_5x5 is present in filteredElo
            const soloElo = filteredElo.filter(elo =&gt; elo.queueType === 'RANKED_SOLO_5x5');
            console.log(filteredElo);
            return soloElo.length &gt; 0 ? soloElo : { error: 'RANKED_FLEX_5x5 data not found' };
        case filteredElo.some(elo =&gt; elo.queueType === 'RANKED_FLEX_SR'):
            // Only RANKED_FLEX_SR is present in filteredElo
            const flexElo = filteredElo.filter(elo =&gt; elo.queueType === 'RANKED_FLEX_SR');
            console.log(filteredElo);
            return flexElo.length &gt; 0 ? flexElo : { error: 'RANKED_SOLO_5x5 data not found' };
        default:
            // Both queue types are empty in filteredElo
            return { error: 'Unranked' };
    }

};

export default fetchElo;
</code></pre>
<p>Deze fetch is een stuk ingewikkelder dan de vorige fetch, maar ik zal hem proberen uit te leggen.</p>
<p>Ik heb hier technieken gebruikt die ik eerder nooit had gebruikt, dus neem maar van mij aan dat het best een leuke uitdaging was om zo te werk te gaan.</p>
<p>In het begin zien we een herhaling van onze vorige fetch, de key opvragen en die stoppen in de url en hier hebben we de summerId nodig en sturen we die mee in de url leuk.</p>
<p>Maar dan beginnen we opeens over een filter te praten, nu word het wat ingewikkelder omdat we in onze fetch alleen maar de objecten willen hebben waar de queueType RANKED_SOLO_5x5 of waar de queueType RANKED_FLEX_SR is. Gebruiken wij hier de filter methode;</p>
<p>Dus de code hierboven filter de array summonerElo gebaseerd op de queueType van de elementen die aanwezig zijn in de array. Als die overeenkomen stuurt hij simpelweg een nieuwe array met de elementen waar wij op wouden filteren 🙂</p>
<p>De filter() methode zelf word gebruikt dus om arrays te filteren op basis van een voorwaarde. Het neemt zoals je ziet een callback functie als argument, en deze functie moet een true of false return voor de elementen in de array. En alleen de elementen die true zijn worden terug gestuurd als nieuwe array met de filter() methode. Hopelijk is dat wat duidelijk voor mij gelukkig wel.</p>
<p>Vervolgens beginnen we dus met een switch statement aka geen if else if else if eflsef etc. In ons geval gebruiken we het switch statement om een bepaalde actie uit te voeren. We zetten het switch statement op true zodat het switch statement werkt.</p>
<blockquote>
<p>Google search naar een switch statement in JavaScript</p>
</blockquote>
<ul>
<li>Een switch statement vergelijkt de waarde van een expressie met de waarden in verschillende cases.</li>
<li>Als de waarde van de expressie overeenkomt met de waarde in een case, wordt de bijbehorende code in die case uitgevoerd.</li>
<li>Als er geen overeenkomende case wordt gevonden, wordt de code in de &quot;default&quot; case uitgevoerd (als deze aanwezig is).</li>
<li>De switch statement stopt met het uitvoeren van code zodra er een overeenkomende case is gevonden en de bijbehorende code is uitgevoerd.</li>
</ul>
<p>Vervolgens gebruiken we na onze filteredElo de methode some. Ik zelf had geen idee wat some() was dus dat heb ik even gegoogled and I quote;</p>
<blockquote>
<p>some() methode</p>
<p>De some() methode in JavaScript wordt gebruikt om te controleren of minstens één element in een array voldoet aan de voorwaarde die wordt gegeven in de callback functie.</p>
<p>De some() methode neemt een callback functie als argument en voert deze functie uit voor elk element in de array. De callback functie moet een waar of onwaar waarde retourneren op basis van een bepaalde voorwaarde die wordt geëvalueerd voor elk element.</p>
<p>Als minstens één element voldoet aan de voorwaarde in de callback functie, retourneert some() true. Als geen enkel element voldoet aan de voorwaarde, retourneert some() false.</p>
</blockquote>
<p>Dus in ons geval controleren we of er minsten 1 element in de array filteredElo bestaat met een bepaalde waarde van de queueType. Bijvoorbeeld, de eerste case in de switch statement gebruikt some() om te controleren of &quot;filteredElo&quot; minstens 1 element bevat met de waarde &quot;RANKED_SOLO_5x5&quot; en minstens 1 element bevat met de waarde &quot;RANKED_FLEX_SR&quot;. En dan returnen we de nieuwe array.</p>
<p>Als dit het geval checken we in switch 2 of we een alleen een RANKED_SOLO_5X5 in de array hebben staan. Als dat zo is dan maken we een nieuwe const aan en filteren wij de al gefilterde array opnieuw, en dan willen wij alleen de soloElo meenemen omdat die alleen relevant is als ik het goed uitleg :).</p>
<h2>Handlers &amp; Helpers</h2>
<p>Nou genoeg over fetches laten we het hebben over de handlers en helpers.</p>
<p>In onze app.js zien we dat we maar 20 regels code hebben dat is super fijn, want dat betekent dat alles gedeeltelijk is verdeeld in bestanden.
3. App.js</p>
<pre><code class="language-jsx">
import handleSearch from &quot;./handlers/handleSearch.js&quot;;
import handleChampions from &quot;./handlers/handleChampions.js&quot;;

const inputField = document.getElementById('search-summoner')
const displayTopChampions = document.getElementById('top-6-champions')

inputField.addEventListener(&quot;change&quot;, handleSearch);
displayTopChampions.addEventListener('click', handleChampions);

async function displayData() {
    console.log('hey')
    ***await handleSearch()***
    console.log('ho')
    await handleChampions()
}

displayData();
</code></pre>
<p>Zoals we hierboven zien, importeren we de searchhandler en de championhandler deze zijn allebei hartstikke belangrijk voor onze app.</p>
<p>Maar eerst we zien dat we een inputfield definen en een ander element definen en de id’s direct ophalen net zoals hoe ze staan in de html.</p>
<p>Vervolgens maken we een asynchrone functie aan displayData(), hier vond ik het namelijk handig om alle data te laten zien.</p>
<p>We zien dat we eerst moeten wachten tot de handleSearch klaar is, laten we daar dan meteen naar toe gaan.</p>
<ol>
<li>handleSearch()</li>
</ol>
<pre><code class="language-jsx">import fetchSummoner from &quot;../fetch/fetchSummoner.js&quot;;
import fetchElo from &quot;../fetch/fetchElo.js&quot;;
import {getQueueData} from &quot;../helpers/getQueueData.js&quot;;

const inputField = document.getElementById('search-summoner')

1 export default async function handleSearch() {
    2 window.location.href = &quot;#ranked-details&quot;;

    3 const username = inputField.value;
    4 const summoner = await fetchSummoner(username);
    5 const summonerId = summoner.id
    6 const summonerElo = await fetchElo(summonerId)

    7 const soloQueueData = getQueueData(summonerElo, 'RANKED_SOLO_5x5');
    8 const flexQueueData = getQueueData(summonerElo, 'RANKED_FLEX_SR');

    9 const summonerName = document.getElementById(&quot;summoner-name&quot;);
    10 const summonerLevel = document.getElementById(&quot;summoner-level&quot;);

    11 const summonerTierSolo = document.getElementById('summoner-tier-solo')
    12 const summonerResultsSolo = document.getElementById('summoner-result-solo')
    13 const summonerResultSumSolo = document.getElementById('summoner-result-sum-solo')
    14 const summonerLPSolo = document.getElementById('summoner-lp-solo')
    15 const summonerTierIconSolo = document.getElementById('ranked-icon-solo')

    16 const summonerTierFlex = document.getElementById('summoner-tier-flex')
    17 const summonerResultsFlex = document.getElementById('summoner-result-flex')
    18 const summonerResultSumFlex = document.getElementById('summoner-result-sum-flex')
    19 const summonerLPFlex = document.getElementById('summoner-lp-flex')
    20 const summonerTierIconFlex = document.getElementById('ranked-icon-flex')

    // set the text content of the &lt;p&gt; element to the summoner's name and level
    21 summonerName.textContent = summoner.name;
    22 summonerLevel.textContent = summoner.summonerLevel;

    23 const summonerIconMini = document.getElementById('summoner-icon');
    24 summonerIconMini.src = `https://ddragon.leagueoflegends.com/cdn/13.3.1/img/profileicon/${summoner.profileIconId}.png`;

    25 summonerTierIconSolo.src = soloQueueData.iconSrc;
    26 summonerTierSolo.textContent = soloQueueData.tier;
    27 summonerLPSolo.textContent = soloQueueData.lp;
    28 summonerResultsSolo.textContent = soloQueueData.results;
    29 summonerResultSumSolo.textContent = soloQueueData.winRate;

    30 summonerTierIconFlex.src = flexQueueData.iconSrc;
    31 summonerTierFlex.textContent = flexQueueData.tier;
    32 summonerLPFlex.textContent = flexQueueData.lp;
    33 summonerResultsFlex.textContent = flexQueueData.results;
    34 summonerResultSumFlex.textContent = flexQueueData.winRate;
}
</code></pre>
<p>Het lijkt mij handig om stapgewijs uit te leggen wat deze code allemaal doet, om het wat makkelijker te maken voor mij en voor de lezer heb ik de regels genummerd.</p>
<p>Eerst importeren we de fetches die nodig zijn om de search te laten slagen, we hebben uiteraard zoals we al weten de summoner nodig. Zijn elo nodig de queueData helper? En waarom importeer ik hem met een {} implaats van normaal net als de andere laat ik dat even kort uitleggen en daarna gaan we verder met de handleSearch. Beloofd.</p>
<p>De reden waarom we de accolades '{}' gebruiken rond de geïmporteerde functie &quot;getQueueData&quot; is omdat we slechts 1 functie importeren en deze specifiek willen aangeven. Als we alle functies, objecten of variabelen uit het externe bestand willen importeren, kunnen we de volgende code gebruiken:</p>
<pre><code class="language-jsx">import * as helperFunctions from &quot;../helpers/getQueueData.js&quot;;
</code></pre>
<p>Ik heb voornu het zo gedaan omdat ik niet weet of er meerdere queueTypes bij gaan komen bijvoorbeeld die voor TFT of misschien later voor valorant.</p>
<ol>
<li>getQueueData()</li>
</ol>
<pre><code class="language-jsx">export const getQueueData = (summonerElo, queueType) =&gt; {
    const elo = summonerElo.find(function (elo) {
        return elo.queueType === queueType;
    });

    if (!elo) {
        return {
            tier: 'Unranked',
            lp: '0 LP',
            results: '0 W 0 L',
            winRate: '0%',
            iconSrc: '&lt;https://raw.communitydragon.org/latest/plugins/rcp-fe-lol-shared-components/global/default/unranked.png&gt;'
        };
    }

    const filteredElo = elo.tier.replace(/\\d+/g, '').toLowerCase();
    const tier = elo.tier + ' ' + elo.rank;
    const lp = elo.leaguePoints + ' LP';
    const results = `${elo.wins} W ${elo.losses} L`;
    const winRate = ((elo.wins / (elo.wins + elo.losses)) * 100).toFixed(2) + '%';

    return {
        tier,
        lp,
        results,
        winRate,
        iconSrc: `https://raw.communitydragon.org/latest/plugins/rcp-fe-lol-shared-components/global/default/${filteredElo}.png`,
    };
};
</code></pre>
<p>De code die je hierboven staat defineerd dus een functie getQueueData, die twee argumenten heeft summonerElo en queueType. Mijn doel van deze functie was om gegevens van de speler voor een bepaalde gamemode te verzamelen en te rangschikken, ordenen whatever in een object.</p>
<p>Eerste wat de functie doet is het zoeken naar een gamemode die in de summerElo array zit met behulp van de find method.</p>
<p>In onze code word find dus gebruikt om de queuetype element te vinden in de summonerElo array. Vervolgens word dat element toegewezen aan het de variabele elo.</p>
<p>In ons geval als een speler niet een bepaalde gamemode heeft, word een standaard Unranked tier object mee terug gestuurd met wat hardcoded waardes.</p>
<p>Als een gamemode wel word gevonden, word er een aantal variables aangemaakt die gebruikt worden om de gegevns de rangschikken. filteredElo word dan gebruikt om het type rank te bepalen. (iron,bronze,gold etc.) En tier,lp,results,winrate spreken denk ik voor zich.</p>
<blockquote>
<p>De <strong><code>find()</code></strong>
methode is een array-methode in JavaScript die een enkel element van de array teruggeeft op basis van de waarde van een bepaalde eigenschap. Het accepteert een callback-functie als argument, die op elk element van de array wordt uitgevoerd totdat een element overeenkomt met de voorwaarde die in de functie wordt gegeven. Als er geen element in de array overeenkomt met de voorwaarde, dan wordt <strong><code>undefined</code></strong>
teruggestuurd.</p>
</blockquote>
<p>Nu gaan we weer terug naar de handleSearch() maak je geen zorgen je hoeft niet de moeite te doen om naar boven te scrollen.</p>
<ol>
<li>handleSearch() for real now</li>
</ol>
<pre><code class="language-jsx">import fetchSummoner from &quot;../fetch/fetchSummoner.js&quot;;
import fetchElo from &quot;../fetch/fetchElo.js&quot;;
import {getQueueData} from &quot;../helpers/getQueueData.js&quot;;

const inputField = document.getElementById('search-summoner')

1 export default async function handleSearch() {
    2 window.location.href = &quot;#ranked-details&quot;;

    3 const username = inputField.value;
    4 const summoner = await fetchSummoner(username);
    5 const summonerId = summoner.id
    6 const summonerElo = await fetchElo(summonerId)

    7 const soloQueueData = getQueueData(summonerElo, 'RANKED_SOLO_5x5');
    8 const flexQueueData = getQueueData(summonerElo, 'RANKED_FLEX_SR');

    9 const summonerName = document.getElementById(&quot;summoner-name&quot;);
    10 const summonerLevel = document.getElementById(&quot;summoner-level&quot;);

    11 const summonerTierSolo = document.getElementById('summoner-tier-solo')
    12 const summonerResultsSolo = document.getElementById('summoner-result-solo')
    13 const summonerResultSumSolo = document.getElementById('summoner-result-sum-solo')
    14 const summonerLPSolo = document.getElementById('summoner-lp-solo')
    15 const summonerTierIconSolo = document.getElementById('ranked-icon-solo')

    16 const summonerTierFlex = document.getElementById('summoner-tier-flex')
    17 const summonerResultsFlex = document.getElementById('summoner-result-flex')
    18 const summonerResultSumFlex = document.getElementById('summoner-result-sum-flex')
    19 const summonerLPFlex = document.getElementById('summoner-lp-flex')
    20 const summonerTierIconFlex = document.getElementById('ranked-icon-flex')

    // set the text content of the &lt;p&gt; element to the summoner's name and level
    21 summonerName.textContent = summoner.name;
    22 summonerLevel.textContent = summoner.summonerLevel;

    23 const summonerIconMini = document.getElementById('summoner-icon');
    24 summonerIconMini.src = `https://ddragon.leagueoflegends.com/cdn/13.3.1/img/profileicon/${summoner.profileIconId}.png`;

    25 summonerTierIconSolo.src = soloQueueData.iconSrc;
    26 summonerTierSolo.textContent = soloQueueData.tier;
    27 summonerLPSolo.textContent = soloQueueData.lp;
    28 summonerResultsSolo.textContent = soloQueueData.results;
    29 summonerResultSumSolo.textContent = soloQueueData.winRate;

    30 summonerTierIconFlex.src = flexQueueData.iconSrc;
    31 summonerTierFlex.textContent = flexQueueData.tier;
    32 summonerLPFlex.textContent = flexQueueData.lp;
    33 summonerResultsFlex.textContent = flexQueueData.results;
    34 summonerResultSumFlex.textContent = flexQueueData.winRate;
}
</code></pre>
<p>Nu we wat meer informatie hebben door onze helper uit te leggen kunnen we verder.</p>
<p>Op regel 1 exporteren we de functie handleSearch simpel.</p>
<p>Regel 2 hebben we een soort van cheat code, elke keer als de persoon klaar is met zijn input en vaak dus op enter klikt word hij meteen doorgeschoven naar de overlay waar zijn rank staat.</p>
<p>Regel 3 geven we aan de de username variable de value is van het input veld en op Regel 4 gebruiken wij meteen die gebruikersnaam voor onze fetch. Nadat we die hebben gedaan pakken wij het id van onze summoner zodat wij op regel 6 zijn elo gegevens kunnen ophalen.</p>
<p>Regel 7 tot regel 8 zien we onze helper in actie, zoals we nog weten kijken we dus naar de ququdata in de summonerElo array en kijken we of het relevant is voor soloduo of flex queue.</p>
<p>Regel 9 tot 20 spreken voor zich had cleaner gekunt maar ja it is what it is</p>
<p>Reegel 21 tot 22  is de data gebruiken die we hebben gekregen en die opvullen doormiddel van dom manipulatie.</p>
<p>regel 23 tot 24 is het setten van de summonerIcon.</p>
<p>en regel 25 tot 29 is de data van zoals we nog weten van de helper alle soloqueuedata</p>
<p>en 30 tot 34 alles van de flex queue.</p>
<p>En er word automatisch dus iets aangemaakt als het unranked is</p>
<p>Dat was de handleSearch() hopelijk valt alles nog te volgen, we zijn namelijk bijna klaar.</p>
<ol>
<li>handleChampions.js</li>
</ol>
<pre><code class="language-jsx">2. import fetchMasteryBySummonerId from &quot;../fetch/fetchMasteryBySummonerId.js&quot;;
3. import fetchChampions from &quot;../fetch/fetchChampions.js&quot;;
4. import getFilteredName from &quot;../helpers/getFilteredName.js&quot;;
5. import fetchSingleChampion from &quot;../fetch/fetchSingleChampion.js&quot;;
6.
7. const inputField = document.getElementById('search-summoner')
8. /*De eerste regel van de code creëert een leeg object champions.*/
9. let champions = {};
10. export default async function handleChampions() {
11.     const summonerName = inputField.value;
12.     const summoner = await fetchSummoner(summonerName);
13.     const summonerId = summoner.id;
14.     const summonerMastery = await fetchMasteryBySummonerId(summonerId);
15.     const championData = await fetchChampions();
16.
17.     console.log(championData);
18.
19.     //Thanks maijla? voor het verhelderen van mijn eigen code
20.     //In baby language, I try to loop through the championsData object.
21.     /*Gebuik methode forEach() op de array van keys van de championData-data-object
22.      om elk individueel championobject in championData te doorlopen. */
23.     Object.keys(championData.data).forEach(key =&gt; {
24.         //Here we could for example say its championsdata etc.266 =
25.         champions[championData.data[key].key] = championData.data[key].name;
26.     })
27.
28.     window.addEventListener('hashchange', changeChampion)
29.
30.     const currentHash = window.location.hash;
31.
32.     //sets default to the first champion in the array, instead of the hardcoded example
33.     if (currentHash) {
34.         const championHashId = summonerMastery[0].championId;
35.         const hashFilter = getFilteredName(champions[championHashId])
36.         window.location.hash = `${hashFilter}`;
37.     } else {
38.         window.location.hash = 'lol.com';
39.     }
40.
41.     async function changeChampion(event) {
42.         // get the selected champion ID from the hash
43.         const championSelector = window.location.hash.slice(1);
44.
45.         //OBJECT.VALUES en kEYS zijn ZO GOATED WHAT THE FUCKKKKKKKKKKK DUDE
46.         const selectedChampion = Object.values(championData.data).find(champion =&gt; {
47.             return champion.id === championSelector;
48.         });
49.
50.         if (selectedChampion) {
51.             //todo could be cleaner but works for now okay .. i needed the epic lore
52.
53.             const filteredName = getFilteredName(selectedChampion.id)
54.             const championBackground = document.querySelector('.champion-background');
55.             const loader = document.querySelector('.champion-background-loading')
56.
57.             const backgroundImg = new Image();
58.             backgroundImg.onload = function () {
59.                 setTimeout(async () =&gt; {
60.                     const filteredSingleChampionName = getFilteredName(selectedChampion.name)
61.                     const singularData = await fetchSingleChampion(filteredSingleChampionName)
62.                     console.log(singularData)
63.                     document.getElementById('champion-click-name').textContent = selectedChampion.name;
64.                     document.getElementById('champion-click-title').textContent = selectedChampion.title;
65.                     document.getElementById('champion-click-bio').textContent = singularData.lore;
66.                     championBackground.style.backgroundImage = `url(${this.src})`
67.                     loader.style.display = 'none'
68.                 }, 500)
69.             }
70.             backgroundImg.src = `https://ddragon.leagueoflegends.com/cdn/img/champion/splash/${filteredName}_0.jpg`
71.             loader.style.display = 'block';
72.
73.         }
74.     }
75.
76. // loop through  champion portraits and add click event listeners to their links
77.     const championLinks = document.querySelectorAll('.champion-portrait-link');
78.     championLinks.forEach(link =&gt; {
79.         link.addEventListener('click', (event) =&gt; {
80.             event.preventDefault();
81.             window.location.hash = link.dataset.championId;
82.         });
83.     });
84.
85.     console.log(champions);
86.     const championPortraits = document.querySelector('.champion-slider-style');
87.     championPortraits.innerHTML = '';
88.
89.     const championMasteryLevel = document.getElementById('champion-click-level')
90.     const championMasteryPoints = document.getElementById('champion-click

91. -points')
92.     const championMasteryChest = document.getElementById('champion-click-chest')
93.     championMasteryLevel.onload = function () {
94.         console.log('Image loaded successfully');
95.     };
96.     //Start the loop so, we loop through our top 6 champions
97.     for (let i = 0; i &lt; 6; i++) {
98.
99.         console.log(summonerMastery[i])
100.         const championId = summonerMastery[i].championId;
101.         const championName = champions[championId];
102.         const masteryLevel = summonerMastery[i].championLevel;
103.         const masteryPoints = summonerMastery[i].championPoints;
104.
105.         const chestGrantedUrl = '&lt;https://raw.communitydragon.org/7.23/plugins/rcp-fe-lol-champion-mastery-notifications/unknown/bcc5aff41f45fe6b.png&gt;';
106.         const chestNotGrantedUrl = '&lt;https://i.ibb.co/L6f6hwy/no-mastery.png&gt;';
107.
108.         // Create a new li element for the champion portrait
109.         const championPortrait = document.createElement('li');
110.         championPortrait.classList.add('single-champion-slider');
111.
112.         // Create an image element for the champion icon
113.         const champImg = document.createElement('img');
114.
115.         const championPortraitName = document.createElement('p');
116.
117.         championPortraitName.textContent = championName
118.
119.         const championLink = document.createElement('a');
120.         const filteredName2 = getFilteredName(champions[championId])
121.         championLink.href = `#${filteredName2}`
122.
123.         //Coole hack btw  [^\\\\w\\\\s] is zelfde als [^a-zA-Z0-9\\\\s] / Regex voor het replacen van de ' en wat whitespace en special caharcaters
124.         //todo regex for &amp; and .'s ex: Dr. Mundo, Nunu &amp; Willump
125.         const filteredName = getFilteredName(championName)
126.         champImg.src = `https://ddragon.leagueoflegends.com/cdn/11.20.1/img/champion/${filteredName}.png`;
127.
128.         // cool trick updating champ data from here
129.         championPortrait.addEventListener('click', () =&gt; {
130.             setTimeout(() =&gt; {
131. championMasteryLevel.src = `https://raw.communitydragon.org/7.23/plugins/rcp-fe-lol-champion-mastery-notifications/global/default/assets/cm_rank_up/${masteryLevel}.png`;
132. championMasteryPoints.textContent = `${masteryPoints} points`;
133.//ternary operator very cool as well
134. const chestImageSrc = summonerMastery[i].chestGranted ? chestGrantedUrl : chestNotGrantedUrl;
135. championMasteryChest.innerHTML = `&lt;img src=&quot;${chestImageSrc}&quot; alt=&quot;Chest granted?&quot;/&gt;`;
136.
137.             }, 400.05)
138.         });
139.
140.         championPortrait.appendChild(champImg);
141.         championPortrait.appendChild(championPortraitName);
142.         championPortraits.appendChild(championPortrait);
143.         championLink.appendChild(championPortrait);
144.         championPortraits.appendChild(championLink);
145.
146.     }
147.
148. }

</code></pre>
<p>Is there anything specific you would like me to explain or discuss?</p>
<p>Dit vond ik het meest frustrerende bestand om in te werken, ik heb wel in dit bestand het meeste geleerd en hopelijk kan ik dit ook toepassen in de volgende projecten.</p>
<p>Ik heb die nieuwe ai van Notion mijn code laten numeren, dat ging niet zo lekker als ik dacht maar we redden ons wel ;).</p>
<p>Op regel 3 zien we weer 1 van onze helpers, maak je geen zorgen deze helper is heel klein.</p>
<pre><code class="language-jsx">export default function getFilteredName(string) {
    return string.replace(/[^a-zA-Z0-9\\s]/g, '').replace(/^(...)(.)/, (_, firstThree, fourth) =&gt; firstThree + fourth.toLowerCase()).replace(/\\s+/g, '');
}
</code></pre>
<p>Simpel weg gewoon zodat ik mijzelf niet continue hoef te herhalen. Maar goed nu verder de code in.</p>
<p>Regel 7 van de code creëert een leeg object champions. En nu word het heel interessant namelijk we gebruiken vervolgens de methode forEach() op de array van keys van de championData-object om elk individueel championobject in championData te doorlopen. Hele mond vol ik moest het ook 2-10x lezen en doen voordat ik het begreep. En nog snap ik het soms eventjes niet.</p>
<p>Voor elk championobject voeg je vervolgens een eigenschap genaamd key en de naam van de champion toe als de waarde van het object champions.</p>
<p>Zo wordt een nieuw object champions gecreëerd waarbij de sleutel gelijk is aan de key van het championobject en de waarde gelijk is aan de naam van de kampioen.</p>
<blockquote>
<p><strong><code>hashchange</code></strong>
is een event dat in JavaScript wordt afgevuurd wanneer de hash-waarde in de URL van de huidige pagina verandert. De hash-waarde is het deel van de URL dat na het #-symbool komt, en kan worden gebruikt om te navigeren naar verschillende secties op een webpagina zonder de pagina opnieuw te laden.</p>
</blockquote>
<p>Daarna voeg je een event listener toe voor het hashchange-event, zodat de changeChampion function word uitgevoerd, telkens wanneer de hash-waarde van de url veranderd word elke keer als ik dus op een andere champion klik in ons geval.</p>
<p>Regel 33 tot 39</p>
<pre><code class="language-jsx">if (currentHash) {
34.         const championHashId = summonerMastery[0].championId;
35.         const hashFilter = getFilteredName(champions[championHashId])
36.         window.location.hash = `${hashFilter}`;
37.     } else {
38.         window.location.hash = 'lol.com';
39.     }
</code></pre>
<p>Maak ik een standaard waarde voor de achtergrond foto en data, zodat als de persoon op de knop van top 6 champions geklikt heeft. Hij niet nog een keer hoeft te klikken op een portrait om zijn nummer 1 champion te zien. Nu word die meteen weergeven. De else statement ben ik vergeten te wijzigen oeps.</p>
<p>Ik maak een functie aan genaamd changeChampion,</p>
<p>En wanneer de hashtag veranderd haal ik de geselecteerde champion id doormiddel van de method slice().</p>
<blockquote>
<p>De <strong><code>slice()</code></strong>
methode in JavaScript wordt gebruikt om een deel van een string te selecteren en dit deel terug te geven als een nieuwe string. Het accepteert twee parameters: de startpositie en de eindpositie van de selectie. Als de eindpositie niet wordt opgegeven, selecteert de methode alle tekens vanaf de startpositie tot het einde van de string.</p>
</blockquote>
<pre><code class="language-jsx">43.         const championSelector = window.location.hash.slice(1);
</code></pre>
<p>Dus in ons geval haal regel 43 de gedeelte van de url ACHTER het #(die is de eerste) teken weg en slaat die op als de variable championSelector. Dit omdat we verschillende geselecteerde champions willen ophalen en die weer willen doorgeven aan changeChampion als er een wijziging komt vna de hashes als ik het goed heb begrepen. Dus dan is het weer een # anders zouden we bijvoorbeeld #Ashe krijgen en als we ergens zouden kilikke krijgen we #Ashe#Ashe</p>
<pre><code class="language-jsx">
45.         //OBJECT.VALUES en kEYS zijn ZO GOATED WHAT THE FUCKKKKKKKKKKK DUDE
46.        46 const selectedChampion = Object.values(championData.data).find(champion =&gt; {
47.        47    return champion.id === championSelector;
48.         });
</code></pre>
<p>Op regel 46 en 47 wordt de dataset van de champions, die is opgeslagen in championData,data, doorzocht met behulp van de Object.values methode. Die maakt de waarde van de array championData.data naar een array die vervolgens kan worden gebruikt door de methode find om daar te zoeken naar een champion in de array, waarvan de ig gelijk is aan de championSelector zoja? Word die opgeslagen in de selectedChampion. Ik vind deze nogs teeds lastig en zou m niet 1 2 3 uit mijn losse pols schrijven, gewoon omdat ik m niet helemaal begrijp.</p>
<pre><code class="language-jsx">50.         if (selectedChampion) {
51.             //todo could be cleaner but works for now okay .. i needed the epic lore
52.
53.             const filteredName = getFilteredName(selectedChampion.id)
54.             const championBackground = document.querySelector('.champion-background');
55.             const loader = document.querySelector('.champion-background-loading')
56.
57.             const backgroundImg = new Image();
58.             backgroundImg.onload = function () {
59.                 setTimeout(async () =&gt; {
60.                     const filteredSingleChampionName = getFilteredName(selectedChampion.name)
61.                     const singularData = await fetchSingleChampion(filteredSingleChampionName)
62.                     console.log(singularData)
63.                     document.getElementById('champion-click-name').textContent = selectedChampion.name;
64.                     document.getElementById('champion-click-title').textContent = selectedChampion.title;
65.                     document.getElementById('champion-click-bio').textContent = singularData.lore;
66.                     championBackground.style.backgroundImage = `url(${this.src})`
67.                     loader.style.display = 'none'
68.                 }, 500)
69.             }
70.             backgroundImg.src = `https://ddragon.leagueoflegends.com/cdn/img/champion/splash/${filteredName}_0.jpg`
71.             loader.style.display = 'block';
72.
73.         }
74.     }
</code></pre>
<p>Nou als we een champion hebben, dan moeten we natuurlijk die naam eerst filteren anders krijgen we problemen net als Kai’sa ⇒ Kaisa. Vervolgens selected we de achtergrond div en de loader div.</p>
<p>En hier komt iets wat ik gewoon even heel lang niet begreep, en ik snap eerlijk gezegd niet hoe het werkt. Ik leg het uit hoe ik het zie:</p>
<p>Ik maak een nieuw object genaamd Image(). ← Maar ik kan geen eigen naam geven aan dit object, want blijkbaar is het een javascript object duidelijk.</p>
<blockquote>
<p>De <strong><code>onload</code></strong> methode is een event handler die wordt uitgevoerd wanneer een afbeelding of ander element succesvol is geladen. Het event wordt geactiveerd zodra de bron van de afbeelding is geladen en de browser deze volledig in het geheugen heeft geladen. Dit is handig wanneer je bijvoorbeeld een afbeelding dynamisch laadt en zeker wilt weten dat deze volledig is geladen voordat je er verdere bewerkingen op uitvoert. In de context van de genoemde code zorgt de <strong><code>onload</code></strong> methode ervoor dat de afbeelding pas getoond wordt nadat deze volledig is geladen, zodat het niet halverwege het laden van de afbeelding te zien is.</p>
</blockquote>
<p>Vervolgens zetten we deze backgroundImg in een .onLoad ik volg het nog we maken een nieuwe lege functie waar een setTimeOut in zit die is asynchroon omdat we moeten wachten op de singlechampion tot nu toe helder.</p>
<p>Wat ik niet snap is dat we dus nu de championBackground.style.backgroundImage = oh ik snap het nu wel.</p>
<p>We zetten de url van de image naar ${this(backgroundimg.src} als ik het goed zeg..</p>
<p>En vervolgens de loader naar display none als hij niet nodig is en een interval van 500ms.</p>
<p>Daarna zetten we de source van de background img naar de juiste url met de filterename variable voor de champions.</p>
<p>En als er iets laad dan word de loader laten zien. Cool typen doet wonderen.</p>
<pre><code class="language-jsx">77.     const championLinks = document.querySelectorAll('.champion-portrait-link');
78.     championLinks.forEach(link =&gt; {
79.         link.addEventListener('click', (event) =&gt; {
80.             event.preventDefault();
81.             window.location.hash = link.dataset.championId;
82.         });
83.     });
</code></pre>
<p>Deze code selecteert alle HTML-elementen met de class 'champion-portrait-link' en voegt vervolgens aan elk element een 'click'-eventlistener toe.</p>
<p>Wanneer er op een van de elementen geklikt wordt (de 'click'-gebeurtenis wordt geactiveerd), wordt er een functie uitgevoerd waarin als eerste actie event.preventDefault() wordt opgeroepen.</p>
<blockquote>
<p><strong><code>event.preventDefault()</code></strong> zorgt ervoor dat de standaard actie van de click (in dit geval het volgen van de link) wordt voorkomen.</p>
</blockquote>
<p>Vervolgens wordt de waarde van het attribuut data-champion-id van de aangeklikte link gebruikt om de hash-waarde in de URL van de pagina te wijzigen. De hash-waarde in de URL begint met een hastag en kan worden gebruikt om informatie in de URL op te slaan zonder de pagina te hoeven herladen zoals ik eerder zei.</p>
<p>In ons geval wordt het  data-champion-id attribuut gebruikt om de id van de aangeklikte champion in de hash-waarde op te slaan, zodat deze later kan worden opgehaald en gebruikt in andere delen van de applicatie.</p>
<pre><code class="language-jsx">97.     for (let i = 0; i &lt; 6; i++) {
98.
99.         console.log(summonerMastery[i])
100.         const championId = summonerMastery[i].championId;
101.         const championName = champions[championId];
102.         const masteryLevel = summonerMastery[i].championLevel;
103.         const masteryPoints = summonerMastery[i].championPoints;
104.
105.         const chestGrantedUrl = '&lt;https://raw.communitydragon.org/7.23/plugins/rcp-fe-lol-champion-mastery-notifications/unknown/bcc5aff41f45fe6b.png&gt;';
106.         const chestNotGrantedUrl = '&lt;https://i.ibb.co/L6f6hwy/no-mastery.png&gt;';
107.
108.         // Create a new li element for the champion portrait
109.         const championPortrait = document.createElement('li');
110.         championPortrait.classList.add('single-champion-slider');
111.
112.         // Create an image element for the champion icon
113.         const champImg = document.createElement('img');
114.
115.         const championPortraitName = document.createElement('p');
116.
117.         championPortraitName.textContent = championName
118.
119.         const championLink = document.createElement('a');
120.         const filteredName2 = getFilteredName(champions[championId])
121.         championLink.href = `#${filteredName2}`
122.
123.         //Coole hack btw  [^\\\\w\\\\s] is zelfde als [^a-zA-Z0-9\\\\s] / Regex voor het replacen van de ' en wat whitespace en special caharcaters
124.         //todo regex for &amp; and .'s ex: Dr. Mundo, Nunu &amp; Willump
125.         const filteredName = getFilteredName(championName)
126.         champImg.src = `https://ddragon.leagueoflegends.com/cdn/11.20.1/img/champion/${filteredName}.png`;
127.
128.         // cool trick updating champ data from here
129.         championPortrait.addEventListener('click', () =&gt; {
130.             setTimeout(() =&gt; {
131. championMasteryLevel.src = `https://raw.communitydragon.org/7.23/plugins/rcp-fe-lol-champion-mastery-notifications/global/default/assets/cm_rank_up/${masteryLevel}.png`;
132. championMasteryPoints.textContent = `${masteryPoints} points`;
133.//ternary operator very cool as well
134. const chestImageSrc = summonerMastery[i].chestGranted ? chestGrantedUrl : chestNotGrantedUrl;
135. championMasteryChest.innerHTML = `&lt;img src=&quot;${chestImageSrc}&quot; alt=&quot;Chest granted?&quot;/&gt;`;
136.
137.             }, 400.05)
138.         });
</code></pre>
<p>We zijn al aan het einde van de code wat een journey was het ook hé, ik ga het namelijk niet hebben over de css.</p>
<p>Regel 97 beginnen we met een basic for loopje, variabele i = 0 en i &lt; 6 dus 6 champions en auto increment moet te begrijpen zijn.</p>
<p>Vervolgens log ik nog even om te kijken wat ik binnen heb gekregen, als het goed is altijd 6 dingen.</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/960cc6f0-e08c-4575-b344-64c71660b354/Screenshot_2023-03-09_at_07.19.03.png" alt="Screenshot 2023-03-09 at 07.19.03.png"></p>
<p>Vervolgens regel 100 tot 101 vragen we eesrst de <a href="http://champion.id">champion.id</a> op die hoort bij de mastery bijvoorbeeld 21. En daarna halen we naam op doormiddel van in het champions object te zoeken naar [21] in dit geval MissFortune.</p>
<p>105 en 106 spreken voorzichzelf</p>
<p>108 tot 121 zijn ook niet zo spannend.</p>
<p>125 tot 126 zien we dat we de icon ophalen voor de portraits, en ik geef de lezer wat tips over regex.</p>
<p>129 tot 137 heb ik gebouwd met inspiratie van mijn oude code hierboven, ik had verzonnen dat met elke klik ik de champion mastery level en points vervang. Want ik kreeg het op een andere manier niet aan de praat.</p>
<p>En vervolgens gebruiken we de ternary operater omdat we een boolean terug krijgen, dus ik vervang die inplaats van een saaie true of false met een leuke chestgrantedtrue en anders false. Met een interval die matcht met de background change.</p>
<p>Dat was mijn code als er nog vragen zijn hoor ik het graag, want ik heb ze namelijk soms ook 😄</p>
# Deep code dive 🤿

![Screenshot 2023-03-09 at 05.17.35.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dd8af620-a896-418f-b263-9b67e8958a7f/Screenshot_2023-03-09_at_05.17.35.png)

Na je geblessed te hebben met deze absoluut waardevolle achievement leek het mij handig om wat aandacht te besteden aan de code die ik de afgelopen weken heb beschreven.

### Mappenstructuur

Laten we eerst bij het “simpele” gedeelte beginnen, de mappenstructuur

![Screenshot 2023-03-09 at 05.22.26.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dc5362ee-f5f5-4eeb-8e8f-cdfe6bb17b5a/Screenshot_2023-03-09_at_05.22.26.png)

Zoals je ziet werken we in de spa map, deze map bestond al voordat we maar ook 1 wijziging hadden gemaakt aan ons project dus daar gaan we niet verder op in.

Ik heb gewerkt in 2 “hoofdmappen”, de temp map en de final map, en we zien ook een losse index.html en style.css die heeft geen map meer omdat die melk ging halen en niet meer terug kwam. Maar goed als jij het je nog goed kan herinneren heb je ongeveer 5 minuten geleden gelezen, dat ik werkte in een soort van testing-playground. Dit is de losse index.html die je ziet, vervolgens ging ik wat daar werkte uitvoeren in de temp map(de mobiele applicatie). En tot slot heb ik alles gebundeld van de temp map in de final map.

Ik zal even kort uitleggen wat mijn bedoeling was van deze mappen.

```
final/
├── assets/ Hier gingen alle media bestanden in
├── fetch/ Hier verzamelde ik al mijn fetch requests
├── handlers/ Hier verzamelde ik al mijn "grote" logica van mijn app
├── helpers/ Hier verzamelde ik handige helpers, waardoor ik mezelf niet zoveel hoefde te herhalen
├── app.js Het brein en hoofdbestand van onze app
├── webapp.html En de html
└── main.css En bijbehorende css
(styling.css word niet gebruikt en moet worden verwijderd)

```

### Fetches

Hier zien we ons fetch mapje bijvoorbeeld

```jsx
fetch/ Uitgeklapte fetch hoofdmap
├── fetchChampions.js 
├── fetchElo.js
├── fetchMasteryBySummoner.js
├── fetchSingleChampion.js
├── fetchSummoner.js

```

Ik pak er even 2 uit.

1. fetchSummoner.js

```jsx
import { getKey } from '/spa/src/api.js';

const key = getKey();

const fetchSummoner = async (summonerName) => {
    try {
        const summonerDataResponse = await fetch(`https://euw1.api.riotgames.com/lol/summoner/v4/summoners/by-name/${summonerName}?api_key=${key}`);
        if(!summonerDataResponse.ok) {
            throw new Error('No response between range 200-299');
        }
        const summoner = await summonerDataResponse.json();
        console.log(summoner)
        return summoner
    } catch (error) {
        console.error('error: username does not exist')
    }

};

export default fetchSummoner;
```

Hier zien we eigenlijk de belangrijkste fetch van de applicatie, de fetchSummoner. Dit is een relatief simpele fetch. We vragen eerst onze api key op dit doen we doormiddel van de import, deze import is alleen mogelijk als je type=module aangeeft bij de script tag anders werkt het niet.

```jsx
<script type="module" src="app.js"></script>
```

Vervolgens zien we in onze fetch dat het een asynchrone functie is en een summonerName graag wilt hebben. Doormiddel van de backticks maken we template literals of template strings whatever you prefer. Die geven ons de mogelijkheid om variables te gebruiken in een string doormiddel van de ${}. Verder zien we een vrij simpele try catch, ik zelf wist eerst niet wat de .ok methode deed. Maar ik kwam er dus achter dat hij checkt of je response in de range zit tussen 200 en 299 en dat zou prima moeten zijn. En als het dus !niet waar is, dan kan het zijn dat hij tussen deze responses zit 

| 400 | Bad request |
| --- | --- |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Data not found |
| 405 | Method not allowed |
| 415 | Unsupported media type |
| 429 | Rate limit exceeded |
| 500 | Internal server error |
| 502 | Bad gateway |
| 503 | Service unavailable |
| 504 | Gateway timeout |

En verder een simpele error in de console als de gebruiker niet bestaan, dan werkt verassend genoeg de hele app ook niet.

1. fetchElo.js

```jsx
import { getKey } from '/spa/src/api.js';

const key = getKey();
const fetchElo = async (summonerId) => {
    const summonerDataEloResponse = await fetch(`https://euw1.api.riotgames.com/lol/league/v4/entries/by-summoner/${summonerId}?api_key=${key}`);
    const summonerElo = await summonerDataEloResponse.json();

    const filteredElo = summonerElo.filter(elo => {
        //rito pls waarom is het niet RANKED_FLEX_5x5 dit koste mij weer 10 minuten ;(
        //have fail state in front end when placements are not finished for either :)
        return elo.queueType === 'RANKED_SOLO_5x5' || elo.queueType === 'RANKED_FLEX_SR';
    });

    switch (true) {
        case filteredElo.some(elo => elo.queueType === 'RANKED_SOLO_5x5') && filteredElo.some(elo => elo.queueType === 'RANKED_FLEX_SR'):
            // Both queue types are present in filteredElo, return the array
            console.log(filteredElo);
            return filteredElo;
        case filteredElo.some(elo => elo.queueType === 'RANKED_SOLO_5x5'):
            // Only RANKED_SOLO_5x5 is present in filteredElo
            const soloElo = filteredElo.filter(elo => elo.queueType === 'RANKED_SOLO_5x5');
            console.log(filteredElo);
            return soloElo.length > 0 ? soloElo : { error: 'RANKED_FLEX_5x5 data not found' };
        case filteredElo.some(elo => elo.queueType === 'RANKED_FLEX_SR'):
            // Only RANKED_FLEX_SR is present in filteredElo
            const flexElo = filteredElo.filter(elo => elo.queueType === 'RANKED_FLEX_SR');
            console.log(filteredElo);
            return flexElo.length > 0 ? flexElo : { error: 'RANKED_SOLO_5x5 data not found' };
        default:
            // Both queue types are empty in filteredElo
            return { error: 'Unranked' };
    }

};

export default fetchElo;
```

Deze fetch is een stuk ingewikkelder dan de vorige fetch, maar ik zal hem proberen uit te leggen.

Ik heb hier technieken gebruikt die ik eerder nooit had gebruikt, dus neem maar van mij aan dat het best een leuke uitdaging was om zo te werk te gaan. 

In het begin zien we een herhaling van onze vorige fetch, de key opvragen en die stoppen in de url en hier hebben we de summerId nodig en sturen we die mee in de url leuk. 

Maar dan beginnen we opeens over een filter te praten, nu word het wat ingewikkelder omdat we in onze fetch alleen maar de objecten willen hebben waar de queueType RANKED_SOLO_5x5 of waar de queueType RANKED_FLEX_SR is. Gebruiken wij hier de filter methode;

Dus de code hierboven filter de array summonerElo gebaseerd op de queueType van de elementen die aanwezig zijn in de array. Als die overeenkomen stuurt hij simpelweg een nieuwe array met de elementen waar wij op wouden filteren 🙂

De filter() methode zelf word gebruikt dus om arrays te filteren op basis van een voorwaarde. Het neemt zoals je ziet een callback functie als argument, en deze functie moet een true of false return voor de elementen in de array. En alleen de elementen die true zijn worden terug gestuurd als nieuwe array met de filter() methode. Hopelijk is dat wat duidelijk voor mij gelukkig wel.

Vervolgens beginnen we dus met een switch statement aka geen if else if else if eflsef etc. In ons geval gebruiken we het switch statement om een bepaalde actie uit te voeren. We zetten het switch statement op true zodat het switch statement werkt.

> Google search naar een switch statement in JavaScript
> 
- Een switch statement vergelijkt de waarde van een expressie met de waarden in verschillende cases.
- Als de waarde van de expressie overeenkomt met de waarde in een case, wordt de bijbehorende code in die case uitgevoerd.
- Als er geen overeenkomende case wordt gevonden, wordt de code in de "default" case uitgevoerd (als deze aanwezig is).
- De switch statement stopt met het uitvoeren van code zodra er een overeenkomende case is gevonden en de bijbehorende code is uitgevoerd.

Vervolgens gebruiken we na onze filteredElo de methode some. Ik zelf had geen idee wat some() was dus dat heb ik even gegoogled and I quote;

> some() methode
> 
> 
> De some() methode in JavaScript wordt gebruikt om te controleren of minstens één element in een array voldoet aan de voorwaarde die wordt gegeven in de callback functie.
> 
> De some() methode neemt een callback functie als argument en voert deze functie uit voor elk element in de array. De callback functie moet een waar of onwaar waarde retourneren op basis van een bepaalde voorwaarde die wordt geëvalueerd voor elk element.
> 
> Als minstens één element voldoet aan de voorwaarde in de callback functie, retourneert some() true. Als geen enkel element voldoet aan de voorwaarde, retourneert some() false.
> 

Dus in ons geval controleren we of er minsten 1 element in de array filteredElo bestaat met een bepaalde waarde van de queueType. Bijvoorbeeld, de eerste case in de switch statement gebruikt some() om te controleren of "filteredElo" minstens 1 element bevat met de waarde "RANKED_SOLO_5x5" en minstens 1 element bevat met de waarde "RANKED_FLEX_SR". En dan returnen we de nieuwe array.

Als dit het geval checken we in switch 2 of we een alleen een RANKED_SOLO_5X5 in de array hebben staan. Als dat zo is dan maken we een nieuwe const aan en filteren wij de al gefilterde array opnieuw, en dan willen wij alleen de soloElo meenemen omdat die alleen relevant is als ik het goed uitleg :).

## Handlers & Helpers

Nou genoeg over fetches laten we het hebben over de handlers en helpers.

In onze app.js zien we dat we maar 20 regels code hebben dat is super fijn, want dat betekent dat alles gedeeltelijk is verdeeld in bestanden. 
3. App.js

```jsx

import handleSearch from "./handlers/handleSearch.js";
import handleChampions from "./handlers/handleChampions.js";

const inputField = document.getElementById('search-summoner')
const displayTopChampions = document.getElementById('top-6-champions')

inputField.addEventListener("change", handleSearch);
displayTopChampions.addEventListener('click', handleChampions);

async function displayData() {
    console.log('hey')
    ***await handleSearch()***
    console.log('ho')
    await handleChampions()
}

displayData();
```

Zoals we hierboven zien, importeren we de searchhandler en de championhandler deze zijn allebei hartstikke belangrijk voor onze app. 

Maar eerst we zien dat we een inputfield definen en een ander element definen en de id’s direct ophalen net zoals hoe ze staan in de html.

Vervolgens maken we een asynchrone functie aan displayData(), hier vond ik het namelijk handig om alle data te laten zien. 

We zien dat we eerst moeten wachten tot de handleSearch klaar is, laten we daar dan meteen naar toe gaan.

1. handleSearch()

```jsx
import fetchSummoner from "../fetch/fetchSummoner.js";
import fetchElo from "../fetch/fetchElo.js";
import {getQueueData} from "../helpers/getQueueData.js";

const inputField = document.getElementById('search-summoner')

1 export default async function handleSearch() {
    2 window.location.href = "#ranked-details";

    3 const username = inputField.value;
    4 const summoner = await fetchSummoner(username);
    5 const summonerId = summoner.id
    6 const summonerElo = await fetchElo(summonerId)

    7 const soloQueueData = getQueueData(summonerElo, 'RANKED_SOLO_5x5');
    8 const flexQueueData = getQueueData(summonerElo, 'RANKED_FLEX_SR');

    9 const summonerName = document.getElementById("summoner-name");
    10 const summonerLevel = document.getElementById("summoner-level");

    11 const summonerTierSolo = document.getElementById('summoner-tier-solo')
    12 const summonerResultsSolo = document.getElementById('summoner-result-solo')
    13 const summonerResultSumSolo = document.getElementById('summoner-result-sum-solo')
    14 const summonerLPSolo = document.getElementById('summoner-lp-solo')
    15 const summonerTierIconSolo = document.getElementById('ranked-icon-solo')

    16 const summonerTierFlex = document.getElementById('summoner-tier-flex')
    17 const summonerResultsFlex = document.getElementById('summoner-result-flex')
    18 const summonerResultSumFlex = document.getElementById('summoner-result-sum-flex')
    19 const summonerLPFlex = document.getElementById('summoner-lp-flex')
    20 const summonerTierIconFlex = document.getElementById('ranked-icon-flex')

    // set the text content of the <p> element to the summoner's name and level
    21 summonerName.textContent = summoner.name;
    22 summonerLevel.textContent = summoner.summonerLevel;

    23 const summonerIconMini = document.getElementById('summoner-icon');
    24 summonerIconMini.src = `https://ddragon.leagueoflegends.com/cdn/13.3.1/img/profileicon/${summoner.profileIconId}.png`;

    25 summonerTierIconSolo.src = soloQueueData.iconSrc;
    26 summonerTierSolo.textContent = soloQueueData.tier;
    27 summonerLPSolo.textContent = soloQueueData.lp;
    28 summonerResultsSolo.textContent = soloQueueData.results;
    29 summonerResultSumSolo.textContent = soloQueueData.winRate;

    30 summonerTierIconFlex.src = flexQueueData.iconSrc;
    31 summonerTierFlex.textContent = flexQueueData.tier;
    32 summonerLPFlex.textContent = flexQueueData.lp;
    33 summonerResultsFlex.textContent = flexQueueData.results;
    34 summonerResultSumFlex.textContent = flexQueueData.winRate;
}
```

Het lijkt mij handig om stapgewijs uit te leggen wat deze code allemaal doet, om het wat makkelijker te maken voor mij en voor de lezer heb ik de regels genummerd.

Eerst importeren we de fetches die nodig zijn om de search te laten slagen, we hebben uiteraard zoals we al weten de summoner nodig. Zijn elo nodig de queueData helper? En waarom importeer ik hem met een {} implaats van normaal net als de andere laat ik dat even kort uitleggen en daarna gaan we verder met de handleSearch. Beloofd.

De reden waarom we de accolades '{}' gebruiken rond de geïmporteerde functie "getQueueData" is omdat we slechts 1 functie importeren en deze specifiek willen aangeven. Als we alle functies, objecten of variabelen uit het externe bestand willen importeren, kunnen we de volgende code gebruiken:

```jsx
import * as helperFunctions from "../helpers/getQueueData.js";
```

Ik heb voornu het zo gedaan omdat ik niet weet of er meerdere queueTypes bij gaan komen bijvoorbeeld die voor TFT of misschien later voor valorant. 

1. getQueueData()

```jsx
export const getQueueData = (summonerElo, queueType) => {
    const elo = summonerElo.find(function (elo) {
        return elo.queueType === queueType;
    });

    if (!elo) {
        return {
            tier: 'Unranked',
            lp: '0 LP',
            results: '0 W 0 L',
            winRate: '0%',
            iconSrc: 'https://raw.communitydragon.org/latest/plugins/rcp-fe-lol-shared-components/global/default/unranked.png'
        };
    }

    const filteredElo = elo.tier.replace(/\d+/g, '').toLowerCase();
    const tier = elo.tier + ' ' + elo.rank;
    const lp = elo.leaguePoints + ' LP';
    const results = `${elo.wins} W ${elo.losses} L`;
    const winRate = ((elo.wins / (elo.wins + elo.losses)) * 100).toFixed(2) + '%';

    return {
        tier,
        lp,
        results,
        winRate,
        iconSrc: `https://raw.communitydragon.org/latest/plugins/rcp-fe-lol-shared-components/global/default/${filteredElo}.png`,
    };
};
```

De code die je hierboven staat defineerd dus een functie getQueueData, die twee argumenten heeft summonerElo en queueType. Mijn doel van deze functie was om gegevens van de speler voor een bepaalde gamemode te verzamelen en te rangschikken, ordenen whatever in een object. 

Eerste wat de functie doet is het zoeken naar een gamemode die in de summerElo array zit met behulp van de find method. 

In onze code word find dus gebruikt om de queuetype element te vinden in de summonerElo array. Vervolgens word dat element toegewezen aan het de variabele elo. 

In ons geval als een speler niet een bepaalde gamemode heeft, word een standaard Unranked tier object mee terug gestuurd met wat hardcoded waardes.

Als een gamemode wel word gevonden, word er een aantal variables aangemaakt die gebruikt worden om de gegevns de rangschikken. filteredElo word dan gebruikt om het type rank te bepalen. (iron,bronze,gold etc.) En tier,lp,results,winrate spreken denk ik voor zich.

> De **`find()`**
 methode is een array-methode in JavaScript die een enkel element van de array teruggeeft op basis van de waarde van een bepaalde eigenschap. Het accepteert een callback-functie als argument, die op elk element van de array wordt uitgevoerd totdat een element overeenkomt met de voorwaarde die in de functie wordt gegeven. Als er geen element in de array overeenkomt met de voorwaarde, dan wordt **`undefined`**
 teruggestuurd.
> 

Nu gaan we weer terug naar de handleSearch() maak je geen zorgen je hoeft niet de moeite te doen om naar boven te scrollen.

1. handleSearch() for real now

```jsx
import fetchSummoner from "../fetch/fetchSummoner.js";
import fetchElo from "../fetch/fetchElo.js";
import {getQueueData} from "../helpers/getQueueData.js";

const inputField = document.getElementById('search-summoner')

1 export default async function handleSearch() {
    2 window.location.href = "#ranked-details";

    3 const username = inputField.value;
    4 const summoner = await fetchSummoner(username);
    5 const summonerId = summoner.id
    6 const summonerElo = await fetchElo(summonerId)

    7 const soloQueueData = getQueueData(summonerElo, 'RANKED_SOLO_5x5');
    8 const flexQueueData = getQueueData(summonerElo, 'RANKED_FLEX_SR');

    9 const summonerName = document.getElementById("summoner-name");
    10 const summonerLevel = document.getElementById("summoner-level");

    11 const summonerTierSolo = document.getElementById('summoner-tier-solo')
    12 const summonerResultsSolo = document.getElementById('summoner-result-solo')
    13 const summonerResultSumSolo = document.getElementById('summoner-result-sum-solo')
    14 const summonerLPSolo = document.getElementById('summoner-lp-solo')
    15 const summonerTierIconSolo = document.getElementById('ranked-icon-solo')

    16 const summonerTierFlex = document.getElementById('summoner-tier-flex')
    17 const summonerResultsFlex = document.getElementById('summoner-result-flex')
    18 const summonerResultSumFlex = document.getElementById('summoner-result-sum-flex')
    19 const summonerLPFlex = document.getElementById('summoner-lp-flex')
    20 const summonerTierIconFlex = document.getElementById('ranked-icon-flex')

    // set the text content of the <p> element to the summoner's name and level
    21 summonerName.textContent = summoner.name;
    22 summonerLevel.textContent = summoner.summonerLevel;

    23 const summonerIconMini = document.getElementById('summoner-icon');
    24 summonerIconMini.src = `https://ddragon.leagueoflegends.com/cdn/13.3.1/img/profileicon/${summoner.profileIconId}.png`;

    25 summonerTierIconSolo.src = soloQueueData.iconSrc;
    26 summonerTierSolo.textContent = soloQueueData.tier;
    27 summonerLPSolo.textContent = soloQueueData.lp;
    28 summonerResultsSolo.textContent = soloQueueData.results;
    29 summonerResultSumSolo.textContent = soloQueueData.winRate;

    30 summonerTierIconFlex.src = flexQueueData.iconSrc;
    31 summonerTierFlex.textContent = flexQueueData.tier;
    32 summonerLPFlex.textContent = flexQueueData.lp;
    33 summonerResultsFlex.textContent = flexQueueData.results;
    34 summonerResultSumFlex.textContent = flexQueueData.winRate;
}
```

Nu we wat meer informatie hebben door onze helper uit te leggen kunnen we verder.

Op regel 1 exporteren we de functie handleSearch simpel.

Regel 2 hebben we een soort van cheat code, elke keer als de persoon klaar is met zijn input en vaak dus op enter klikt word hij meteen doorgeschoven naar de overlay waar zijn rank staat.

Regel 3 geven we aan de de username variable de value is van het input veld en op Regel 4 gebruiken wij meteen die gebruikersnaam voor onze fetch. Nadat we die hebben gedaan pakken wij het id van onze summoner zodat wij op regel 6 zijn elo gegevens kunnen ophalen.

Regel 7 tot regel 8 zien we onze helper in actie, zoals we nog weten kijken we dus naar de ququdata in de summonerElo array en kijken we of het relevant is voor soloduo of flex queue.

Regel 9 tot 20 spreken voor zich had cleaner gekunt maar ja it is what it is

Reegel 21 tot 22  is de data gebruiken die we hebben gekregen en die opvullen doormiddel van dom manipulatie.

regel 23 tot 24 is het setten van de summonerIcon.

en regel 25 tot 29 is de data van zoals we nog weten van de helper alle soloqueuedata

en 30 tot 34 alles van de flex queue.

En er word automatisch dus iets aangemaakt als het unranked is

Dat was de handleSearch() hopelijk valt alles nog te volgen, we zijn namelijk bijna klaar.

1. handleChampions.js

```jsx
2. import fetchMasteryBySummonerId from "../fetch/fetchMasteryBySummonerId.js";
3. import fetchChampions from "../fetch/fetchChampions.js";
4. import getFilteredName from "../helpers/getFilteredName.js";
5. import fetchSingleChampion from "../fetch/fetchSingleChampion.js";
6.
7. const inputField = document.getElementById('search-summoner')
8. /*De eerste regel van de code creëert een leeg object champions.*/
9. let champions = {};
10. export default async function handleChampions() {
11.     const summonerName = inputField.value;
12.     const summoner = await fetchSummoner(summonerName);
13.     const summonerId = summoner.id;
14.     const summonerMastery = await fetchMasteryBySummonerId(summonerId);
15.     const championData = await fetchChampions();
16.
17.     console.log(championData);
18.
19.     //Thanks maijla? voor het verhelderen van mijn eigen code
20.     //In baby language, I try to loop through the championsData object.
21.     /*Gebuik methode forEach() op de array van keys van de championData-data-object
22.      om elk individueel championobject in championData te doorlopen. */
23.     Object.keys(championData.data).forEach(key => {
24.         //Here we could for example say its championsdata etc.266 =
25.         champions[championData.data[key].key] = championData.data[key].name;
26.     })
27.
28.     window.addEventListener('hashchange', changeChampion)
29.
30.     const currentHash = window.location.hash;
31.
32.     //sets default to the first champion in the array, instead of the hardcoded example
33.     if (currentHash) {
34.         const championHashId = summonerMastery[0].championId;
35.         const hashFilter = getFilteredName(champions[championHashId])
36.         window.location.hash = `${hashFilter}`;
37.     } else {
38.         window.location.hash = 'lol.com';
39.     }
40.
41.     async function changeChampion(event) {
42.         // get the selected champion ID from the hash
43.         const championSelector = window.location.hash.slice(1);
44.
45.         //OBJECT.VALUES en kEYS zijn ZO GOATED WHAT THE FUCKKKKKKKKKKK DUDE
46.         const selectedChampion = Object.values(championData.data).find(champion => {
47.             return champion.id === championSelector;
48.         });
49.
50.         if (selectedChampion) {
51.             //todo could be cleaner but works for now okay .. i needed the epic lore
52.
53.             const filteredName = getFilteredName(selectedChampion.id)
54.             const championBackground = document.querySelector('.champion-background');
55.             const loader = document.querySelector('.champion-background-loading')
56.
57.             const backgroundImg = new Image();
58.             backgroundImg.onload = function () {
59.                 setTimeout(async () => {
60.                     const filteredSingleChampionName = getFilteredName(selectedChampion.name)
61.                     const singularData = await fetchSingleChampion(filteredSingleChampionName)
62.                     console.log(singularData)
63.                     document.getElementById('champion-click-name').textContent = selectedChampion.name;
64.                     document.getElementById('champion-click-title').textContent = selectedChampion.title;
65.                     document.getElementById('champion-click-bio').textContent = singularData.lore;
66.                     championBackground.style.backgroundImage = `url(${this.src})`
67.                     loader.style.display = 'none'
68.                 }, 500)
69.             }
70.             backgroundImg.src = `https://ddragon.leagueoflegends.com/cdn/img/champion/splash/${filteredName}_0.jpg`
71.             loader.style.display = 'block';
72.
73.         }
74.     }
75.
76. // loop through  champion portraits and add click event listeners to their links
77.     const championLinks = document.querySelectorAll('.champion-portrait-link');
78.     championLinks.forEach(link => {
79.         link.addEventListener('click', (event) => {
80.             event.preventDefault();
81.             window.location.hash = link.dataset.championId;
82.         });
83.     });
84.
85.     console.log(champions);
86.     const championPortraits = document.querySelector('.champion-slider-style');
87.     championPortraits.innerHTML = '';
88.
89.     const championMasteryLevel = document.getElementById('champion-click-level')
90.     const championMasteryPoints = document.getElementById('champion-click

91. -points')
92.     const championMasteryChest = document.getElementById('champion-click-chest')
93.     championMasteryLevel.onload = function () {
94.         console.log('Image loaded successfully');
95.     };
96.     //Start the loop so, we loop through our top 6 champions
97.     for (let i = 0; i < 6; i++) {
98.
99.         console.log(summonerMastery[i])
100.         const championId = summonerMastery[i].championId;
101.         const championName = champions[championId];
102.         const masteryLevel = summonerMastery[i].championLevel;
103.         const masteryPoints = summonerMastery[i].championPoints;
104.
105.         const chestGrantedUrl = '<https://raw.communitydragon.org/7.23/plugins/rcp-fe-lol-champion-mastery-notifications/unknown/bcc5aff41f45fe6b.png>';
106.         const chestNotGrantedUrl = '<https://i.ibb.co/L6f6hwy/no-mastery.png>';
107.
108.         // Create a new li element for the champion portrait
109.         const championPortrait = document.createElement('li');
110.         championPortrait.classList.add('single-champion-slider');
111.
112.         // Create an image element for the champion icon
113.         const champImg = document.createElement('img');
114.
115.         const championPortraitName = document.createElement('p');
116.
117.         championPortraitName.textContent = championName
118.
119.         const championLink = document.createElement('a');
120.         const filteredName2 = getFilteredName(champions[championId])
121.         championLink.href = `#${filteredName2}`
122.
123.         //Coole hack btw  [^\\w\\s] is zelfde als [^a-zA-Z0-9\\s] / Regex voor het replacen van de ' en wat whitespace en special caharcaters
124.         //todo regex for & and .'s ex: Dr. Mundo, Nunu & Willump
125.         const filteredName = getFilteredName(championName)
126.         champImg.src = `https://ddragon.leagueoflegends.com/cdn/11.20.1/img/champion/${filteredName}.png`;
127.
128.         // cool trick updating champ data from here
129.         championPortrait.addEventListener('click', () => {
130.             setTimeout(() => {
131. championMasteryLevel.src = `https://raw.communitydragon.org/7.23/plugins/rcp-fe-lol-champion-mastery-notifications/global/default/assets/cm_rank_up/${masteryLevel}.png`;
132. championMasteryPoints.textContent = `${masteryPoints} points`;
133.//ternary operator very cool as well
134. const chestImageSrc = summonerMastery[i].chestGranted ? chestGrantedUrl : chestNotGrantedUrl;
135. championMasteryChest.innerHTML = `<img src="${chestImageSrc}" alt="Chest granted?"/>`;
136.
137.             }, 400.05)
138.         });
139.
140.         championPortrait.appendChild(champImg);
141.         championPortrait.appendChild(championPortraitName);
142.         championPortraits.appendChild(championPortrait);
143.         championLink.appendChild(championPortrait);
144.         championPortraits.appendChild(championLink);
145.
146.     }
147.
148. }

```

Is there anything specific you would like me to explain or discuss?

Dit vond ik het meest frustrerende bestand om in te werken, ik heb wel in dit bestand het meeste geleerd en hopelijk kan ik dit ook toepassen in de volgende projecten.

Ik heb die nieuwe ai van Notion mijn code laten numeren, dat ging niet zo lekker als ik dacht maar we redden ons wel ;).

Op regel 3 zien we weer 1 van onze helpers, maak je geen zorgen deze helper is heel klein.

```jsx
export default function getFilteredName(string) {
    return string.replace(/[^a-zA-Z0-9\s]/g, '').replace(/^(...)(.)/, (_, firstThree, fourth) => firstThree + fourth.toLowerCase()).replace(/\s+/g, '');
}
```

Simpel weg gewoon zodat ik mijzelf niet continue hoef te herhalen. Maar goed nu verder de code in.

Regel 7 van de code creëert een leeg object champions. En nu word het heel interessant namelijk we gebruiken vervolgens de methode forEach() op de array van keys van de championData-object om elk individueel championobject in championData te doorlopen. Hele mond vol ik moest het ook 2-10x lezen en doen voordat ik het begreep. En nog snap ik het soms eventjes niet. 

Voor elk championobject voeg je vervolgens een eigenschap genaamd key en de naam van de champion toe als de waarde van het object champions.

Zo wordt een nieuw object champions gecreëerd waarbij de sleutel gelijk is aan de key van het championobject en de waarde gelijk is aan de naam van de kampioen.

> **`hashchange`**
 is een event dat in JavaScript wordt afgevuurd wanneer de hash-waarde in de URL van de huidige pagina verandert. De hash-waarde is het deel van de URL dat na het #-symbool komt, en kan worden gebruikt om te navigeren naar verschillende secties op een webpagina zonder de pagina opnieuw te laden.
> 

Daarna voeg je een event listener toe voor het hashchange-event, zodat de changeChampion function word uitgevoerd, telkens wanneer de hash-waarde van de url veranderd word elke keer als ik dus op een andere champion klik in ons geval. 

Regel 33 tot 39 

```jsx
if (currentHash) {
34.         const championHashId = summonerMastery[0].championId;
35.         const hashFilter = getFilteredName(champions[championHashId])
36.         window.location.hash = `${hashFilter}`;
37.     } else {
38.         window.location.hash = 'lol.com';
39.     }
```

Maak ik een standaard waarde voor de achtergrond foto en data, zodat als de persoon op de knop van top 6 champions geklikt heeft. Hij niet nog een keer hoeft te klikken op een portrait om zijn nummer 1 champion te zien. Nu word die meteen weergeven. De else statement ben ik vergeten te wijzigen oeps.

Ik maak een functie aan genaamd changeChampion,

En wanneer de hashtag veranderd haal ik de geselecteerde champion id doormiddel van de method slice().

> De **`slice()`**
 methode in JavaScript wordt gebruikt om een deel van een string te selecteren en dit deel terug te geven als een nieuwe string. Het accepteert twee parameters: de startpositie en de eindpositie van de selectie. Als de eindpositie niet wordt opgegeven, selecteert de methode alle tekens vanaf de startpositie tot het einde van de string.
> 

```jsx
43.         const championSelector = window.location.hash.slice(1);
```

Dus in ons geval haal regel 43 de gedeelte van de url ACHTER het #(die is de eerste) teken weg en slaat die op als de variable championSelector. Dit omdat we verschillende geselecteerde champions willen ophalen en die weer willen doorgeven aan changeChampion als er een wijziging komt vna de hashes als ik het goed heb begrepen. Dus dan is het weer een # anders zouden we bijvoorbeeld #Ashe krijgen en als we ergens zouden kilikke krijgen we #Ashe#Ashe

```jsx

45.         //OBJECT.VALUES en kEYS zijn ZO GOATED WHAT THE FUCKKKKKKKKKKK DUDE
46.        46 const selectedChampion = Object.values(championData.data).find(champion => {
47.        47    return champion.id === championSelector;
48.         });
```

Op regel 46 en 47 wordt de dataset van de champions, die is opgeslagen in championData,data, doorzocht met behulp van de Object.values methode. Die maakt de waarde van de array championData.data naar een array die vervolgens kan worden gebruikt door de methode find om daar te zoeken naar een champion in de array, waarvan de ig gelijk is aan de championSelector zoja? Word die opgeslagen in de selectedChampion. Ik vind deze nogs teeds lastig en zou m niet 1 2 3 uit mijn losse pols schrijven, gewoon omdat ik m niet helemaal begrijp.

```jsx
50.         if (selectedChampion) {
51.             //todo could be cleaner but works for now okay .. i needed the epic lore
52.
53.             const filteredName = getFilteredName(selectedChampion.id)
54.             const championBackground = document.querySelector('.champion-background');
55.             const loader = document.querySelector('.champion-background-loading')
56.
57.             const backgroundImg = new Image();
58.             backgroundImg.onload = function () {
59.                 setTimeout(async () => {
60.                     const filteredSingleChampionName = getFilteredName(selectedChampion.name)
61.                     const singularData = await fetchSingleChampion(filteredSingleChampionName)
62.                     console.log(singularData)
63.                     document.getElementById('champion-click-name').textContent = selectedChampion.name;
64.                     document.getElementById('champion-click-title').textContent = selectedChampion.title;
65.                     document.getElementById('champion-click-bio').textContent = singularData.lore;
66.                     championBackground.style.backgroundImage = `url(${this.src})`
67.                     loader.style.display = 'none'
68.                 }, 500)
69.             }
70.             backgroundImg.src = `https://ddragon.leagueoflegends.com/cdn/img/champion/splash/${filteredName}_0.jpg`
71.             loader.style.display = 'block';
72.
73.         }
74.     }
```

Nou als we een champion hebben, dan moeten we natuurlijk die naam eerst filteren anders krijgen we problemen net als Kai’sa ⇒ Kaisa. Vervolgens selected we de achtergrond div en de loader div.

En hier komt iets wat ik gewoon even heel lang niet begreep, en ik snap eerlijk gezegd niet hoe het werkt. Ik leg het uit hoe ik het zie:

Ik maak een nieuw object genaamd Image(). ← Maar ik kan geen eigen naam geven aan dit object, want blijkbaar is het een javascript object duidelijk.

> De **`onload`** methode is een event handler die wordt uitgevoerd wanneer een afbeelding of ander element succesvol is geladen. Het event wordt geactiveerd zodra de bron van de afbeelding is geladen en de browser deze volledig in het geheugen heeft geladen. Dit is handig wanneer je bijvoorbeeld een afbeelding dynamisch laadt en zeker wilt weten dat deze volledig is geladen voordat je er verdere bewerkingen op uitvoert. In de context van de genoemde code zorgt de **`onload`** methode ervoor dat de afbeelding pas getoond wordt nadat deze volledig is geladen, zodat het niet halverwege het laden van de afbeelding te zien is.
> 

Vervolgens zetten we deze backgroundImg in een .onLoad ik volg het nog we maken een nieuwe lege functie waar een setTimeOut in zit die is asynchroon omdat we moeten wachten op de singlechampion tot nu toe helder.

Wat ik niet snap is dat we dus nu de championBackground.style.backgroundImage = oh ik snap het nu wel.

We zetten de url van de image naar ${this(backgroundimg.src} als ik het goed zeg..

En vervolgens de loader naar display none als hij niet nodig is en een interval van 500ms.

Daarna zetten we de source van de background img naar de juiste url met de filterename variable voor de champions.

En als er iets laad dan word de loader laten zien. Cool typen doet wonderen.

```jsx
77.     const championLinks = document.querySelectorAll('.champion-portrait-link');
78.     championLinks.forEach(link => {
79.         link.addEventListener('click', (event) => {
80.             event.preventDefault();
81.             window.location.hash = link.dataset.championId;
82.         });
83.     });
```

Deze code selecteert alle HTML-elementen met de class 'champion-portrait-link' en voegt vervolgens aan elk element een 'click'-eventlistener toe.

Wanneer er op een van de elementen geklikt wordt (de 'click'-gebeurtenis wordt geactiveerd), wordt er een functie uitgevoerd waarin als eerste actie event.preventDefault() wordt opgeroepen. 

> **`event.preventDefault()`** zorgt ervoor dat de standaard actie van de click (in dit geval het volgen van de link) wordt voorkomen.
> 

Vervolgens wordt de waarde van het attribuut data-champion-id van de aangeklikte link gebruikt om de hash-waarde in de URL van de pagina te wijzigen. De hash-waarde in de URL begint met een hastag en kan worden gebruikt om informatie in de URL op te slaan zonder de pagina te hoeven herladen zoals ik eerder zei.

In ons geval wordt het  data-champion-id attribuut gebruikt om de id van de aangeklikte champion in de hash-waarde op te slaan, zodat deze later kan worden opgehaald en gebruikt in andere delen van de applicatie.

```jsx
97.     for (let i = 0; i < 6; i++) {
98.
99.         console.log(summonerMastery[i])
100.         const championId = summonerMastery[i].championId;
101.         const championName = champions[championId];
102.         const masteryLevel = summonerMastery[i].championLevel;
103.         const masteryPoints = summonerMastery[i].championPoints;
104.
105.         const chestGrantedUrl = '<https://raw.communitydragon.org/7.23/plugins/rcp-fe-lol-champion-mastery-notifications/unknown/bcc5aff41f45fe6b.png>';
106.         const chestNotGrantedUrl = '<https://i.ibb.co/L6f6hwy/no-mastery.png>';
107.
108.         // Create a new li element for the champion portrait
109.         const championPortrait = document.createElement('li');
110.         championPortrait.classList.add('single-champion-slider');
111.
112.         // Create an image element for the champion icon
113.         const champImg = document.createElement('img');
114.
115.         const championPortraitName = document.createElement('p');
116.
117.         championPortraitName.textContent = championName
118.
119.         const championLink = document.createElement('a');
120.         const filteredName2 = getFilteredName(champions[championId])
121.         championLink.href = `#${filteredName2}`
122.
123.         //Coole hack btw  [^\\w\\s] is zelfde als [^a-zA-Z0-9\\s] / Regex voor het replacen van de ' en wat whitespace en special caharcaters
124.         //todo regex for & and .'s ex: Dr. Mundo, Nunu & Willump
125.         const filteredName = getFilteredName(championName)
126.         champImg.src = `https://ddragon.leagueoflegends.com/cdn/11.20.1/img/champion/${filteredName}.png`;
127.
128.         // cool trick updating champ data from here
129.         championPortrait.addEventListener('click', () => {
130.             setTimeout(() => {
131. championMasteryLevel.src = `https://raw.communitydragon.org/7.23/plugins/rcp-fe-lol-champion-mastery-notifications/global/default/assets/cm_rank_up/${masteryLevel}.png`;
132. championMasteryPoints.textContent = `${masteryPoints} points`;
133.//ternary operator very cool as well
134. const chestImageSrc = summonerMastery[i].chestGranted ? chestGrantedUrl : chestNotGrantedUrl;
135. championMasteryChest.innerHTML = `<img src="${chestImageSrc}" alt="Chest granted?"/>`;
136.
137.             }, 400.05)
138.         });
```

We zijn al aan het einde van de code wat een journey was het ook hé, ik ga het namelijk niet hebben over de css.

Regel 97 beginnen we met een basic for loopje, variabele i = 0 en i < 6 dus 6 champions en auto increment moet te begrijpen zijn.

Vervolgens log ik nog even om te kijken wat ik binnen heb gekregen, als het goed is altijd 6 dingen.

![Screenshot 2023-03-09 at 07.19.03.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/960cc6f0-e08c-4575-b344-64c71660b354/Screenshot_2023-03-09_at_07.19.03.png)

Vervolgens regel 100 tot 101 vragen we eesrst de [[champion.id](http://champion.id/)](http://champion.id) op die hoort bij de mastery bijvoorbeeld 21. En daarna halen we naam op doormiddel van in het champions object te zoeken naar [21] in dit geval MissFortune.

105 en 106 spreken voorzichzelf

108 tot 121 zijn ook niet zo spannend.

125 tot 126 zien we dat we de icon ophalen voor de portraits, en ik geef de lezer wat tips over regex.

129 tot 137 heb ik gebouwd met inspiratie van mijn oude code hierboven, ik had verzonnen dat met elke klik ik de champion mastery level en points vervang. Want ik kreeg het op een andere manier niet aan de praat.

En vervolgens gebruiken we de ternary operater omdat we een boolean terug krijgen, dus ik vervang die inplaats van een saaie true of false met een leuke chestgrantedtrue en anders false. Met een interval die matcht met de background change.

Dat was mijn code als er nog vragen zijn hoor ik het graag, want ik heb ze namelijk soms ook 