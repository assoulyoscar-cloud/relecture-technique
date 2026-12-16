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
