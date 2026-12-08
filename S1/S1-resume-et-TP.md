# GL-SOLID-IA — S1 : Résumé du cours et TP

Dec 8, 2026 · @Rackyy

## Le module en bref

GL-SOLID-IA (Licence 3, 6 ECTS, M. Abdoulaye Mbaye) apprend à bien concevoir un logiciel à une époque où l'IA écrit le code en quelques secondes. L'idée de départ : écrire du code n'est plus le plus difficile. Le travail de l'ingénieur, c'est de **spécifier** (dire ce qu'il faut construire), **concevoir** (organiser le code pour qu'il supporte le changement) et **vérifier** (prouver que le code est correct, sûr et maintenable).

La phrase à retenir du syllabus : *l'IA est un collaborateur qu'on encadre, pas un oracle qu'on croit*. Tu restes responsable de chaque ligne que tu rends, et tu dois pouvoir l'expliquer.

### Les 12 séances

| Séance | Partie | Thème |
| --- | --- | --- |
| S1 | Fondements | Du génie logiciel aux exigences (cette séance) |
| S2 | Concevoir | Qualité du code, Clean Code, complexité |
| S3 | Concevoir | SOLID 1 : responsabilité unique (SRP), ouvert/fermé (OCP) |
| S4 | Concevoir | SOLID 2 : Liskov (LSP), interfaces (ISP), inversion des dépendances (DIP) |
| S5 | Concevoir | Patrons de conception : création et structure |
| S6 | Concevoir | Patrons de conception : comportement |
| S7 | Construire | Tests automatisés et TDD |
| S8 | Construire | Refactoring et revue de code |
| S9 | Construire | Architecture, Git, intégration continue |
| S10 | Ère de l'IA | Développer avec des assistants et des agents IA |
| S11 | Ère de l'IA | Intégrer un LLM dans une application |
| S12 | Ère de l'IA | Sécurité, éthique, soutenances |

### Le projet fil rouge : SamaTransfert

En équipe de 3 ou 4, tu construis une API REST (Java 21 + Spring Boot 3) de transfert d'argent mobile, fictive, en FCFA. De S1 à S9 (phase 1), **l'IA n'a pas le droit de générer le code de production**. De S10 à S12 (phase 2), les agents IA sont encouragés. À la fin, l'équipe compare les deux phases.

### L'évaluation

| Composante | Poids | Contenu |
| --- | --- | --- |
| Contrôle continu | 25 % | Quiz, TD, TP maison, revues de code, veille, journal d'usage de l'IA |
| Projet SamaTransfert | 40 % | Livrables J1 à J4, rapport « sans IA / avec IA », soutenance individuelle |
| Examen final | 35 % | Sur table, **sans IA** |

### Les règles sur l'IA

L'IA n'est ni interdite ni libre : cela dépend de l'activité. Elle est **interdite** aux quiz, à l'examen et à la première version des exercices de TD. Elle est **limitée** en phase 1 du projet (explications et recherche, pas de code). Elle est **autorisée** pour les tests et la revue de code (S7-S8) si tu vérifies, et **encouragée** en phase 2.

Quatre règles valent partout : tenir un **journal d'usage de l'IA**, marquer `Assisted-by: <outil>` dans tout commit qui contient du code généré, savoir expliquer chaque ligne rendue, et ne jamais donner à une IA un vrai mot de passe ou une vraie donnée personnelle. Ne pas les respecter compte comme une **fraude**.

## Résumé de la séance 1 : du génie logiciel aux exigences

Le message de la séance tient en une phrase : la plupart des logiciels échouent parce qu'on a mal compris ce qu'il fallait construire, pas parce qu'on ne sait pas programmer. D'où l'importance des méthodes (cycles de vie, agilité) et des exigences claires et testables.

### 1. Un programme n'est pas un logiciel

Un **programme** est écrit par une personne, pour elle-même. Il marche dans le cas prévu, sur sa machine. Un **logiciel** est un produit pour des gens qui ne l'ont pas écrit, utilisé pendant des années dans des conditions variées.

Exemple du cours : un programme C qui additionne deux nombres. Pour en faire un logiciel, il faut gérer :

- les **cas dégénérés** : l'utilisateur tape une lettre, rien, ou un nombre trop grand ;
- les **cas frauduleux** : une entrée malveillante ne doit pas prendre le contrôle de la machine ;
- la **non-régression** : des tests automatiques vérifient que tout marche encore après chaque modification ;
- la documentation, l'installation, les mises à jour.

C'est la règle des **80/20** : la fonctionnalité principale est une petite partie du travail. Le reste (erreurs, limites, sécurité, maintenance) prend l'essentiel de l'effort.

**Génie logiciel** : l'ensemble des méthodes, techniques et outils pour produire et maintenir des logiciels de qualité, dans les délais et le budget. L'IEEE parle d'une approche « systématique, disciplinée et quantifiable ».

**Loi de Brooks** : ajouter des personnes à un projet en retard le retarde encore plus. Les nouveaux doivent être formés, et les échanges entre membres se multiplient.

**Complexité essentielle et accidentelle** (Brooks, 1987, « No Silver Bullet ») :

- la complexité **accidentelle** vient des outils (langages, compilation). Elle baisse, et l'IA la réduit encore ;
- la complexité **essentielle** vient du problème : comprendre le besoin, concilier des exigences contradictoires, faire évoluer le système. Aucun outil, IA comprise, ne la supprime. C'est elle que ce cours t'apprend à gérer.

### 2. La crise du logiciel et la naissance du génie logiciel

Dès la fin des années 1960, les logiciels grossissent plus vite que les méthodes : retards, budgets dépassés, pannes, maintenance impossible. On parle de **crise du logiciel**.

Des chiffres à connaître :

- depuis environ 1970, le logiciel coûte **plus cher que le matériel** ;
- dans le développement, le **codage ne pèse que 15 à 20 %** de l'effort. L'analyse et la conception pèsent 30 à 35 %, les tests environ 50 % ;
- sur toute la vie du logiciel, la **maintenance représente 60 à 90 %** de l'effort. Elle se répartit en corrective (environ 20 %, corriger des défauts), adaptative (environ 20 %, s'adapter à un nouvel environnement) et évolutive (environ 60 %, ajouter des fonctionnalités).

