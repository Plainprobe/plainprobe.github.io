Source: https://plainprobe.github.io/fr/outils/enrichissement-entreprise-par-domaine/

Updated 23 December 2026

[English version](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

# Enrichissement d'entreprise par domaine : entité légale vérifiée, TVA et contacts

Plainprobe Enrichissement d'entreprise par domaine (Company Enrichment by Domain) est un outil payé au résultat sur la plateforme Apify : à partir du site web d'une entreprise, il lit les mentions légales et les pages contact et « à propos », repère les identifiants publiés (SIREN, TVA, USt-IdNr, Y-tunnus, org.nr, IČO, KvK, LEI…), les vérifie en direct dans les registres officiels de France, de Norvège, de Finlande et de République tchèque, dans le service européen VIES et dans GLEIF, puis ajoute les coordonnées professionnelles publiques, le fournisseur de messagerie et les technologies du site. Chaque site donne une ligne JSON avec un score de confiance et la source de chaque information. Le prix est de 0,005 $ par entreprise enrichie ; les sites vides, bloqués ou injoignables sont gratuits. [Essayer sur Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site) [L'utiliser depuis un agent IA](https://plainprobe.github.io/fr/outils/enrichissement-entreprise-par-domaine/#agents-ia)  ![Exemple réel de résultat de Enrichissement d'entreprise par domaine : entité légale vérifiée, TVA et contacts](https://plainprobe.github.io/assets/hero/company-enrichment-hero.webp)

## Que renvoie l'outil ?

L'outil renvoie un élément JSON par site web, avec tous les champs toujours présents (null lorsqu'une valeur est inconnue) et des erreurs typées, non facturées, en cas d'échec. Le tableau détaille le contenu de chaque résultat.

| Vérification officielle | Les numéros d'entreprise lus sur le site sont vérifiés en direct dans les registres français, norvégien, finlandais et tchèque ; les numéros de TVA dans VIES ; les LEI dans GLEIF |
| --- | --- |
| Identifiants de 13 pays | SIREN/SIRET, TVA des 27 États membres, HRB, FN, Companies House, org.nr, Y-tunnus, registrikood, IČO, KvK, KBO, LEI, chacun contrôlé par son format et sa clé |
| Niveau de certitude | Niveau de vérification, confiance de 0 à 100, indicateur nameConsistent lorsque le nom officiel diffère de la marque, justification en clair |
| Sites de groupe | Quand un site cite plusieurs entités, toutes sont vérifiées et celle qui porte le nom de la marque est renvoyée ; les autres figurent dans relatedEntities |
| Contacts et technologies | E-mails publics avec contrôle du serveur de messagerie (MX), téléphones au format E.164, réseaux sociaux, fournisseur de messagerie, SPF et DMARC, âge du domaine, technologies |
| Facturation honnête | Un seul événement par entreprise enrichie ; les sites invalides, injoignables, bloqués, en double ou vides sont gratuits |

## Comment se compare-t-il aux autres outils ?

Mesuré le 5 décembre 2026 sur les mêmes 30 sites d'entreprises européennes (France, Allemagne, Norvège, Finlande, Pays-Bas, Belgique, Italie, Espagne), chaque outil avec ses réglages par défaut, à la même heure.

|  | Plainprobe | foxlabs/company-enrichment | haketa/impressum-legal-notice-extractor |
| --- | --- | --- | --- |
| Numéro d'entreprise ou TVA confirmé par une source officielle | 14 / 30 | 0 (non fourni) | 0 (recopié, non vérifié) |
| Lignes décrivant une autre entreprise | 0 | 5 / 30 | 2 / 30 |
| Lignes avec une raison sociale | 21 / 30 | 30 / 30 | 10 / 30 |
| Sites avec un e-mail public | 22 / 30 | non fourni | 11 / 30 |
| Prix pour 1 000 | 5,00 $ par entreprise enrichie, échecs gratuits | 1,00 $ par ligne | 2,50 $ par ligne |

Là où les autres font mieux : foxlabs/company-enrichment renvoie un nom pour chaque requête et ajoute des estimations d'effectifs, de chiffre d'affaires et de levées de fonds tirées d'un annuaire commercial, ce que Plainprobe ne fournit pas, et coûte moins cher par ligne ; mais sur cet échantillon, 5 requêtes sur 30 ont renvoyé une entreprise d'un autre domaine (par exemple alan.com devenu alan-agency.com). Plainprobe renvoie moins de raisons sociales, car il ne rapporte que ce que le site ou une source officielle indique.

## Quand l'utiliser, et quand ne pas l'utiliser ?

Utilisez-le pour vérifier l'entité légale d'un fournisseur à partir de son site (KYB) et les tâches similaires ; ne l'utilisez pas pour obtenir des estimations d'effectifs, de chiffre d'affaires ou de levées de fonds.

- Vérification de fournisseurs (KYB) à partir de leur site : entité légale, numéro d'entreprise, validité de la TVA, statut
- Enrichissement d'un CRM ou d'une liste de prospects : du domaine à la raison sociale, au pays, aux contacts et aux technologies en un seul appel
- Repérage des entreprises radiées, des numéros de TVA invalides et des LEI non renouvelés dans une liste de domaines
- Permettre à un agent IA de répondre à « qui est derrière ce site ? » avec des faits sourcés

### Quand ne pas l'utiliser

- Estimations d'effectifs, de chiffre d'affaires ou de levées de fonds (utilisez un fournisseur de données firmographiques)
- Salariés nommés ou décideurs
- Recherche dans un registre par nom (un numéro national ou un LEI fonctionne)
- Vérification en registre hors de France, de Norvège, de Finlande et de République tchèque (les autres pays de l'UE sont vérifiés par la TVA seulement)

## Combien ça coûte ?

0,005 $ par entreprise enrichie, payés au résultat sur la plateforme Apify, sans abonnement ; les sites où rien n'est trouvé ne sont pas facturés. Sur l'Apify Store, le prix s'affiche en dollars : $0.005 par entreprise enrichie.

| Événement | Quand | Prix |
| --- | --- | --- |
| `company-enriched` | Un site pour lequel une identité légale ou un contact professionnel public a été trouvé | **0,005 $** |

4,50 $, 4,00 $ et 3,50 $ les 1 000 sur les offres Apify Bronze, Silver et Gold. Les 25 premières entreprises enrichies de chaque compte sont gratuites jusqu'au 31 janvier 2027. Vitesse habituelle : 2 à 5 secondes par site.

## À quoi ressemblent l'entrée et la sortie ?

L'entrée est un petit objet JSON comme celui ci-dessous ; chaque résultat est un élément JSON dans le jeu de données de l'exécution.

### Entrée

```
{
  "websites": [
    "qonto.com",
    "supercell.com",
    "hetzner.com"
  ]
}
```

### Sortie (un élément par résultat, abrégé)

```
{
  "domain": "supercell.com",
  "status": "ok",
  "company": {
    "name": "Supercell",
    "legalName": "Supercell Oy",
    "legalNameSource": "official_registry",
    "country": "FI"
  },
  "identity": {
    "verification": "official_registry",
    "confidence": 95,
    "nameConsistent": true,
    "registry": {
      "nationalId": "2336509-6",
      "vatNumber": "FI23365096",
      "lei": "743700MSCHABJ4XW2532",
      "companyStatus": "active",
      "incorporationDate": "2010-07-16",
      "riskSignals": [
        {
          "code": "LEI_LAPSED"
        }
      ]
    }
  },
  "contacts": {
    "primaryEmail": "legal-requests@supercell.com"
  },
  "domainProfile": {
    "emailProvider": "Google Workspace",
    "dmarcPolicy": "quarantine"
  }
}
```

## Comment l'appeler depuis du code, un agent IA ou n8n ?

Appelez l'API Apify avec votre jeton, connectez un client MCP au serveur MCP d'Apify, ou importez le workflow n8n prêt à l'emploi.

**API** (renvoie directement les résultats) :

```
curl -X POST "https://api.apify.com/v2/acts/plainprobe~company-enrichment-by-domain/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"websites": ["qonto.com", "supercell.com", "hetzner.com"]}'
```

**Agents IA (MCP)** : connectez n'importe quel client MCP (Claude, Cursor, VS Code et d'autres) au serveur MCP d'Apify avec cet outil activé : `https://mcp.apify.com?tools=plainprobe/company-enrichment-by-domain`. Voir [For AI agents](https://plainprobe.github.io/for-ai-agents/) (en anglais).

**Sans code** : [workflow n8n prêt à importer](https://plainprobe.github.io/templates/n8n/company-enrichment-by-domain.json), ainsi que Make ou Zapier via leurs intégrations Apify (Run Actor, puis Get dataset items) : [mise en place en 3 étapes](https://plainprobe.github.io/integrations/) (en anglais).

## Questions fréquentes

**La raison sociale est-elle garantie ?**

Lorsque verification vaut official_registry ou eu_vat, le nom provient d'une source publique officielle, retrouvée grâce à un numéro que l'entreprise publie sur son propre site. Avec declared_only ou name_only, c'est ce que dit le site : regardez nameConsistent et evidence avant de vous y fier.

**Quels pays sont vérifiés dans un registre ?**

La France, la Norvège, la Finlande et la République tchèque par numéro d'entreprise, et tous les États membres de l'UE via VIES lorsque le site publie un numéro de TVA. Les numéros allemands, autrichiens, néerlandais, belges et britanniques sont contrôlés par leur format et renvoyés comme déclarés.

**Que se passe-t-il quand un site bloque les robots ?**

La ligne revient avec le statut blocked, gratuite, avec le profil du domaine (fournisseur de messagerie, âge du domaine). Les protections anti-robots ne sont jamais contournées.

**L'outil renvoie-t-il des données personnelles ?**

Seulement les coordonnées professionnelles que l'entreprise publie elle-même, comme un e-mail ou un téléphone de contact ; ni dirigeants ni salariés. La base légale est l'intérêt légitime au sens du RGPD ; vous êtes responsable de l'usage des résultats : respectez le droit d'opposition et proposez un lien de désinscription dans tout e-mail de prospection.

Guide : [Comment trouver l'entreprise derrière un site web (raison sociale, TVA)](https://plainprobe.github.io/fr/guides/trouver-entreprise-derriere-un-site/)

Outils associés : [Données d'entreprises françaises](https://plainprobe.github.io/fr/outils/enrichissement-entreprise-par-domaine/) pour interroger directement le registre français par SIREN ou par nom.

[Essayer sur Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)
