Source: https://plainprobe.github.io/fr/guides/verifier-entreprise-siren-siret/

Par [Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

[English version](https://plainprobe.github.io/guides/check-french-company-siren/)

# Comment vérifier une entreprise française par son SIREN ou son SIRET

Chaque entreprise française possède un numéro SIREN à 9 chiffres, et chacun de ses établissements un SIRET à 14 chiffres (le SIREN suivi de 5 chiffres). Vous pouvez vérifier une entreprise gratuitement sur le site officiel Annuaire des Entreprises ou avec l'API publique gratuite Recherche d'entreprises, contrôler son numéro de TVA intracommunautaire avec le service VIES de la Commission européenne, et rechercher d'éventuelles procédures collectives au BODACC. Pour vérifier des centaines d'entreprises d'un coup et obtenir un JSON propre, utilisez un outil de traitement en masse construit sur ces sources officielles.

## SIREN, SIRET et numéro de TVA

- **SIREN** : 9 chiffres, il identifie l'unité légale. Son dernier chiffre est une clé de Luhn : une faute de frappe peut donc être détectée avant toute recherche.
- **SIRET** : 14 chiffres = SIREN + numéro d'établissement à 5 chiffres (NIC). Une entreprise a un SIRET pour son siège et un par établissement.
- **Numéro de TVA français** : `FR` + une clé à 2 chiffres + le SIREN. La clé vaut `(12 + 3 × (SIREN mod 97)) mod 97`, complétée à 2 chiffres. Exemple : Danone, SIREN 552032534, TVA FR27552032534.

## Les moyens officiels et gratuits de vérifier une entreprise

- **Annuaire des Entreprises** (annuaire-entreprises.data.gouv.fr) : le site public et gratuit de l'État ; recherche par nom, SIREN ou SIRET.
- **API Recherche d'entreprises** (recherche-entreprises.api.gouv.fr) : gratuite, sans clé, en JSON, construite sur SIRENE (INSEE) et le registre national des entreprises ; environ 7 requêtes par seconde.
- **API Sirene de l'INSEE** : le répertoire statistique lui-même, gratuit avec un compte et une clé.
- **VIES** (ec.europa.eu/taxation_customs/vies) : vérification officielle qu'un numéro de TVA est enregistré pour les échanges intracommunautaires. Le service est souvent saturé, en particulier pour la France la nuit (heure de Paris) : réessayez plus tard.
- **BODACC** (bodacc.fr et son open data) : les annonces légales officielles, dont l'ouverture des procédures collectives (sauvegarde, redressement, liquidation).

## Les points à contrôler avant de travailler avec une entreprise

- Le statut : active ou cessée, et la date de création.
- Une forme juridique et un code d'activité (NAF) cohérents avec ce qu'elle vous vend.
- L'adresse du siège et le nombre d'établissements ouverts.
- Un numéro de TVA valide dans VIES si vous facturez au sein de l'UE.
- Les annonces BODACC récentes : une procédure collective est un signal d'alerte pour les délais de paiement.

## Vérifier de nombreuses entreprises d'un coup

À la main, ce travail prend des heures pour une liste de fournisseurs ou de prospects. Un outil de traitement en masse lit votre liste de SIREN, de SIRET ou de noms et renvoie une fiche propre par entreprise. [Plainprobe Données d'entreprises françaises](https://plainprobe.github.io/fr/outils/enrichissement-entreprise-par-domaine/) le fait à partir des données ouvertes officielles citées plus haut, avec en option les vérifications VIES et BODACC dans la même exécution, pour 0,005 $ par fiche ; les numéros invalides sont détectés localement et ne sont pas facturés.

D'autres outils de l'Apify Store collectent des données d'entreprises françaises en extrayant le contenu de sites tiers ; vérifiez la licence de la source avant de réutiliser ou de revendre ces données. Les données ouvertes officielles sont publiées sous Licence Ouverte Etalab 2.0, qui autorise la réutilisation et la revente.

## Données personnelles

Les entrepreneurs individuels sont des personnes physiques : leur nom et leur adresse sont des données personnelles au sens du RGPD. Les dirigeants d'entreprise sont eux aussi des personnes physiques. Si vous avez seulement besoin de vérifier l'entreprise, évitez de les collecter ; Plainprobe ne renvoie volontairement aucune donnée personnelle.

## Questions fréquentes

**Quelle est la différence entre SIREN et SIRET ?**

Le SIREN est le numéro à 9 chiffres de l'entreprise ; le SIRET est le numéro à 14 chiffres de l'un de ses établissements (le SIREN suivi d'un NIC à 5 chiffres).

**Comment trouver le numéro de TVA d'une entreprise française ?**

Il s'écrit FR + une clé à 2 chiffres + le SIREN, la clé valant (12 + 3 x (SIREN mod 97)) mod 97. Vérifiez ensuite qu'il est enregistré auprès du service européen VIES.

**Existe-t-il une API gratuite pour les données d'entreprises françaises ?**

Oui : l'API publique Recherche d'entreprises (recherche-entreprises.api.gouv.fr) est gratuite, ne demande pas de clé et renvoie du JSON, à environ 7 requêtes par seconde.

**Comment savoir si une entreprise française fait l'objet d'une procédure collective ?**

Recherchez les annonces de sauvegarde, de redressement ou de liquidation judiciaire au BODACC, le bulletin officiel des annonces civiles et commerciales, disponible en open data.

## Outil associé

- [Données d'entreprises françaises par SIREN, SIRET ou nom](https://plainprobe.github.io/fr/outils/enrichissement-entreprise-par-domaine/)

## Autres guides en français

- [Comment valider un numéro SIREN ou SIRET (clé de Luhn, avec code)](https://plainprobe.github.io/fr/guides/valider-numero-siren-siret/)
- [Comment trouver l'entreprise derrière un site web (raison sociale, TVA)](https://plainprobe.github.io/fr/guides/trouver-entreprise-derriere-un-site/)