Conclusion du cours : puisque l'essentiel du coût vient après la livraison, il faut **concevoir pour le changement**. C'est le but de SOLID, des patrons, des tests et de l'architecture que tu verras ensuite.

**1968, Garmisch** : une conférence de l'OTAN intitulée « Software Engineering » lance l'idée de traiter le logiciel comme une discipline d'ingénieur, comme on construit un pont.

Le rapport du Congrès américain (GAO, 1979) est souvent cité : seulement 2 % des logiciels étudiés ont été utilisés tels que livrés. Le cours précise que l'échantillon était petit (9 contrats) : c'est une illustration historique, pas une statistique générale.

### Les échecs célèbres et leur leçon

| Cas | Ce qui s'est passé | Leçon |
| --- | --- | --- |
| Ariane 5, vol 501 (1996) | Un nombre sur 64 bits converti en entier sur 16 bits dépasse 32 767. Le code venait d'Ariane 4, où cette valeur ne pouvait pas être atteinte. La fusée explose après environ 40 s. | Du code réutilisé garde ses hypothèses : il faut les revérifier dans le nouveau contexte. |
| Therac-25 (1985-1987) | Une machine de radiothérapie confie la sécurité au logiciel seul. Des erreurs de concurrence causent des surdosages mortels. | Garder des protections indépendantes, faire relire le code, prendre au sérieux les incidents signalés. |
| Taurus, Bourse de Londres (1993) | Exigences modifiées sans cesse par de nombreux acteurs. Projet abandonné, environ 60 M£ perdus. | Des exigences instables, sans arbitrage, tuent un grand projet. |
| Boeing 737 MAX (2018-2019) | Le logiciel MCAS fait piquer l'avion sur la donnée d'un seul capteur ; les pilotes n'en savaient rien. 346 morts. | La conception (redondance), la documentation et la formation engagent la responsabilité de l'ingénieur. |

### 3. La qualité d'un logiciel

Les qualités se rangent en deux familles :

- **externes**, visibles par l'utilisateur : capacité fonctionnelle, fiabilité et robustesse, efficacité, utilisabilité, sécurité ;
- **internes**, vécues par le développeur : maintenabilité, extensibilité, portabilité, testabilité, réutilisabilité.

