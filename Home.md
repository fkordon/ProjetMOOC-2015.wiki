# Bienvenue!!!

Nous allons utiliser le WIKI de ce projet «factice» pour communiquer pendant le projet pour tout ce qui concerne les questions globales que
vous vous poserez entre vous. Cela constituera la base de la communication entre le client (moi) et les équipes de développement (vous).

Mise à jour le 9/7/2015 à 08:00.

# Sur les aspects méthodologiques

Ce sujet est l'objet de plusieurs questions intéressantes

### Question 1 (Lunack)

Quelles sont les bonnes pratiques permettant de limiter les conflits dans le versionning de fichiers comme dans StoryBoard?

_Pour ce qui est de ma pratique personnelle (j'utilise des gestionnaires de version depuis plus de 20 ans;-), il y a quelques règles
qui permettent de limiter les conflits que je vous livre telles que :_

1. _faire des "commits" souvent et d'une granularité telle que vous avez modifié quelque chose de simple mais en laissant l'application
dans un état cohérent (elle compile et ce que vous avez rajouté fonctionne raisonnablement_
2. _essayer de limiter les interventions de chacun sur un même fichier par une division harmonieuse des fichiers sources_
3. _éviter de déposer des fichiers binaires ou intermédiaires (style un "objet") (surtout produits par un compilateur) car ils seront
systématiquement modifiés et cela va vous pourrir la vie._
4. _Avant de faire un "commit" et surtout un "push"", faite un "pull --rebase". Comme cela, les conflits vont apparaître dans votre version
locale et seront bien plus faciles à résoudre. En général, ils sont indiqués très clairement dans le fichier mis à jour._

_Après, il ne faut pas paniquer avec les conflits car en général, un peu de bon sens est tout est facile à résoudre. Le système vous
présente les deux variantes qu'il connaît et vous tranchez._

_Pour ce qui est des fichiers StoryBoard, c'est du XML donc du texte qui se prêt extrêmement bien à ce type de mécanisme. Par contre, la
gestion des conflits se fera au niveau du XML et je suggère de prévoir un peu de synchronisation là aussi. Notez que vous pouvez avoir
un fichier Storyboard par contrôleur de vue (et même pour des sous-vues), ce qui peut vous faciliter la tâche._

_Dernier conseil, git est particulièrement bon avec la notion de "branche" qui permet de créer une variante du dépôt pour que quelqu'un
travaille sur une extension puis de fusionner cette branche dans la branche principale. Un peu de RTFM sur le sujet ne nuit pas ;-)._

# Sur les services web associés à l'application iOS

Ce sujet semble vous préoccuper (vous avez raison ;-). Je note plusieurs questions

### Question 1 (Lunack)

Est-ce aux équipes d'écrire des API webservices avec la liste des MOOC ou existe-t-il déjà une base (JSON ou XML) qui référence les MOOCS ?

_Je sais qu'il existe des "agrégateurs" qui donne des listes de MOOC au format HTML (par exemple MOOCLab) mais j'ai peur qu'ils n'offrent
pas d'API utilisable pour vous. Je pense que sur ce coup là, il faudra chercher. Au pire, vous pouvez avoir un programme indépendant que vous
lancez de temps en temps qui va lire les pages présentant les MOOC de tel ou tel endroit (par exemple, FUN) et construit une telle base._

### Question 2 (Tibimac)

La partie serveur mise à dispo, c’est un espace vierge dans lequel on fait ce qu’on veut ?

Apparemment on aura une base mysql sur les serveurs du lip6 si j’ai bien saisi ?

_J'ai demandé à mon ingénieur. A priori oui sauf que vous n'aurez bien évidemment pas les droits **root**. Donc vous pourrez vous en servir
pour tout ce qui concerne l'installation d'applications en "mode utilisateur". Si vous avez d'autres demandes, il faut les faire remonter
très tôt (l'ingénieur prend des vacances ;-) et qu'il les valide.

_**IMPORTANT**: pour ce qui est de la connexion, vous aurez des comptes accessibles sur clef ssh seulement. Il faudra me fournir vos clefs
publiques pour qu'elles soient installées sur le compte en question (il y en aura un par équipe)_

_NDA : je ferai contrôler ce que je dis par l'ingénieur système bien sûr). Je signalerai quand ce contrôle aura été fait._

### Question 3 (Ancil)

Pour ce projet, faut-il vraiment programmer le backend nous-même ou est ce qu’on peut s’appuyer sur des BaaS services (StackMob, Parse,
Appcelerator, etc)? ?

_Je vous suggère (comme dans la vraie vie) d'éviter de "réinventer la roue"... Donc "tous les coups sont permis" (sauf le vol de code
bien sur ou la violation d'une licence d'utilisation de code open source bien sûr)._

_Là, Ancil a eu la gentillesse de donner des éléments de réponses ;-) que je vous soumets. Il signale les liens suivants:_

