Tijdens het bouwen hebben wij een nieuwe functie toegevoegd wat nog niet eerder gelukt was. Functie dat je kan zien we er gescoord heeft zoals hier: 

> <img width="30%" alt="Scherm­afbeelding 2023-04-26 om 14 02 52" src="https://user-images.githubusercontent.com/62908209/234568953-1452685e-2857-49c8-970d-36e3ddb2cc81.png">

Dit is gelukt doormiddel van een loop:

```js
<% data1.team2Players.forEach(players => { %>
  <div class="card-player">
    <div class="bullet">
      <% data2.scoredPoints.forEach(score => { %>
        <% if (players.playerId === score.scoredBy) { %>
          <div class="score-bullet">1</div>
         <% } else { %>
          <div class="score-bullet-no"></div>
       <% } %>
<% }) %

```

Om er voor te zorgen dat de turnovers en blocks ook zichtbaar zijn moest ik in de if/else statement iets toevoegen, 

```js
 <% if (players.playerId===score.blockPlayers[1]) { %>
```

Omdat deze in het json file in een string staan moet ik een ééntje toevoegen aan het einde.




