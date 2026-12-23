Source: https://plainprobe.github.io/fr/guides/valider-numero-siren-siret/

Par [Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

[English version](https://plainprobe.github.io/guides/validate-siren-siret-number/)

# Comment valider un numéro SIREN ou SIRET (clé de Luhn, avec code)

Un SIREN est valide s'il compte 9 chiffres et respecte la clé de Luhn ; un SIRET s'il compte 14 chiffres, commence par un SIREN valide et respecte la clé de Luhn sur ses 14 chiffres. La Poste (SIREN 356000000) fait exception : beaucoup de ses SIRET ne respectent pas la clé de Luhn. Une clé valide ne détecte que les fautes de frappe : pour savoir si l'entreprise existe et est active, consultez le registre officiel.

## La clé de Luhn en 4 étapes

1. Lisez les chiffres de droite à gauche.
2. Doublez un chiffre sur deux (le 2e, le 4e, le 6e en partant de la droite).
3. Quand un chiffre doublé dépasse 9, retirez-lui 9.
4. Additionnez tous les chiffres : le numéro est valide si le total est un multiple de 10.

Exemple avec 552032534 (Danone) : le total vaut 30, le numéro est donc valide. Remplacez le dernier chiffre par 5 et le total passe à 31 : numéro invalide.

## Une fonction Python testée

```
def luhn_ok(number: str) -> bool:
    total = 0
    for i, ch in enumerate(reversed(number)):
        d = int(ch) * (2 if i % 2 else 1)
        total += d - 9 if d > 9 else d
    return total % 10 == 0

def valid_siren(s: str) -> bool:
    s = s.replace(" ", "")
    return len(s) == 9 and s.isdigit() and luhn_ok(s)

def valid_siret(s: str) -> bool:
    s = s.replace(" ", "")
    if len(s) != 14 or not s.isdigit():
        return False
    if s.startswith("356000000"):  # La Poste exception
        return True
    return luhn_ok(s)
```

Testée le 4 décembre 2026 avec des numéros réels : 552032534 et 855200887 (SIREN), 55203253400703 et 85520088700039 (SIRET du siège de Danone et de Michelin), 35600000000048 (siège de La Poste) sont tous acceptés ; 552032535 est refusé.

## D'un numéro valide à une entreprise réelle

La clé ne dit rien de l'existence ni du statut de l'entreprise. L'API publique gratuite *Recherche d'entreprises* (recherche-entreprises.api.gouv.fr, sans clé, environ 7 requêtes par seconde) renvoie la raison sociale, le statut, le code d'activité et le siège pour un SIREN ou un SIRET. Notre guide [Comment vérifier une entreprise française par son SIREN ou son SIRET](https://plainprobe.github.io/fr/guides/verifier-entreprise-siren-siret/) présente les sources officielles, le numéro de TVA et les annonces de procédures collectives.

## Vérifier une liste entière

[Plainprobe Données d'entreprises françaises](https://plainprobe.github.io/fr/outils/enrichissement-entreprise-par-domaine/) valide chaque SIREN et chaque SIRET avant la recherche (les numéros invalides reviennent avec le code d'erreur gratuit `INVALID_INPUT`), puis renvoie une fiche propre par entreprise à partir des données ouvertes officielles, pour 0,005 $ par fiche, avec en option la vérification de la TVA via VIES et du BODACC.

## Questions fréquentes

**Comment vérifier qu'un numéro SIREN est valide ?**

Il doit compter 9 chiffres et respecter la clé de Luhn : en partant de la droite, doublez un chiffre sur deux, retirez 9 aux résultats supérieurs à 9, additionnez le tout ; le total doit être un multiple de 10. 552032534 (Danone) est valide ; 552032535 ne l'est pas.

**Comment vérifier un numéro SIRET ?**

Il doit compter 14 chiffres, commencer par un SIREN valide et respecter la clé de Luhn sur ses 14 chiffres. Le SIRET du siège de Danone, 55203253400703, est valide.

**Pourquoi un SIRET de La Poste échoue-t-il au contrôle de Luhn ?**

La Poste (SIREN 356000000) compte plus d'établissements que les clés de Luhn ne le permettent : beaucoup de ses SIRET ne respectent donc pas la clé. Acceptez les SIRET qui commencent par 356000000 sans appliquer le contrôle de Luhn.

**Une clé valide signifie-t-elle que l'entreprise existe ?**

Non. La clé ne détecte que les fautes de frappe. Pour savoir si l'entreprise existe et si elle est active, consultez le registre officiel (API gratuite Recherche d'entreprises).

## Outil associé

- [Données d'entreprises françaises par SIREN, SIRET ou nom](https://plainprobe.github.io/fr/outils/enrichissement-entreprise-par-domaine/)

## Autres guides en français

- [Comment vérifier une entreprise française par son SIREN ou son SIRET](https://plainprobe.github.io/fr/guides/verifier-entreprise-siren-siret/)
- [Comment trouver l'entreprise derrière un site web (raison sociale, TVA)](https://plainprobe.github.io/fr/guides/trouver-entreprise-derriere-un-site/)
