Un fichier HAR contient une liste de requêtes faites par votre navigateur. Il peut-être utile pour diagnostiquer un problème.

## Firefox
 - Ouvrir le moniteur réseau du navigateur : [ctrl + maj + E](https://developer.mozilla.org/en-US/docs/Tools/Network_Monitor)
 - Ouvrir le menu de la petite roue dentée à droite, puis cliquer *Persist Logs*
   - <img width="1434" alt="Screenshot 2020-09-16 at 13 04 35" src="https://user-images.githubusercontent.com/552629/93329275-3c710000-f81d-11ea-936e-e04883c7fbc6.png">
  - Faire la suite d'action qui permet de repreduire le problème.
  - Dans le menu de la roue crantée, cliquer sur *Save All as HAR*

## Chrome
 -  Ouvrir le moniteur réseau du navigateur : [Ctrl + maj + J, onglet *Network*](https://developers.google.com/web/tools/chrome-devtools/network)
 - Cocher *Preserve Logs*
  - <img width="981" alt="Screenshot 2020-09-16 at 13 05 51" src="https://user-images.githubusercontent.com/552629/93329387-6b877180-f81d-11ea-9db4-ab3f602a083a.png">
 - Faire la suite d'action qui permet de repreduire le problème.
 - Cliquer sur la petite flèche orientée vers le bas intitulée "Export HAR".

Le fichier HAR créé peut contenir des informations sensibles, dont des mots de passe. Ne le transmettez pas à des gens auxquels vous ne faites pas confiance, et supprimez-le de votre ordinateur une fois que vous n'en avez plus besoin.