* [How to Create an App like Instagram with WebSerive Backend Part 1](http://www.raywenderlich.com/13511/how-to-create-an-app-like-instagram-with-a-web-service-backend-part-12)
* [How to Create an App like Instagram with WebSerive Backend Part 2](http://www.raywenderlich.com/13541/how-to-create-an-app-like-instagram-with-a-web-service-backend-part-22)
* [Ray Wenderlich’s Backend Service Choices](http://www.raywenderlich.com/20482/how-to-choose-the-best-backend-provider-for-your-ios-app-parse-vs-stackmob-vs-appcelerator-cloud-and-more)

_Vous pouvez bien sûr enrichir cette liste de ressources. Sur l'implémentation du serveur et le langage de programmation à adopter, c'est à
vous de faire le choix en fonction des contraintes d'utilisation du compte qui vous est offert pendant le projet._

_J'avais oublié le liens de Lunack sur le sujet_

* [Slim, a micro framework for PHP](http://www.slimframework.com)

### Élément 1 - sur l'accès aux référentiel git (ce n'est pas une question, je vous le livre "gratuitement" ;-)

_J'ai établi les dépôts git pour sur l'un de nos serveurs et vous pouvez y accéder sans soucis dès que vous m'aurez transmis votre clef
publique (zippée si possible). Pour cela, vous devez taper la commande suivante_ git clone fkordon@forge.lip6.fr:equipe(couleur).git _.
Cela fonctionnera dès que la elcf sera correctement configurée._

### Élément 2 - organisation du référentiel git (ce n'est pas une question, je vous le livre "gratuitement" ;-)

_Au cas où dans la joie d'accéder au serveur git vous n'y auriez pas pensé ;-), je vous conseille **vivement** d'organiser votre
référentiel en plusieurs sous-répertoires pour les différentes parties du projet: serveur web, projet iOS, éventuellement des projets
tests... Amusez-vous bien ;-)._

# Questions au client

### Question 1 (Tibimac et ArthurRolland)

Et un chat ce serait pas un truc sympa à implémenter ?

Il faut gérer un forum, ou simplement des Messages Privés

_Là on est dans le domaine "privé" à l'équipe... toute fonction est bonne à prendre. Plus le client sera surpris, plus il sera content ;-).
Mais je vous conseille de définir des priorités et des "tranches" de fonctionnalités à implémenter dans un ordre précis et de manière à
disposer rapidement d'un cœur d'application fonctionnel qui s'enrichit ensuite. Tout construire tout de suite est dangereux car on peut
laisser une application en chantier._

_Je dois honnêtement terminer ma réponse en signalant que pour tenir une telle stratégie, il est **impératif** de définir une architecture
d'application. L'analogie architecturale est claire j'imagine. Vous devez penser l'ensemble de l'application de manière à d'une part pouvoir
développer des composants en parallèle et indépendamment (inutile d'être plusieurs sinon) et d'autre part prévoir des modules "vides" qui
seront ensuite implémentés pour enrichir l'application._

### Question 2 (ArthurRolland)

Faut il une persistance dans l'appli, ou tout sur le serveur

_Là encore c'est à vous de voir... pensez que votre application doit quand même pouvoir fonctionner avec un accès réseau limité ou nul,
voire permettre de localiser des gens en bluetooth sur la base des seules informations locales... Il faut réfléchir un peu je pense ;-).
Par contre, une persistence au niveau de la liste des MOOC est à gérer sur le serveur bien sûr... cette liste peut-être cachée sur
l'application (on peut prévoir un mécanisme peu couteux en bande passante permettant à l'application de savoir si la version "en cache"
des données est à jour ou pas (e la demander dans ce cas)._

# Autres questions

### Question 1 (Tibimac)

Si j’ai bien compris l’ampleur de l’app, une base de donnée ne serait-elle pas plus adaptée ? Après concernant la technologie la faisant
tourner, je ne sais pas...

_Si c'est pour l'application iOS, vous avez sqlite intégré à iOS. Pour le serveur, oui, vous avez raison mais un simple serveur sql libre
fera l'affaire. Inutile d'aller toquer à la porte d'Oracle ;-)._
