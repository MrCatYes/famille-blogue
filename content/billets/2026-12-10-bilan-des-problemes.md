---
title: "Bilan : tous les problèmes, du jalon 1 à la production"
date: 2026-12-10
description: "Les problèmes rencontrés depuis le début du projet : ceux de ma démarche, relevés par les corrections, ceux de la conception, et ceux que seul le déploiement a montrés. Ce qu'ils ont en commun, et ce que j'en retiens."
draft: false
---

Ce billet fait le tour des problèmes du projet, du jalon 1 jusqu'à la mise en production. Je les ai regroupés en quatre familles :
- les problèmes de démarche, que les corrections m'ont signalés ;
- les trous de conception, trouvés en écrivant ;
- les problèmes du déploiement ;
- ceux que seuls de vrais utilisateurs et de vrais courriels ont fait sortir.

Chaque fois que c'est possible, je donne le message d'erreur exact et la demande de fusion qui a corrigé le problème. Les problèmes déjà racontés en détail dans un billet précédent sont seulement résumés ici, avec un lien.

## 1. La démarche : ce que les corrections m'ont appris

### La trace dans le temps

Au jalon 1, le dépôt a été créé 48 minutes avant la remise. Le code tenait en un seul commit de plus de 2500 lignes, et les 13 issues avaient été créées en 19 secondes. L'historique ne montrait rien du travail réel.

Au jalon 2, j'ai voulu corriger ça, mais de la mauvaise façon. J'ai découpé après coup des blocs déjà écrits :
- le schéma en six commits en cinq minutes ;
- la migration et ses tests en onze minutes ;
- sept issues en deux minutes.

La correction l'a vu. Un historique découpé après coup ne vaut pas mieux qu'un gros commit.

Depuis, la règle est simple : une issue quand le besoin apparaît, une branche par story, et un commit chaque fois qu'une étape est vraiment faite et testée. Je m'arrête une fois par story, avant de pousser, pour relire la liste des commits et le texte de la demande de fusion. Les commits de la story de mise à jour de Next.js, étalés sur une journée avec une CI rouge puis corrigée, sont les premiers à avoir été reconnus comme du vrai travail.

### Les transcriptions

Au jalon 1, j'ai décidé de ne pas publier mes séances avec l'IA. Ça m'a coûté des points deux fois, au jalon 1 puis au jalon 2. Le cours demande de montrer plutôt que de raconter. Depuis le jalon 3, les transcriptions sont publiées dans un gist, après relecture, et liées depuis les billets.

### Une ADR périmée

L'ADR 0001 disait encore, au jalon 2, que les règles RLS n'étaient pas testées et qu'une troisième personne pouvait rejoindre une famille. Les deux affirmations étaient devenues fausses entre-temps. La correction l'a relevé, et la demande de fusion #31 l'a mise à jour. Une ADR décrit une décision à une date donnée. Quand la situation change, il faut la mettre à jour ou en écrire une nouvelle.

## 2. La conception : des trous trouvés en écrivant

### N'importe qui pouvait entrer dans une famille

En rédigeant l'ADR 0001, j'ai relu `join_family()`. La fonction contourne les règles RLS et ne vérifiait qu'une chose : que le code de la famille existe. Ce code était permanent et réutilisable. Quiconque le connaissait pouvait entrer dans la famille, même si elle avait déjà deux parents, et en voir toutes les données.

La solution est racontée dans le [billet du jalon 2](../2026-11-03-jalon-2-architecture/). Elle repose sur trois mesures :
- des codes à usage unique, valables une heure ;
- des codes liés à l'adresse courriel de la personne invitée ;
- des codes stockés hachés.

L'essai de bout en bout avec de vrais courriels n'a eu lieu que le 8 décembre, en production. Il est passé du premier coup.

### La RLS protège des lignes, pas des colonnes

Le deuxième trou du jalon 2 venait de là. Une règle RLS décide quelles lignes un membre peut modifier, pas quelles colonnes. La règle « chacun modifie son propre profil » aurait laissé un beau-parent écrire `role = 'parent'` dans sa propre ligne, en appelant directement l'API de Supabase. Un privilège de colonne ne laisse plus modifier que le nom, la couleur et la photo (`grant update (display_name, color, avatar_url)`).

