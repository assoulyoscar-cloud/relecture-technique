# Relecture technique assistée — paysage et VRD

Contrôle technique de documents de maîtrise d'œuvre (CCTP, DPGF, BPU, DQE, comptes rendus) avant envoi, avec la même couverture que MOE Copilot : les normes restent les normes, seules les nouveautés sont récupérées par veille.

## Ce que l'outil vérifie

- **Normes** : références NF, EN, ISO, DTU, fascicules, CCAG confrontées à une base de normes ; norme remplacée, absente de la base ou périmée signalée. Veille des nouvelles normes et mises à jour, proposées à validation humaine avant intégration à la base.
- **Cohérence CCTP / DPGF** : même numérotation, poste CCTP sans ligne, ligne sans article, doublons.
- **Postes manquants** : le CCTP standard sert de référence de ce qui doit s'y trouver. Exemple : plantation d'arbres sans terre végétale, sans fosse, sans tuteurage = oubli signalé.
- **Quantités et prix** : unités incohérentes (m, m², m³, u), quantités ou prix manquants, dépassement d'enveloppe supérieur à +20 %.
- **Forme** : noms propres, dates, échéances, renvois d'annexes inexistants, restes de copier-coller d'un autre projet.

## Sortie

Alertes classées par gravité, chacune pointant le poste ou le passage concerné. « Revérifier » relance le contrôle après correction. L'humain tranche : vraie erreur ou fausse alerte, le taux est mesuré.

## Profils

Paysage et VRD, phases AVP, PRO, VISA, DET, AOR. Moteur commun, listes de contrôle par profil et par type de document.

## Tests

Exemple fictif avec erreurs volontaires dans `exemples/` : plantation sans terre, norme remplacée, unité incohérente, ligne sans article. Chaque règle correspond à au moins un test automatisé.

## Sécurité

Aucune donnée client dans le dépôt public, exemples anonymisés, aucune clé dans le code, documents relus jamais modifiés sans validation.

## Forme de l'outil

Site de test hébergé sur Vercel, comme MOE Copilot en phase test. L'utilisateur importe un fichier Word, Excel ou PDF ; l'outil le lit et le décode (articles du CCTP, lignes de DPGF/BPU/DQE, tableaux), puis vérifie :

- les normes citées : présentes ou manquantes, toujours à jour ou remplacées ;
- la cohérence technique des prescriptions : par exemple un platelage décrit avec lambourdes mais sans vis ni fixation doit déclencher une alerte, de même qu'une plantation sans terre.

## Sortie annotée

Le résultat est un document corrigé avec annotations, comme un Word en mode révision : chaque alerte est accrochée au passage concerné, avec la correction proposée. L'humain accepte ou refuse chaque annotation, rien n'est modifié sans validation.

## Principe simplifié : une relecture, quel que soit le fichier

Pas un module par type de fichier. Peu importe ce qu'on envoie, CCTP, DPGF, BPU, DQE, compte rendu, note, l'outil lit, analyse par mots-clés et par contexte, comme un LLM, et suit la cohérence de ce qui est écrit.

## Ton des annotations : à vérifier, pas faute

L'outil ne dit jamais « c'est une faute ». Il dit « à vérifier », en précisant ce qui se fait normalement dans les règles de l'art, et en demandant si l'écart est volontaire ou non de la part du client. Exemple : « Normalement, un platelage sur lambourdes est vissé. Ici aucune fixation n'est mentionnée : est-ce voulu ? »

## Veille des normes, tous les cinq mois

Les normes ne changent pas souvent : une vérification tous les cinq mois suffit. Sources officielles : AFNOR, Légifrance, fascicules et sites officiels équivalents.

Règles d'import :
- Nouvelle norme repérée en ligne sur une source officielle : vérification, puis import dans la base de relecture technique.
- En cas de doute sur la réalité, la date d'application ou le périmètre de la norme : alerte à l'humain, aucun import tant que le doute n'est pas levé. On n'importe jamais en cas de doute.

Exemple : norme garde-corps sur la hauteur et la distance de chute mise en place en 2025 ; des dossiers déposés en 2024, conformes à l'époque, ne le sont plus en 2026. La veille doit faire remonter ce type de changement pour que les documents relus soient jugés avec la norme en vigueur à la date de relecture, en signalant l'écart comme « à vérifier ».