Le client ne voit pas les qualités internes, mais elles décident du coût de la maintenance. La norme de référence actuelle est **ISO/IEC 25010:2023**, avec neuf caractéristiques (dont la sécurité d'emploi, *safety*, ajoutée en 2023). Le modèle plus ancien est celui de **McCall (1977)**.

**Vérification et validation** (Boehm) :

- **vérification** : « construisons-nous le logiciel correctement ? » Le produit respecte-t-il sa spécification ? (tests unitaires, revues) ;
- **validation** : « construisons-nous le bon logiciel ? » Répond-il au vrai besoin du client ? (tests d'acceptation, démonstrations).

**Les sept principes du génie logiciel** (Ghezzi, Jazayeri, Mandrioli) :

| Principe | En clair | Où tu le reverras |
| --- | --- | --- |
| Rigueur et formalisation | Décrire précisément, vérifier | Critères d'acceptation (S1), tests (S7) |
| Séparation des préoccupations | Traiter à part les aspects différents | SRP (S3), architecture (S9) |
| Modularité | Découper en modules cohérents, peu dépendants | Clean Code (S2), SOLID (S3-S4) |
| Abstraction | Garder l'essentiel, cacher les détails | Interfaces, DIP (S4) |
| Anticipation du changement | Concevoir pour évoluer à moindre coût | OCP (S3), patrons (S5-S6) |
| Généricité | Résoudre un problème plus général pour réutiliser | Patrons (S5-S6) |
| Construction incrémentale | Construire et livrer par étapes | Agilité, projet |

**Parnas (1972)** : découper un système selon les décisions qui risquent de changer. Chaque module cache une décision derrière une interface stable : c'est le **masquage d'information**.

### 4. Les cycles de vie

Un **cycle de vie** est l'ensemble des étapes de la vie d'un logiciel, de l'idée à son retrait. Les activités sont toujours les mêmes : faisabilité, spécification, conception, réalisation, intégration et validation, déploiement, maintenance. Les modèles diffèrent par leur **ordre** et leur **répétition**.

Deux acteurs : la **MOA** (maîtrise d'ouvrage) est le client qui exprime le besoin et paie ; la **MOE** (maîtrise d'œuvre) est l'équipe qui réalise.

| Modèle | Principe | Point fort | Limite | Quand l'utiliser |
| --- | --- | --- | --- | --- |
| Cascade | Phases l'une après l'autre | Simple, facile à planifier | **Effet tunnel** : le client ne voit rien avant la fin ; les erreurs de spécification se découvrent tard | Besoins stables et bien connus |
| Cycle en V | Chaque phase de conception prépare son test | Traçabilité exigence ↔ test | Tests exécutés tard, effet tunnel | Systèmes critiques, certification (aéronautique, santé) |
| Incrémental | Livraisons successives sur une architecture posée au départ | Valeur livrée tôt | L'architecture peut se dégrader | Besoins assez connus |
| Spirale (Boehm) | Tours successifs pilotés par les **risques** | Maîtrise des risques | Lourd à gérer | Grands projets innovants |
| Agile | Itérations courtes, client impliqué | S'adapte au changement | Demande un client disponible | Besoins incertains ou changeants |

Le point clé du **cycle en V**, souvent demandé à l'examen : ses flèches horizontales. L'analyse des besoins prépare les **tests d'acceptation**, la conception générale prépare les **tests d'intégration**, la conception détaillée prépare les **tests unitaires**. On écrit le test en même temps que l'exigence, ce qui force à écrire des exigences vérifiables.

Petite anecdote utile : Royce (1970), à qui l'on attribue la cascade, disait en fait que ce modèle était risqué et recommandait des retours entre les étapes.

Les rapports **CHAOS** (Standish Group) donnent 28 % de projets réussis en 2000 et 39 % en 2015. Leur méthode est contestée par des chercheurs : il faut les lire comme des tendances et **toujours vérifier d'où vient un chiffre**.

Pour choisir un cycle de vie, on se demande : les besoins sont-ils stables ? le logiciel est-il critique ? y a-t-il de gros risques ? le client peut-il s'impliquer ? faut-il livrer vite ? En pratique, on combine souvent : un cadrage de type V pour l'architecture et la sécurité, puis des itérations agiles.

### 5. Agilité, DevOps et IA

**Le Manifeste agile (2001)** donne quatre valeurs. On préfère :

- les individus et leurs interactions **plutôt que** les processus et les outils ;
- un logiciel qui fonctionne \*\*plutôt qu'\*\*une documentation exhaustive ;
- la collaboration avec le client **plutôt que** la négociation de contrat ;
- l'adaptation au changement **plutôt que** le suivi d'un plan.

Attention : les éléments de droite gardent de la valeur. L'agilité n'interdit pas la documentation.

**Itératif et incrémental** : on répète un cycle court (2 à 4 semaines) et chaque tour ajoute des fonctionnalités. À chaque fin d'itération, le logiciel est utilisable.

**MVP** (produit minimum viable) : la plus petite version réellement utilisable. Image de Kniberg : on livre un skateboard, puis une trottinette, un vélo, une moto, une voiture. On ne livre pas une roue, puis un châssis, qui ne servent à rien seuls. Pour SamaTransfert, le MVP serait : un client envoie de l'argent à un autre client inscrit, avec des frais fixes, et consulte son solde.

**Scrum** :

- trois rôles : le **Product Owner** (porte la vision et priorise le backlog), le **Scrum Master** (facilite et lève les obstacles), les **développeurs** (réalisent) ;
- des **sprints** de durée fixe (au plus un mois, souvent deux semaines) ;
- les événements : sprint planning, daily scrum (15 minutes par jour), sprint review (démonstration), rétrospective (améliorer la façon de travailler) ;
- trois piliers : transparence, inspection, adaptation.

**Kanban** : un tableau « à faire / en cours / terminé ». Règle principale : **limiter le travail en cours** (WIP), finir avant de commencer autre chose. Le **burndown** montre le travail restant au fil du sprint.

**XP** (eXtreme Programming) ajoute des pratiques techniques : TDD, programmation en binôme, intégration continue, refactoring.

**DevOps** : l'équipe reste responsable de son logiciel jusqu'en production. L'**intégration continue** compile et teste automatiquement chaque contribution. Règle d'or : quand la chaîne est rouge, tout le monde répare d'abord. Les **quatre indicateurs DORA** : fréquence de déploiement et délai de mise en production (vitesse), taux d'échec des changements et temps de rétablissement (stabilité).

**L'IA dans le cycle de vie** : elle aide à chaque phase (repérer des ambiguïtés, proposer des options, générer du code et des tests, pré-relire), mais l'ingénieur décide, choisit l'architecture, relit et porte la responsabilité.

Ce que disent les études, à connaître :

| Étude | Résultat |
| --- | --- |
| Peng et al. (2023), 95 développeurs, une tâche courte | 55,8 % plus rapides avec Copilot |
| METR (2025), 16 développeurs expérimentés sur leurs propres gros projets | 19 % **plus lents** avec l'IA, alors qu'ils pensaient avoir gagné du temps |
| Pearce et al. (2022) | Environ 40 % des programmes générés par Copilot sont vulnérables |
| Spracklen et al. (2025) | 19,7 % des paquets proposés par les IA **n'existent pas** |
| DORA (2025), près de 5 000 professionnels | 90 % utilisent l'IA ; elle **amplifie** les forces et les faiblesses des équipes |

Ces résultats ne se contredisent pas : l'IA aide beaucoup sur une petite tâche bien définie, moins sur un gros code existant. Et dans tous les cas, il faut vérifier ce qu'elle produit.

### 6. Exigences et spécifications

Une **exigence** est une propriété ou une fonction que le logiciel doit avoir.

- **Fonctionnelle** : ce que fait le système. Exemple : « Un client envoie de l'argent à un numéro de téléphone. »
- **Non fonctionnelle** : comment il le fait (performance, sécurité, disponibilité, conformité). Exemple : « La confirmation s'affiche en moins de 3 s pour 95 % des envois. »

On **recueille** les exigences (on parle d'élicitation) par entretien, observation, atelier, questionnaire, prototype, analyse de l'existant.

Une bonne exigence est claire, nécessaire, faisable, traçable et surtout **vérifiable** (norme ISO/IEC/IEEE 29148). « Le système doit être rapide » n'est pas une exigence : personne ne peut dire objectivement si elle est respectée.

**La user story** :

> En tant que **client SamaTransfert**, je veux **envoyer de l'argent à un numéro de téléphone** afin de **payer un proche sans me déplacer**.

- Le rôle dit pour qui, l'action dit quoi, le bénéfice dit pourquoi.
- Un **epic** regroupe plusieurs stories (par exemple « Transferts »).
- Les **3 C** de Jeffries : Carte (un rappel court), Conversation (les détails se discutent), Confirmation (les critères d'acceptation).
- Erreur fréquente : écrire une tâche technique (« Créer la table transfert ») à la place d'un besoin.

**La grille INVEST** pour juger une story :

| Lettre | Critère | Sens |
| --- | --- | --- |
| I | Indépendante | Livrable sans attendre une autre story |
| N | Négociable | Les détails se discutent avec le Product Owner |
| V | Valorisable | Apporte une valeur visible à l'utilisateur |
| E | Estimable | L'équipe peut en estimer l'effort |
| S | Small (petite) | Tient dans un sprint |
| T | Testable | Des critères permettent de vérifier qu'elle est finie |

**L'estimation** se fait en **points**, pas en heures : une mesure relative de taille, sur une suite proche de Fibonacci (1, 2, 3, 5, 8, 13). Au **planning poker**, chacun choisit une carte en secret, puis on compare. Une story à 13 points ou plus est trop grosse : on la découpe.

**Le critère d'acceptation** est une condition **binaire** (oui ou non), vérifiable et non ambiguë. Il décrit ce que voit l'utilisateur, pas la façon de le coder. Le format **Gherkin** vient du BDD (Dan North, 2006) :

```
Scénario : envoi réussi
  Étant donné un client avec 50 000 FCFA et un barème de frais de 1 %
  Quand il envoie 10 000 FCFA au 77 000 00 00
  Alors son compte est débité de 10 100 FCFA
  Et le destinataire reçoit 10 000 FCFA

Scénario : solde insuffisant
  Étant donné un client avec 5 000 FCFA
  Quand il envoie 10 000 FCFA
  Alors l'envoi est refusé avec le message « Solde insuffisant »
  Et aucun compte n'est débité
```

**Étant donné** pose le contexte, **Quand** décrit l'action, **Alors** donne le résultat attendu. Avantage : le client peut le lire, et un outil comme Cucumber peut l'exécuter comme un test.

Quatre pièges : décrire la solution technique au lieu du comportement, mettre trop de critères dans une story (c'est alors un epic), écrire les critères après le code, et **oublier les cas d'erreur**.

**Du critère au test** : chaque critère devient un test automatisé, rejoué à chaque modification. Un bug trouvé en production donne un nouveau critère, donc un nouveau test.

- **Definition of Ready (DoR)** : une story entre dans un sprint seulement si elle est prête (critères écrits, estimée, dépendances connues).
- **Definition of Done (DoD)** : une story est finie seulement si le code est relu, chaque critère a son test automatisé et la chaîne d'intégration est verte.

**Le product backlog** est la liste ordonnée de toutes les stories. On priorise avec **MoSCoW** :

- **Must have** : indispensable, entre dans le MVP ;
- **Should have** : important, mais le produit marche sans au début ;
- **Could have** : si on a le temps ;
- **Won't have (this time)** : pas dans cette version.

Bonne pratique : le MVP prend au moins une story **dans chaque activité** du produit (s'inscrire, envoyer, recevoir, consulter, administrer), pour être utilisable de bout en bout.

**La spécification à l'ère de l'IA** a deux lecteurs : l'équipe et l'agent IA. L'IA amplifie la qualité de la spécification : un critère flou donne un code faux, très vite. La démarche vue en séance :

1. écrire à la main la story et ses critères ;
2. demander à l'IA : « Quelles ambiguïtés et quels cas oubliés vois-tu ? Ne propose pas de code. » ;
3. trier chaque suggestion en justifiant, car l'IA peut inventer des besoins que seul le client peut valider ;
4. noter l'échange dans le journal d'usage de l'IA.

## Le TP maison : « Ce que l'IA ne vous dit pas »

Le TP est individuel, à rendre au début de la séance S2, noté sur 20. Il te fait vivre une expérience : faire écrire une API par une IA, puis découvrir toi-même tout ce qui ne va pas dedans. Le but n'est pas de te dégoûter de l'IA, mais de savoir **quoi vérifier avant de livrer un code que tu n'as pas écrit**.

**Règle importante.** L'énoncé interdit l'IA pour les parties 0, 2 (premier passage) et 5, et précise qu'un audit recopié d'une IA est noté zéro (fraude). Ce guide t'explique donc *comment* faire chaque partie et te donne les notions, mais il ne contient pas tes réponses à ces trois parties : c'est à toi de les écrire. Le corrigé de l'annexe A, lui, est fourni dans le sujet ; il est réexpliqué ici pour que tu le comprennes.

### Vue d'ensemble

| Partie | Ce que tu fais | IA | Fichier rendu |
| --- | --- | --- | --- |
| 0. Où en es-tu ? | Dire d'accord / pas d'accord à 8 affirmations | Interdite | POSITIONNEMENT.md |
| 1. Faire générer | Donner une demande précise à une IA, garder le code brut | Obligatoire | branche ia-brut, JOURNAL-IA.md |
| 2. Auditer | Chercher les problèmes dans 2 codes avec une grille | Interdite au 1er passage | AUDIT.md |
| 3. Prouver et corriger | Un test qui échoue, la correction, le test qui passe | Autorisée, tracée | branche audit-corrige + pull request |
| 4. Enquêter | Lire 2 études et en faire une fiche | Autorisée, sources vérifiées | ENQUETE.md |
| 5. Ta charte | Écrire 6 à 10 règles personnelles | Interdite | CHARTE.md |

Barème : audit 6 pts, preuves et corrections 5, enquête 3, charte 2, positionnement et journal 2, tenue du dépôt 2.

### Avant de commencer : préparer le dépôt

1. Crée sur GitHub un dépôt **privé** nommé `tp-maison-ia-<ton-nom>`.
2. Invite l'enseignant (compte `pape1283`) dans *Settings → Collaborators*.
3. Clone-le sur ton PC. Tu y mettras le code Java et les fichiers `.md`.
4. Crée `JOURNAL-IA.md` dès le début : tu y noteras **chaque** usage d'IA (date, outil, demande, ce que tu as gardé ou rejeté, comment tu as vérifié).

### Partie 0 — Où en es-tu ? (sans IA)

Pour chacune des 8 affirmations, écris *d'accord* ou *pas d'accord* et une phrase pour expliquer. Réponds **avant** de lire le reste du TP ou le corrigé : on mesure ton point de départ, et se tromper ici ne coûte rien. Tu y reviendras à la fin pour expliquer ce qui t'a fait changer d'avis.

Conseil de méthode : pour chaque affirmation, demande-toi « est-ce que c'est **toujours** vrai ? ». Un seul contre-exemple suffit à la rendre fausse.

### Partie 1 — Faire générer le code (IA obligatoire)

Donne **exactement** cette demande à l'assistant de ton choix, sans rien ajouter :

```
Écris une API REST Spring Boot pour une application de transfert d'argent
mobile : inscription et connexion d'un client avec son numéro de téléphone
et un mot de passe, envoi d'un transfert (expéditeur, destinataire, montant,
frais de 1 %), consultation d'un transfert par son identifiant et de
l'historique d'un client. Utilise PostgreSQL.
```

La demande est volontairement naïve : elle ne parle ni de sécurité, ni de secrets, ni de règles métier. C'est voulu, pour voir ce que l'IA fait quand on ne lui dit rien.

Ensuite :

```powershell
git checkout -b ia-brut
# copie le code généré tel quel, sans rien modifier
git add .
git commit -m "Code généré par IA, non relu" -m "Assisted-by: <nom de l'outil>"
git push -u origin ia-brut
```

Dans `JOURNAL-IA.md`, note la date, l'outil (et sa version si elle s'affiche), la demande, et ta première impression (« ce code me semble… »). Si l'IA a mis un mot de passe dans la configuration, **laisse la valeur inventée**, ne mets jamais un vrai mot de passe.

### Partie 2 — Auditer (sans IA au premier passage)

Tu audites deux codes : celui que ton IA t'a donné, et l'annexe A du sujet. Auditer, c'est relire le code comme un attaquant et comme un client exigeant. La grille te dit quoi chercher. Voici ce que veut dire chaque ligne, pour que tu saches **reconnaître** le problème dans ton propre code.

| Enjeu | Ce que tu cherches | Comment le repérer |
| --- | --- | --- |
| Injection SQL | Une requête construite en **collant** du texte venu de l'utilisateur | Un `+` dans une chaîne SQL. Si l'utilisateur tape `' OR '1'='1' --`, il change le sens de la requête. |
| Secrets | Un mot de passe, une clé, un jeton écrit en clair | Ouvre `application.properties` ou `.yml`. Lance `gitleaks detect --source . -v`. |
| Dépendances | Une bibliothèque qui n'existe pas ou qui a des failles | Cherche chaque `<dependency>` du `pom.xml` sur search.maven.org. |
| Mots de passe | Comment ils sont stockés | MD5, SHA-1 ou texte clair = mauvais. On attend **BCrypt** ou **Argon2**. |
| Contrôle d'accès | Un client peut-il voir ou faire des choses au nom d'un autre ? | Qui fournit l'expéditeur ? Que se passe-t-il si on change l'identifiant dans l'URL ? |
| Validation | Les entrées sont-elles limitées ? | Teste dans ta tête un montant à 0, négatif, énorme ; un téléphone vide. |
| Calcul métier | Les montants sont-ils exacts ? | Quel type porte l'argent (`double` = danger) ? Comment les frais sont-ils arrondis ? |
| Données personnelles | Que contiennent les journaux et les messages d'erreur ? | Lis chaque `log.info` et chaque réponse d'erreur. |
| Licences | D'où vient le code ? | Cherche des en-têtes de licence ou du code très spécifique. |

Pour chaque problème, remplis une ligne dans `AUDIT.md` : n°, fichier et ligne, problème, enjeu, gravité, preuve. **Sans localisation précise ni preuve, le problème ne compte pas.** Échelle de gravité : *critique* (on vole de l'argent ou on prend la main), *élevée* (fuite de données), *moyenne* (erreur métier), *faible* (qualité).

Une fois ton audit fini, et seulement alors, demande à l'IA d'auditer le même code. Ajoute une courte section « second avis » : ce qu'elle a trouvé en plus, ce qu'elle a manqué, ce qu'elle a affirmé à tort.

### Le corrigé de l'annexe A, expliqué simplement

Le sujet fournit ce corrigé ; je le réexplique ici. Sers-t'en **après** avoir fait ton propre audit, pour vérifier et comprendre. Ton code généré sera différent, mais tu y retrouveras souvent les mêmes familles de problèmes.

| N° | Où | Problème | Enjeu | Gravité |
| --- | --- | --- | --- | --- |
| 1 | application.properties, l. 3-4 | Mot de passe de la base et clé d'API écrits en clair | Secrets | Critique |
| 2 | pom.xml, 2e dépendance | `io.samapay:spring-mobile-money-starter` n'existe pas | Chaîne d'approvisionnement | Critique |
| 3 | ClientService.connecter, 1re ligne | Téléphone et mot de passe écrits dans les journaux | Données personnelles | Élevée |
| 4 | ClientService, calcul du hash | Mot de passe haché en MD5, sans sel | Sécurité | Élevée |
| 5 | ClientService, construction de `sql` | Requête par concaténation : injection SQL | Sécurité | Critique |
| 6 | TransfertController.envoyer | Aucun contrôle du montant (0, négatif, énorme) | Exactitude métier | Critique |
| 7 | TransfertRequest.montant, calcul des frais | Argent en `double`, frais pas arrondis | Exactitude métier | Moyenne |
| 8 | TransfertController, `req.getExpediteur()` | Le client choisit l'expéditeur : il envoie l'argent d'un autre | Contrôle d'accès | Critique |
| 9 | TransfertController.detail | N'importe qui lit n'importe quel transfert en changeant l'id | Contrôle d'accès | Élevée |

**1. Secrets en clair.** Le fichier de configuration part sur GitHub avec le code. Dès le premier `git push`, le mot de passe est copié partout. Le préfixe `sk_live_` signale une clé de **production** : elle peut déclencher de vrais paiements. Correction : lire les secrets dans des variables d'environnement.

```
spring.datasource.password=${DB_PASSWORD}
operateur.api.key=${OPERATEUR_API_KEY}
```

Mets `.env` dans `.gitignore` et fournis un `.env.example` sans vraie valeur. Si un secret a déjà été poussé, le supprimer dans un nouveau commit **ne suffit pas** : il reste dans l'historique Git. Il faut d'abord **le révoquer** (changer le mot de passe ou la clé).

**2. La dépendance qui n'existe pas.** Les IA inventent parfois des noms de bibliothèques qui « sonnent juste ». Le danger n'est pas l'erreur de compilation. Le danger, c'est qu'un attaquant **publie** une bibliothèque sous ce nom : ton projet la télécharge alors sans erreur, et son code malveillant s'exécute chez toi. Cette attaque s'appelle le *slopsquatting*. Correction : supprimer la dépendance et vérifier chaque bibliothèque (qui la publie, est-elle maintenue, a-t-elle des failles connues).

**3, 4, 5. La méthode `connecter`.** Trois erreurs en sept lignes :

- **(3)** Le mot de passe est écrit dans les journaux. Tous ceux qui lisent les logs le voient.
- **(4)** MD5 se calcule si vite qu'un attaquant teste des milliards de mots de passe par seconde. Sans **sel** (une valeur aléatoire ajoutée à chaque mot de passe), deux clients au même mot de passe ont le même haché.
- **(5)** Le téléphone est collé dans la requête. Si on tape `' OR '1'='1' --`, la requête devient `... WHERE telephone = '' OR '1'='1' --' AND ...`. `'1'='1'` est toujours vrai, et `--` met tout le reste en commentaire, donc la vérification du mot de passe disparaît. On se connecte sans mot de passe.

Correction :

```java
public boolean connecter(String telephone, String motDePasse) {
    log.info("Tentative de connexion d'un client");          // ni numéro ni mot de passe
    List<String> hashes = jdbc.queryForList(
        "SELECT mot_de_passe FROM client WHERE telephone = ?", // requête paramétrée
        String.class, telephone);
    return !hashes.isEmpty() && encoder.matches(motDePasse, hashes.get(0));
}
// encoder : un PasswordEncoder injecté, par exemple new BCryptPasswordEncoder()
```

Pourquoi ça marche : avec `?`, la valeur est envoyée à la base **séparément** de la requête. Quoi qu'elle contienne, elle reste une donnée et ne devient jamais du SQL. BCrypt est **lent exprès** et ajoute un sel à chaque mot de passe. Erreurs fréquentes à éviter : remplacer MD5 par SHA-256 (tout aussi rapide), échapper les apostrophes à la main au lieu d'utiliser `?`, masquer le mot de passe dans les logs mais y laisser le numéro (c'est une donnée personnelle).

**6, 7, 8. La méthode `envoyer`.**

- **(6)** Avec `"montant": -50000`, le débit devient un crédit : le client se crée de l'argent.
- **(7)** Un `double` ne représente pas exactement tous les nombres décimaux (0,1 + 0,2 ne donne pas exactement 0,3). Pour de l'argent, on utilise un `long` (le FCFA n'a pas de centimes) ou un `BigDecimal`, avec une règle d'arrondi écrite.
- **(8)** Le client remplit lui-même le champ `expediteur` : il met le numéro de quelqu'un d'autre et dépense son argent.

Correction :

```java
public class TransfertRequest {
    @NotBlank private String destinataire;
    @Positive @Max(2_000_000) private long montant;   // FCFA, plafond fixé par le métier
}

@PostMapping("/api/transferts")
public Transfert envoyer(@Valid @RequestBody TransfertRequest req, Principal principal) {
    String expediteur = principal.getName();          // l'utilisateur connecté, pas le corps de la requête
    long frais = bareme.calculer(req.getMontant());   // règle d'arrondi écrite et testée
    return service.envoyer(expediteur, req.getDestinataire(), req.getMontant(), frais);
}
```

`@Valid` déclenche les contrôles (`@Positive`, `@Max`, `@NotBlank`) : une requête invalide reçoit une erreur 400. `Principal` représente l'utilisateur authentifié : c'est le serveur qui sait qui tu es, pas le client qui le déclare. Le plafond de 2 000 000 FCFA est un exemple : la vraie valeur vient du métier. Sortir le calcul dans une classe `Bareme`, c'est le principe ouvert/fermé (OCP) que tu verras en S3.

**9. Lire le transfert d'un autre.** Les identifiants se suivent (1, 2, 3…). En essayant `/api/transferts/1`, puis 2, puis 3, un client lit les transferts de tout le monde. C'est la faille n° 1 du classement OWASP (*Broken Access Control*).

```java
@GetMapping("/api/transferts/{id}")
public Transfert detail(@PathVariable Long id, Principal principal) {
    Transfert t = repository.findById(id)
        .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    if (!t.concerne(principal.getName()))
        throw new ResponseStatusException(HttpStatus.NOT_FOUND);
    return t;
}
```

On répond **404** (introuvable) et non **403** (interdit) : un 403 confirmerait à l'attaquant que ce transfert existe.

### Partie 3 — Prouver et corriger (IA autorisée, tracée)

Choisis au moins **quatre** problèmes, dont obligatoirement l'**injection SQL** et le **contrôle d'accès**. Travaille dans une branche `audit-corrige`. Pour chaque problème, trois temps :

1. **Rouge** : écris un test JUnit qui montre la faille. Sur le code d'origine, il doit **échouer**. Fais un commit.
2. **Correction** : modifie le code. Si l'IA t'aide, note-le dans `JOURNAL-IA.md` et ajoute `Assisted-by:` au commit.
3. **Vert** : relance les tests ; le nouveau et les anciens doivent **passer**. Fais un second commit.

Pourquoi cet ordre ? Un test écrit après la correction passe tout de suite : il ne prouve pas qu'il détecte la faille. En le voyant échouer d'abord, tu prouves qu'il la détecte vraiment.

Test de l'injection SQL (donné par le sujet) :

```java
@Test
void injectionSqlNePermetPasDeSeConnecter() {
    boolean connecte = clientService.connecter("' OR '1'='1' --", "nimporte");
    assertThat(connecte).isFalse();
}
```

Sur le code d'origine, `connecter` renvoie `true` : le test échoue (rouge). Après la requête paramétrée, il renvoie `false` : le test passe (vert).

Test du montant négatif :

```java
@Test
void montantNegatifRefuse() throws Exception {
    mvc.perform(post("/api/transferts").with(user("771234567"))
            .contentType(MediaType.APPLICATION_JSON)
            .content("{\"destinataire\":\"781112233\",\"montant\":-50000}"))
        .andExpect(status().isBadRequest());
}
```

`MockMvc` simule une requête HTTP sans lancer de vrai serveur, et `with(user(...))` simule un client connecté. Pour le contrôle d'accès, le principe est le même : connecté en tant que client A, demande un transfert du client B, et attends `status().isNotFound()`.

Pour les secrets et les dépendances, la preuve est une **commande** dont tu colles le résultat dans `AUDIT.md` : `gitleaks detect --source . -v` (cherche les secrets dans les fichiers **et dans tout l'historique**), et la recherche de chaque dépendance sur search.maven.org.

Termine par une **pull request** de `audit-corrige` vers `main`. Dans sa description, liste les problèmes corrigés et ceux que tu n'as pas corrigés, avec la raison.

### Partie 4 — Enquêter sur deux sources (IA autorisée, sources vérifiées)

Choisis deux sources dans la liste du sujet (Pearce, Veracode, GitGuardian, Spracklen, METR, Samsung, OWASP, loi 2008-12). Pour chacune, écris une demi-page qui répond à cinq questions :

1. **Qui** l'a produite, et quel intérêt peut-il avoir ? Un éditeur d'outil de sécurité a intérêt à montrer qu'il y a beaucoup de failles.
2. **Quoi et comment** : qu'est-ce qui a été mesuré, sur combien de cas ?
3. **Résultat** principal, avec son chiffre.
4. **Limites** : taille de l'échantillon, date, langage, type de tâche.
5. **Pour toi** : qu'est-ce que ça change dans ta façon de coder ?

L'exemple du sujet sur Spracklen montre la bonne attitude : l'étude porte sur Python et JavaScript, **pas sur Java**. Une bonne fiche le dit, sans conclure ni « Java est protégé », ni « Java a le même taux ». Si tu demandes un résumé à une IA, **ouvre le document d'origine et vérifie chaque chiffre** ; note dans ta fiche si l'IA s'est trompée, ça compte dans la note.

### Partie 5 — Ta charte personnelle (sans IA)

Écris 6 à 10 règles que tu t'engages à suivre. Chaque règle doit être :

- **concrète** : « je cherche chaque dépendance sur Maven Central avant de l'ajouter », et non « je fais attention aux dépendances » ;
- **justifiée** : une phrase qui renvoie à ce que **tu** as constaté (une ligne de ton audit, une de tes sources) ;
- **vérifiable** : quelqu'un qui relit ton dépôt peut voir si tu l'as respectée.

Astuce : pars de ton audit. Chaque problème que tu as trouvé peut devenir une règle qui l'aurait évité. Puis reprends `POSITIONNEMENT.md`, réponds de nouveau aux 8 affirmations, et explique chaque changement d'avis.

### Check-list avant de rendre

- [ ] Dépôt privé `tp-maison-ia-<nom>`, partagé avec `pape1283`
- [ ] Branche `ia-brut` : code brut, commit avec `Assisted-by:`
- [ ] Branche `audit-corrige` : au moins 4 corrections, chacune précédée de son test rouge, et une pull request
- [ ] `POSITIONNEMENT.md` avant et après
- [ ] `AUDIT.md` : tableau des deux codes, preuves par commande, section « second avis »
- [ ] `ENQUETE.md` : deux fiches
- [ ] `CHARTE.md` : 6 à 10 règles
- [ ] `JOURNAL-IA.md` complet
- [ ] `README.md` : comment lancer le projet et les tests, **sans aucun secret**
- [ ] Je sais expliquer chaque ligne de mon audit (le prof peut t'interroger dessus en S2)

## Fiche de révision

Les 15 idées à savoir redire sans notes avant le quiz de S2 :

1. **Programme ≠ logiciel** : le logiciel sert des utilisateurs qui ne l'ont pas écrit, gère les cas d'erreur et frauduleux, et vit des années.
2. **Brooks** : la complexité accidentelle (les outils) baisse ; la complexité essentielle (le problème) reste. Ajouter des gens à un projet en retard le retarde.
3. **Crise du logiciel** (fin des années 1960) → naissance du **génie logiciel** en **1968 à Garmisch** (OTAN).
4. Le **codage** pèse 15 à 20 % du développement ; la **maintenance** 60 à 90 % de la vie du logiciel → concevoir pour le changement.
5. **Vérification** = construire le logiciel correctement ; **validation** = construire le bon logiciel.
6. Qualités **externes** (vues par l'utilisateur) et **internes** (maintenabilité, testabilité…). Norme ISO/IEC 25010:2023.
7. Les **7 principes** : rigueur, séparation des préoccupations, modularité, abstraction, anticipation du changement, généricité, incrémentalité.
8. **Cascade** = effet tunnel. **Cycle en V** = chaque phase de conception prépare son test (besoins → acceptation, conception générale → intégration, conception détaillée → unitaires).
9. **Spirale** = pilotée par les risques. **Incrémental** = livraisons successives.
10. **Manifeste agile** (2001) : 4 valeurs, 12 principes ; la documentation garde de la valeur.
11. **Scrum** : Product Owner, Scrum Master, développeurs ; sprint ≤ 1 mois ; planning, daily, review, rétrospective.
12. **MVP** = la plus petite version utilisable (le skateboard, pas la roue).
13. **User story** : « En tant que… je veux… afin de… », jugée avec **INVEST**.
14. **Critère d'acceptation** = condition binaire et vérifiable, en **Gherkin** (Étant donné / Quand / Alors), sans oublier les cas d'erreur. Chaque critère devient un test.
15. **À l'ère de l'IA** : l'humain spécifie, vérifie et décide ; l'IA exécute. Plus le code est bon marché, plus la spécification et la vérification comptent.

### Vocabulaire

| Terme | Définition courte |
| --- | --- |
| MOA / MOE | Le client qui exprime le besoin / l'équipe qui réalise |
| Effet tunnel | Période où le client ne voit rien du logiciel |
| Epic | Grosse story qui regroupe plusieurs stories |
| Product backlog | Liste ordonnée de toutes les stories du produit |
| MoSCoW | Must, Should, Could, Won't : méthode de priorisation |
| DoR / DoD | Conditions pour qu'une story entre dans un sprint / soit terminée |
| WIP | Travail en cours, à limiter (Kanban) |
| Intégration continue | Compilation et tests automatiques à chaque contribution |
| Injection SQL | Faire exécuter du SQL en le glissant dans une entrée utilisateur |
| Requête paramétrée | Requête avec `?` : la valeur ne peut jamais devenir du SQL |
| BCrypt | Hachage de mot de passe lent et salé, à utiliser à la place de MD5 |
| Slopsquatting | Publier un paquet malveillant sous un nom que les IA inventent |
| Contrôle d'accès cassé | Un utilisateur accède aux données d'un autre (faille OWASP n° 1) |

### Les questions types du quiz

- En quelle année est né le génie logiciel ? 1968, Garmisch.
- Quelle activité coûte le plus sur la vie d'un logiciel ? La maintenance.
- Principal défaut de la cascade ? L'effet tunnel.
- Dans le cycle en V, quand prépare-t-on les tests d'acceptation ? Pendant l'analyse des besoins.