Pour la même raison, la RLS ne vérifie que la `family_id` de la ligne écrite. Un motif de garde aurait donc pu désigner le parent d'une autre famille. Des clés étrangères composées, `(paid_by, family_id) → profiles (id, family_id)`, l'empêchent. Ces mêmes clés ont ensuite compliqué la suppression d'un compte au jalon 4. Un parent qui figure dans la garde ou les dépenses ne peut pas disparaître de la base, sinon l'historique de l'autre parent deviendrait faux. Son profil est donc anonymisé (« Ancien parent ») au lieu d'être effacé.

### « Aujourd'hui » n'est pas le même jour partout

Au jalon 3, le calendrier et le suivi du mois calculaient la date du jour dans le fuseau du serveur. Sur Vercel, le serveur est en UTC : de 19 h à minuit, il y est déjà demain. Je l'ai trouvé en relisant le code, reproduit avec `TZ=UTC` avant de déployer, et suivi au débogueur dans le [billet du jalon 3](../2026-12-05-jalon-3/). La correction a été de partager une seule fonction, `todayInQuebec()`, au lieu des quatre copies qui existaient.

## 3. Le déploiement : quatre essais pour le premier

Le déploiement continu (demande de fusion #50) applique les migrations à Supabase, puis déploie sur Vercel, à chaque fusion dans `main`. Le premier déploiement a échoué trois fois avant de passer, chaque fois pour une raison différente.

**La base locale au lieu de la vraie.** `supabase link` réussissait, mais `db push` cherchait une base sur ma propre machine :

```
Target: local stack (127.0.0.1:54322) · default; pass --remote for Famille
```

La version actuelle du CLI vise la pile locale par défaut. Il a fallu ajouter `--remote` (commit `4ca9b47`).

**Pas de terminal pour confirmer.** Le CLI demande une confirmation avant d'écrire en production, et la CI n'a personne pour répondre :

```
Confirmation required: Apply 3 migrations (target: project Famille (nbvhiozfhcskvpxrrlmj) · production).
This run can't ask because stdout is not a terminal. Nothing was changed.
```

Le job `deploy` ne tourne que sur `main`, après les tests, donc la fusion vaut confirmation. La demande de fusion #51 ajoute `--yes`.

**La mauvaise base.** Le troisième essai a vraiment exécuté les migrations :

```
Applying migration 0001_init.sql...
ERROR: relation "profiles" already exists (SQLSTATE 42P07)
```

Le projet Supabase lié n'était pas neuf. C'était celui de mon prototype, qui a son propre schéma. J'ai préféré ne pas vider la base du prototype. La production a maintenant son propre projet, construit uniquement par les migrations du dépôt (demande de fusion #52). Ensuite, j'ai découvert qu'une variable de Vercel pointait encore vers le prototype, et je l'ai corrigée dans l'interface de Vercel.

Ce qui me reste de ces trois échecs, c'est la limite du `--dry-run` que je lance sur chaque demande de fusion. Il liste les migrations, mais n'exécute pas leur SQL et ne demande aucune confirmation. Il ne pouvait voir aucun des deux derniers problèmes. Je le croyais plus utile qu'il ne l'est.

## 4. La production : ce que les vrais utilisateurs ont montré

Tout le jalon 3 avait été testé contre une base PostgreSQL en mémoire et en mode démo. Le 7 décembre, la première journée en production a fait sortir quatre problèmes en quelques heures.

**Le lien de confirmation ne menait nulle part.** Après l'inscription, la page ne disait pas qu'il fallait confirmer son adresse, et le lien du courriel ne menait nulle part. La route `/auth/confirm` manquait (#53, demande de fusion #54).

**Le logo ne s'affichait pas sur la page de connexion.** Le proxy, qui renvoie vers `/login` tout visiteur sans session, interceptait aussi les images. L'optimiseur d'images de Next va chercher `/logo.png` sans les cookies du visiteur. Il recevait donc une redirection au lieu de l'image :

```
internal image response failed for /logo.png 307
```

Le test que j'ai ajouté échouait sur `/logo.png` avant la correction (#55, demande de fusion #56).

**Le message mentait.** Sans clé d'envoi configurée, l'invitation affichait « Invitation envoyée » alors que le courriel n'était écrit que dans la console du serveur. Le message dit maintenant qu'aucun courriel n'est parti (#59, demande de fusion #60).

**Pas de courriel du tout.** Le service d'envoi choisi au départ, Resend, n'envoie qu'à l'adresse du compte tant qu'on n'a pas acheté et vérifié un nom de domaine. Je n'ai pas voulu payer pour un projet de cours. Les invitations passent maintenant par le SMTP de Gmail, avec un mot de passe d'application (#63, demande de fusion #64).

### L'erreur invisible

Après le passage à Gmail, l'invitation affichait « le courriel n'a pas pu partir ». Les journaux de Vercel, eux, ne montraient rien : le `catch` de l'action serveur avalait l'erreur. La demande de fusion #66 écrit maintenant le code, le code de réponse et le message de l'erreur SMTP. Elle n'écrit pas l'objet entier, qui contient la configuration et donc le mot de passe. Le journal suivant était clair :

```
[courriel d'invitation] { code: 'EAUTH', responseCode: 535, message: 'Invalid login: 535-5.7.8 Username and Password not accepted…' }
```

Pourtant, le mot de passe d'application était valide. Un petit script lancé sur ma machine, `nodemailer verify` avec les mêmes identifiants, répondait que Gmail les acceptait. Le problème était donc la valeur enregistrée dans Vercel, pas celle de Google. Je les ai collées de nouveau dans Vercel, puis j'ai redéployé, et le courriel est arrivé.

J'en retiens qu'une erreur qu'on ne journalise pas, on ne peut pas la diagnostiquer. Il a fallu une demande de fusion entière pour savoir quoi chercher. Corriger la variable, ensuite, n'a demandé qu'un copier-coller.

## 5. Les tests et la CI

**Une limite de l'API GitHub.** Un redéploiement a échoué avant même de commencer :

```
Failed to resolve latest Supabase CLI release: rate limit exceeded
```

L'action qui installe le CLI de Supabase interroge l'API de GitHub pour trouver la dernière version, et cette API était temporairement saturée. Relancer le job a suffi. Je n'ai rien changé au code.

**Un test échoué, poussé quand même.** Avant la demande de fusion #70, la suite locale avait un test en échec. La commande que l'agent utilisait enchaînait les tests puis le `git push` sans vérifier le résultat des tests. Le push est donc parti quand même. L'agent me l'a signalé tout de suite. Les essais suivants donnaient 280 sur 280 et la CI était verte, mais la cause restait inconnue. Depuis, la commande s'arrête si les tests échouent (`set -o pipefail`).

**La cause, trouvée deux jours plus tard.** Le 8 décembre, la suite complète a fait échouer sept fichiers de tests de la base de données, d'un coup :

```
Error: Hook timed out in 10000ms.
```

Chaque fichier de ces tests crée sa propre base PostgreSQL en mémoire (PGlite) et y applique toutes les migrations. Quand tous les fichiers tournent en parallèle, la préparation de certains dépasse dix secondes, avant même le premier test. Avec deux workers, la même suite passe au complet. Aucun test n'était faux : c'est la machine qui était saturée. C'est très probablement aussi l'échec isolé d'avant la demande de fusion #70. Je lance maintenant la suite locale avec `--maxWorkers=2`.

## Ce que ces problèmes ont en commun

**Le vrai environnement montre ce que les simulations cachent.** Le fuseau horaire, la mauvaise base, le proxy et les images, la variable de Vercel, le service d'envoi qui n'envoie à personne : aucun de ces problèmes n'apparaissait en mode démo ni contre la base en mémoire. Les tests de la base de données ont bien attrapé les trous de sécurité, et ils restent la meilleure décision du projet. Mais il aurait fallu un vrai projet Supabase dès le jalon 2, et un vrai courriel dès la première invitation.

**Les messages doivent dire la vérité.** « Invitation envoyée » sans envoi, ou une erreur avalée par un `catch`, coûtent plus de temps que l'erreur elle-même. Il faut écrire dans les journaux ce qui s'est passé, sans exposer de secret, et montrer à l'utilisateur ce qui a vraiment eu lieu.

**Les outils ont des limites qu'il faut connaître.** Le `--dry-run` qui n'exécute rien, le CLI qui vise la pile locale par défaut, le pipeline qui ne regarde pas le résultat des tests : chaque fois, l'outil faisait exactement ce qu'il annonçait, et c'est moi qui en attendais plus.

**L'historique raconte la démarche.** C'est la leçon des jalons 1 et 2. Il ne s'agit pas de faire joli après coup, mais de travailler par petites étapes et de les enregistrer au moment où elles sont faites.
