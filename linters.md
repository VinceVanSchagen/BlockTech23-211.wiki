# Linters

Write about how you implemented linters and how you researched them.

* What linters did you research and why did you chose a specific linter to install into your project?
Ik heb gekozen voor prettier, opnieuw omdat deze veel aangeraden wordt
* What formatters did you research and why did you chose a specific linter to install into your project?
* How are your linters and formatters being used? Through NPM run script? With an extension in your code editor?\
Via een extensie in de code editor
* How did you configure the linters and what rules are you using?
Ik heb een tutorial gevolgd (vermeld bij bronnen), genaamd: How To Setup Prettier.
Dit is de regel die ik in de command line heb uitgevoerd:
npm install --save-dev --save-exact prettier

Ik hou de standaard stijl regels. Ik heb zelf nog geen sterke eigen stijl ontworpen dus vind ik het prima dat prettier dit voor mij bepaald. Het lukte mij niet om het in te stellen dat als je saved prettier automatisch je code format, dus doe ik het via de command line met "npx prettier --write ." Op deze manier pak ik alles.

Ik heb een .prettierignore file aangemaakt waarin ik files heb staan die ik niet wil dat prettier "opschoond", zoals node_modules. 


