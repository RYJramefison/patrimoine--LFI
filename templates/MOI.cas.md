# Général

- Spécifier Dates:ajd
- Fin de simulation Dates:finSimulation

* Cas de $MOI
* Devise en Ar

# Possesseurs

- Personnes:$MOI 100%

# Trésoreries

- Trésoreries:$MOICompteCourant
- Trésoreries:$MOICompteEpargne

# Opérations

- `trainDeVie()`

- `Salaire`, le 31 janvier 2026,
  entrer 800_000Ar vers Trésoreries:$MOICompteCourant,
  jusqu'à DATE_MAX tous les fin du mois

- `Loyer`, le 5 février 2026,
  sortir 300_000Ar depuis Trésoreries:$MOICompteCourant,
  jusqu'à DATE_MAX tous les 5 du mois

- `Transfert`, le 10 février 2026,
  transférer 200_000Ar depuis Trésoreries:$MOICompteCourant
  vers Trésoreries:$MOICompteEpargne,
  jusqu'à DATE_MAX tous les 10 du mois

- `Maison`, le 1 janvier 2026,
  posséder maison, valant 120_000_000Ar
  obtenu le 1 janvier 2020
  s'appréciant annuellement de 5%

- `AchatMoto`, le 10 mars 2026,
  acheter Moto, valant 6_000_000Ar
  depuis Trésoreries:$MOICompteCourant
  se dépréciant annuellement de 10%

# Constructeurs d'opérations

## trainDeVie()

- `frais`, Dates:ajd, sortir 20_000Ar depuis Trésoreries:$MOICompteCourant, jusqu'à Dates:finSimulation tous les 1 du mois

# Suivi

- `objectif_ + Dates:ajd`,Dates:ajd objectif de 0Ar pour Trésoreries:$MOICompteCourant

- `ObjectifMaison`, le 31 décembre 2030,
  objectif de 200_000_000Ar pour Trésoreries:PatrimoineTotal

- `Correction`, le 1 janvier 2027,
  corriger 50_000Ar dans Trésoreries:$MOICompteCourant