## Annotations sourcées, jamais inventées

- Une mention à relire n'est émise que si elle existe vraiment ; on n'invente ni mention, ni norme, ni référence qui y ressemble.
- Chaque annotation est appuyée par un élément public vérifiable : norme AFNOR, CCAG, fascicule, texte officiel, avec référence précise et dates, par exemple « selon la norme NF …, appliquée depuis juillet 2023, l'épaisseur ne doit pas dépasser … ». Pas d'appui tiré d'un autre CCTP.
- Sans source vérifiable, l'annotation le dit et reste une simple question de contexte, sans référence fabriquée.
- Toujours mise en contexte : 60 cm de terre, c'est trop peu pour un arbre, largement suffisant pour des vivaces. L'annotation tient compte de ce qui est planté ou construit à cet endroit avant de signaler un écart.

## Architecture et veille des normes

### Aujourd'hui, prototype
- Page statique unique, tout se passe dans le navigateur de l'utilisateur : import Word, Excel, PDF ou texte, garde-fou de domaine, règles de relecture, annotations sourcées, export Word modifiable.
- Aucun serveur, aucune base de données, aucun envoi du fichier : le document importé ne quitte pas l'appareil.
- Les références citées sont écrites dans le code, vérifiées sur les sources officielles au moment de l'écriture. Aucune veille automatique n'est encore branchée : ni rappel, ni cloud, ni GitHub Actions ne surveillent les normes à ce jour.

### Cible, site de test Vercel
- Frontend Vercel, même parcours épuré. Backend léger seulement si nécessaire, analyse par mots-clés et contexte, base de normes versionnée.
- Base de normes : chaque référence avec source officielle, dates d'application, lien, statut à jour, remplacée ou à vérifier. Départ : les 23 références de MOE Copilot, à vérifier une par une avant tout usage.
- Veille tous les cinq mois, sources officielles uniquement : AFNOR, Légifrance, fascicules du CCTG, CCAG, règles professionnelles. Deux voies possibles, à choisir : tâche planifiée côté Muse qui prépare un rapport et alerte Oscar, ou GitHub Actions dans le dépôt qui ouvre une issue ou une pull request de mise à jour.
- Règle d'import : nouvelle norme vérifiée sur la source officielle, import direct dans la base ; au moindre doute, pas d'import, alerte à Oscar qui tranche. Oscar n'intervient que sur les doutes, pas sur la veille courante.
- Chaque mise à jour de la base est versionnée sur GitHub : on sait quelle version des normes a servi à chaque relecture, et on peut revenir en arrière.

## Données sensibles et RGPD : architecture retenue

- Le plus solide pour ce produit : analyse 100 % locale dans le navigateur. Le fichier importé n'est ni envoyé, ni stocké, ni journalisé ; fermer ou recharger la page efface le document de la mémoire de travail.
- Le chiffrement pendant l'import (HTTPS/TLS) protège un transfert, mais ne suffit pas à rendre un service conforme au RGPD. Sans transfert ni stockage, il n'y a rien à intercepter ni à conserver : c'est plus protecteur qu'un import chiffré vers un serveur.
- Avertissement à l'import si des données personnelles sont détectées (e-mails, téléphones) et invitation à retirer noms, coordonnées et signatures non nécessaires.
- Avant tout passage serveur ou IA externe : HTTPS/TLS, chiffrement au repos, pseudonymisation des noms, adresses et coordonnées avant envoi, suppression automatique après analyse, aucune réutilisation pour entraîner un modèle sans autorisation, sous-traitants identifiés avec contrat de traitement, information des utilisateurs, durées de conservation et droits d'accès, rectification et suppression.
- Formulation publique honnête : « Analyse locale, aucun envoi ni stockage du document. » Ne jamais annoncer un chiffrement ou une conformité qui n'est pas effectivement en place.

## Formulaire de contact : décision du 2026-12-16

Oscar laisse le formulaire en maquette pour l'instant, sans raccordement d'envoi. Option préparée pour plus tard : Formward gratuit, hébergé en Suède, notification Mailjet France, suppression automatique après 30 jours ; alternative Forminit, Irlande. Fiche de comparaison conservée par Muse, aucun compte créé.
