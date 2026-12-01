# HANDOFF — secure-file-sharing

Dernière mise à jour : 01/12/2026.

## Où on en est

- `stg` = la branche de production + `AGENTS.md` + le scan de sécurité commun (déploiement du kit du 01/12/2026, accord du
  propriétaire « Oui, déploie partout ») : `.github/workflows/security.yml` (kit `ApollonASM8977/security-kit`) et `.github/dependabot.yml` (pip `/`, actions `/` ; PR mensuelles vers `stg`).
  Rien ne se déploie depuis `stg`.
- Rapport de sécurité : `docs/agent/SECURITY_REPORT.md` (dépôt public : compteurs seulement).

## Suite

- Le passage du lundi, Dependabot et CodeQL ne travaillent que sur la branche par défaut : ils verront `stg` après une fusion
  vers la branche de production, à faire avec l'accord du propriétaire.
- Corrigé le 01/12/2026 (accord « Oui, corrige ») : décompression des dossiers reçus avec le filtre `data` (une archive piégée ne peut plus écrire hors du dossier : prouvé avant/après) et nom des fichiers reçus nettoyé par `secure_filename`. Python 3.11.4+ requis.
- À décider par le propriétaire : un appareil du réseau peut remplacer un fichier `.pem` de `keys/` (substitution de clé publique) ; proposition : refuser d'écraser une clé déjà connue.
