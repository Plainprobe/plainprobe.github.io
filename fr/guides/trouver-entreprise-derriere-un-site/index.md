Source: https://plainprobe.github.io/fr/guides/trouver-entreprise-derriere-un-site/

[Par Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

[English version](https://plainprobe.github.io/guides/find-company-behind-a-website/)

# Comment trouver l'entreprise derrière un site web (raison sociale, TVA)

Pour trouver l'entreprise derrière un site web, ouvrez ses mentions légales (en France ; Impressum en Allemagne et en Autriche, aviso legal en Espagne, note legali en Italie ; dans les autres pays, le pied de page, les conditions générales et la politique de confidentialité), relevez la raison sociale et le numéro d'entreprise ou de TVA qui y figurent, puis confirmez ce numéro auprès d'une source officielle : le registre national des entreprises, le service européen VIES pour un numéro de TVA et GLEIF pour un LEI. Comparez le nom officiel à la marque, car ils diffèrent souvent : sumeria.eu est exploité par LYDIA SOLUTIONS. Sur 30 sites d'entreprises européennes testés le 5 décembre 2026, cette méthode a confirmé l'entité juridique de 14 d'entre eux auprès d'une source officielle ; 4 ont refusé les visites automatisées.

## Étape par étape

1. **Ouvrir les mentions légales** : Cherchez un lien intitulé mentions légales, Impressum, imprint, legal notice, aviso legal ou note legali, généralement en pied de page. S'il n'y en a pas, lisez le pied de page, les conditions générales de vente et la politique de confidentialité.
2. **Relever les identifiants** : Notez la raison sociale exacte, la forme juridique et tous les numéros : numéro d'entreprise (SIREN, HRB, Companies House, org.nr, Y-tunnus, KvK), numéro de TVA et LEI.
3. **Contrôler le format** : Vérifiez la longueur et la clé de contrôle de chaque numéro avant toute recherche : cela détecte les fautes de frappe et les numéros qui ne sont pas des numéros d'entreprise.
4. **Confirmer auprès d'une source officielle** : Recherchez le numéro d'entreprise dans le registre national, le numéro de TVA dans VIES et le LEI dans GLEIF. Lisez le statut : active, en liquidation ou radiée.
5. **Comparer le nom et la marque** : Vérifiez que le nom officiel correspond bien à l'entité avec laquelle vous pensez traiter. Si le site nomme une autre entreprise que la marque, cherchez à comprendre pourquoi avant de signer ou de payer.

## Où trouver les mentions légales, pays par pays

Dans toute l'Union européenne, la directive sur le commerce électronique (2000/31/CE, article 5) impose à un prestataire de services en ligne de publier son nom, son adresse géographique, son adresse e-mail, le registre du commerce où il est inscrit avec son numéro d'immatriculation, et son numéro de TVA. Chaque pays nomme cette page différemment :

| Pays | Où chercher | Ce qu'on y trouve en général |
| --- | --- | --- |
| France | *Mentions légales* (obligatoires en vertu de la LCEN), souvent `/mentions-legales` | Raison sociale, forme juridique, capital social, ville du RCS et SIREN, numéro de TVA |
| Allemagne, Autriche | *Impressum* (§ 5 DDG en Allemagne, ECG en Autriche), souvent `/impressum` | Nom et forme juridique, tribunal d'enregistrement et numéro HRB/HRA (FN en Autriche), USt-IdNr (UID en Autriche) |
| Royaume-Uni | Pied de page, page *Legal* ou conditions générales (règles de publicité des sociétés) | Nom enregistré, numéro de société, siège social, lieu d'immatriculation |
| Espagne | *Aviso legal* (loi LSSI) | Razón social, CIF/NIF, inscription au Registro Mercantil |
| Italie | *Note legali* et pied de page | Ragione sociale et partita IVA, généralement dans le pied de page de chaque page |
| Pays-Bas, Belgique | Pied de page, *colofon*, conditions générales ou page de confidentialité | Numéro KvK et numéro de BTW ; numéro d'entreprise belge (KBO/BCE) |
| Pays nordiques | Pas de page fixe : pied de page, politique de confidentialité, conditions générales, pages de la boutique en ligne | Org.nr (Norvège), Y-tunnus (Finlande), numéro MVA ou de TVA |

Deux autres endroits sont utiles partout : la **politique de confidentialité**, qui doit nommer le responsable du traitement en vertu de l'article 13 du RGPD, et le **balisage Organization** (JSON-LD) dans le code source de la page, qui contient parfois `legalName`, `vatID` ou `taxID`. Le numéro ne figure pas toujours sur le site principal : le numéro d'entreprise finlandais de Supercell apparaît sur `store.supercell.com`, et non sur sa page de documents juridiques.

## Quels identifiants chercher

| Identifiant | Pays | Format | Exemple réel (5 décembre 2026) |
| --- | --- | --- | --- |
| SIREN (SIRET, RCS) | France | 9 chiffres avec une clé de Luhn ; SIRET = SIREN + 5 chiffres | Qonto : 819489626 |
| Handelsregister | Allemagne | Tribunal + HRB ou HRA + numéro | Hetzner Online GmbH : HRB 6089 |
| USt-IdNr | Allemagne | `DE` + 9 chiffres | Hetzner : DE812871812 |
| Firmenbuchnummer, UID | Autriche | FN + chiffres + lettre ; `ATU` + 8 chiffres |  |
| Numéro Companies House | Royaume-Uni | 8 caractères (chiffres, ou 2 lettres + 6 chiffres) |  |
| Organisasjonsnummer | Norvège | 9 chiffres, modulo 11 ; forme TVA `NO` + numéro + `MVA` | Vipps MobilePay : 918713867 |
| Y-tunnus (Business ID) | Finlande | 7 chiffres, trait d'union, clé de contrôle ; TVA `FI` + 8 chiffres | Supercell Oy : 2336509-6, TVA FI23365096 |
| Numéro KvK, BTW | Pays-Bas | 8 chiffres ; TVA `NL` + 9 chiffres + `B` + 2 chiffres | Adyen : NL817154243B01 |
| Numéro d'entreprise | Belgique | 10 chiffres ; le numéro de TVA est `BE` + les mêmes chiffres |  |
| Partita IVA, CIF/NIF | Italie, Espagne | 11 chiffres ; 9 caractères commençant ou finissant par une lettre |  |
| IČO | République tchèque | 8 chiffres ; TVA (DIČ) `CZ` + l'IČO pour les sociétés | Apify Technologies s.r.o. : 04788290 |
| Code d'enregistrement | Estonie | 8 chiffres |  |
| LEI | Monde entier | 20 caractères (ISO 17442) | Supercell Oy : 743700MSCHABJ4XW2532 |

Contrôlez la longueur et la clé avant toute recherche. Des mentions légales contiennent bien d'autres numéros (téléphone, capital social, codes postaux), et un nombre quelconque à 9 chiffres n'est un SIREN que si sa clé de Luhn est juste et que le registre le connaît. Pour aller plus loin sur les formats : [valider un numéro SIREN ou SIRET](https://plainprobe.github.io/fr/guides/valider-numero-siren-siret/) et [valider un numéro de TVA européen](https://plainprobe.github.io/guides/validate-eu-vat-number/) (en anglais). Où trouver le numéro de TVA sur un site et comment le vérifier : [How to find a company's VAT number from its website](https://plainprobe.github.io/guides/find-company-vat-number-from-website/) (en anglais).

## Vérifier les identifiants auprès de sources officielles

1. **Registre national** : en France, l'Annuaire des Entreprises ou l'API gratuite Recherche d'entreprises ; en Norvège, le Brønnøysund Register Centre ; en Finlande, les données ouvertes PRH / YTJ ; en République tchèque, le registre ARES ; en Estonie, l'e-Business Register ; au Royaume-Uni, Companies House ; en Allemagne, le portail commun des registres handelsregister.de ; aux Pays-Bas, la KvK. Relevez la raison sociale exacte, le statut, la date de création et l'adresse du siège.
2. **VIES** (Union européenne) pour un numéro de TVA : valide ou non pour les échanges intracommunautaires. Certains pays renvoient aussi le nom et l'adresse ; pour le numéro DE812871812 de Hetzner, VIES a répondu *valide* sans nom, comme pour tous les numéros allemands. VIES est parfois indisponible : lors de notre test, il n'a pas répondu pour 3 sites sur 30 ; réessayez donc avant de conclure.
3. **GLEIF** pour un LEI : la fiche renvoie au registre national et indique l'état du renouvellement. Le LEI de Supercell Oy n'avait pas été renouvelé (date de renouvellement prévue : 28 juillet 2026), un petit signal utile à connaître dans un dossier KYB.

Un numéro confirmé par une source officielle établit l'identité juridique ; un nom lu sur une page, non. Présentation de chaque registre : [How to verify a European company](https://plainprobe.github.io/guides/verify-european-company/) (en anglais) ; détails sur le LEI : [LEI lookup](https://plainprobe.github.io/guides/lei-code-lookup/) (en anglais).

## Les pièges rencontrés sur 30 vrais sites d'entreprises

Nous avons appliqué la méthode à 30 sites d'entreprises européennes (France, Allemagne, Norvège, Finlande, Pays-Bas, Belgique, Italie, Espagne) le 5 décembre 2026. Voici ce qui a posé problème, et comment y remédier :

- **La marque n'est pas la raison sociale.** sumeria.eu est exploité par **LYDIA SOLUTIONS** (SIREN 534479589), backmarket.fr par JUNG S.A.S, bring.no par POSTEN BRING AS, vipps.no par VIPPS MOBILEPAY AS. Rapprochez sur le numéro, et signalez les cas où le nom officiel ne ressemble pas à la marque, comme pour sumeria.eu.
- **La page nomme une autre entreprise.** La raison sociale lue sur n26.com était Upvest Securities GmbH, qui ne correspond pas à la marque. Les sites de groupes et de partenaires citent souvent plusieurs entités (l'exploitant, une maison mère, un partenaire de paiement ou d'investissement) : retenez celle dont le nom correspond à la marque et mettez les autres de côté, plutôt que de prendre le premier nom de la page.
- **Aucun numéro.** Sur les 26 sites lisibles, 5 ne publiaient aucune identité juridique que nous ayons pu trouver (celonis.com, finn.no, wolt.com, showpad.com, odoo.com) et 6 seulement une raison sociale sans numéro. Pour ceux-là, cherchez le nom exact dans le registre et confirmez avec l'adresse.
- **Les sites qui refusent les robots.** malt.fr, bol.com et glovoapp.com ont répondu par une protection anti-robots, et personio.de par une erreur HTTP 429 (trop de requêtes). Lisez-les à la main dans un navigateur ; ne cherchez pas à contourner la protection.
- **Les outils d'annuaire qui se trompent de domaine.** Un outil qui cherche les entreprises dans un annuaire commercial a renvoyé une autre entreprise pour 5 des 30 domaines : alan.com est devenu alan-agency.com, malt.fr axhotelsmalta.com, bring.no getbring.com, otto.de otto-js.com et bol.com bolstr.com. Vérifiez toujours que le domaine de la réponse est bien celui que vous avez demandé.

## En un seul appel : l'exemple de supercell.com

[Plainprobe Enrichissement d'entreprise par domaine](https://plainprobe.github.io/fr/outils/enrichissement-entreprise-par-domaine/) applique les étapes ci-dessus à chaque site : il lit la page d'accueil et les pages mentions légales, contact et « à propos » (10 pages par site par défaut, dans le respect du robots.txt), valide chaque identifiant trouvé, le vérifie dans les registres de France, de Norvège, de Finlande et de République tchèque, dans le service européen VIES et dans GLEIF, puis indique son degré de certitude. Entrée :

```
{"websites": ["supercell.com"]}
```

Résultat réel du 5 décembre 2026, abrégé :

```
{
  "domain": "supercell.com",
  "status": "ok",
  "company": {"name": "Supercell", "legalName": "Supercell Oy", "legalNameSource": "official_registry", "country": "FI"},
  "identity": {
    "verification": "official_registry",
    "confidence": 95,
    "nameConsistent": true,
    "identifiers": [{"type": "FI_YTUNNUS", "value": "2336509-6", "foundOn": "https://store.supercell.com/"}],
    "registry": {
      "legalName": "Supercell Oy",
      "nationalId": "2336509-6",
      "vatNumber": "FI23365096",
      "lei": "743700MSCHABJ4XW2532",
      "companyStatus": "active",
      "incorporationDate": "2010-07-16",
      "registeredAddress": {"street": "Jätkäsaarenlaituri 1", "postalCode": "00180", "city": "HELSINKI", "country": "FI"},
      "riskSignals": [{"code": "LEI_LAPSED", "detail": "LEI 743700MSCHABJ4XW2532 was not renewed (next renewal date 2026-07-28)"}],
      "source": {"name": "Finnish Patent and Registration Office (PRH), YTJ open data", "licence": "CC BY 4.0"}
    },
    "evidence": ["FI-YTUNNUS 2336509-6 published on the website and found in the official registry"]
  },
  "contacts": {"primaryEmail": "legal-requests@supercell.com"},
  "domainProfile": {"emailProvider": "Google Workspace", "dmarcPolicy": "quarantine"}
}
```

Le numéro d'entreprise finlandais (Business ID) a été trouvé sur le sous-domaine de la boutique en ligne, confirmé dans le registre finlandais (statut, date de création, adresse, numéro de TVA) et relié à GLEIF, qui a signalé le LEI non renouvelé ; l'ensemble du site a été traité en 1,6 seconde. Sur le test de 30 sites, 14 identités juridiques ont été confirmées par une source officielle et aucune ligne n'a été rattachée au domaine d'une autre entreprise ; les 4 sites bloqués ou injoignables ont été signalés comme tels et non facturés. Le prix est de 0,005 $ par entreprise enrichie, et les sites où rien n'est trouvé sont gratuits. Si vous avez déjà le numéro de l'entreprise, mettez-le dans le champ **Company IDs (optional registry lookup)** (par exemple `FR:552100554`, SIREN ou SIRET) : le même Actor interroge directement le registre.

Exemples détaillés sur les mêmes 30 sites (en anglais) : [vérifier l'entité juridique d'une liste de fournisseurs](https://plainprobe.github.io/use-cases/verify-supplier-legal-entity-from-website/) et [enrichir une liste de domaines avec la raison sociale, la TVA et les contacts](https://plainprobe.github.io/use-cases/enrich-company-domains-with-legal-name-and-vat/).

## Données personnelles

Les mentions légales identifient des entreprises, mais elles peuvent aussi nommer des personnes (un directeur de la publication, un entrepreneur individuel). Limitez-vous à ce dont vous avez besoin : l'entité juridique et les coordonnées professionnelles publiées par l'entreprise. Si vous conservez des coordonnées, votre base légale est généralement l'intérêt légitime au sens du RGPD ; documentez-la, respectez le droit d'opposition et proposez un lien de désinscription dans tout e-mail de prospection. Enrichissement d'entreprise par domaine ne renvoie que des coordonnées professionnelles et aucun nom de dirigeant ; vous restez responsable de l'usage que vous faites des résultats.

## Questions fréquentes

**Comment savoir quelle entreprise se cache derrière un site web ?**

Ouvrez les mentions légales (Impressum, imprint, aviso legal, note legali) ou, à défaut, le pied de page, les conditions générales de vente et la politique de confidentialité, qui doit nommer le responsable du traitement en vertu du RGPD. Relevez la raison sociale et le numéro d'entreprise ou de TVA, puis confirmez ce numéro dans le registre officiel des entreprises du pays, dans VIES pour un numéro de TVA et dans GLEIF pour un LEI.

**Le WHOIS du nom de domaine suffit-il ?**

Non. Depuis le RGPD, le nom du titulaire est masqué dans la plupart des réponses WHOIS et RDAP, et le titulaire peut être une agence ou une société du groupe. La fiche du domaine donne des dates et le bureau d'enregistrement ; l'identité juridique vient des mentions légales et d'un registre officiel.

**Pourquoi la raison sociale diffère-t-elle de la marque ?**

Les marques sont des noms commerciaux ; l'entité juridique peut porter un autre nom. Lors de notre test du 5 décembre 2026, sumeria.eu était exploité par LYDIA SOLUTIONS, backmarket.fr par JUNG S.A.S et bring.no par POSTEN BRING AS. Rapprochez sur le numéro d'entreprise, pas sur le nom.

**Comment vérifier qu'un numéro de TVA européen est valide ?**

Utilisez VIES, le service gratuit de la Commission européenne. Il indique si le numéro est enregistré pour les échanges intracommunautaires ; certains États membres renvoient aussi le nom et l'adresse enregistrés, d'autres (l'Allemagne, par exemple) seulement valide ou invalide. Les numéros de TVA britanniques (GB) et norvégiens ne figurent pas dans VIES.

**Que faire si le site bloque les visiteurs automatisés ?**

Ouvrez-le dans un navigateur ordinaire et lisez les mentions légales à la main. Lors de notre test, 4 sites d'entreprises sur 30 ont refusé les visites automatisées (protection anti-robots ou HTTP 429) ; un outil responsable les signale comme bloqués au lieu de contourner la protection.

## Outil associé

- [Enrichissement d'entreprise par domaine : entité légale vérifiée, TVA et contacts](https://plainprobe.github.io/fr/outils/enrichissement-entreprise-par-domaine/)

## Autres guides en français

- [Comment vérifier une entreprise française par son SIREN ou son SIRET](https://plainprobe.github.io/fr/guides/verifier-entreprise-siren-siret/)
- [Comment valider un numéro SIREN ou SIRET (clé de Luhn, avec code)](https://plainprobe.github.io/fr/guides/valider-numero-siren-siret/)
