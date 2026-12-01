![Partage d'argent instantané](docs/banner.svg)

# Partage d'argent instantané : prototype CashLink

[English](README.md) / Français / [Español](README.es.md)

Envoyer de l'argent à n'importe qui, sur n'importe quel appareil : la personne destinataire reçoit un **lien et un code court**, choisit **des espèces à un point de retrait** ou **un portefeuille**, puis récupère les fonds. Aucun compte destinataire, aucune connexion, aucune application à installer.

## Le minimum légal, dit clairement

« Aucune vérification d'identité, nulle part, jamais » ne peut pas être construit : le droit contre le blanchiment d'argent (CANAFE au Canada, FinCEN aux États-Unis, équivalents ailleurs) oblige l'opérateur à identifier les personnes expéditrices, et les points de retrait en espèces à vérifier la pièce d'identité de la personne destinataire par rapport au transfert. Tout service qui promet zéro pièce d'identité est soit illégal, soit ne déplace pas réellement d'argent.

Ce qui **peut** être construit, et ce que ce prototype construit, est la forme légale la plus légère :

- **Côté destinataire :** lien et code seulement. Le seul moment d'identité se produit au paiement : pièce présentée une fois au point de retrait, ou vérification propre au fournisseur du portefeuille. Aucun compte n'est jamais créé pour la personne destinataire.
- **Côté expéditeur, envoi invité :** aucun compte, aucun mot de passe, aucune connexion non plus. L'opérateur vérifie l'identité de la personne expéditrice à chaque envoi (une référence de vérification, jamais les données brutes de la pièce) et contrôle les deux parties. L'absence de connexion est le choix de produit; la vérification d'identité est la loi dans chaque corridor : voir [LEGAL.md](LEGAL.md).
- **Plafond par transfert inférieur à 1 000 CAD**, appliqué dans le code comme limite de produit contre la fraude et le risque. L'identité de la personne expéditrice est vérifiée à chaque montant, donc le plafond n'est jamais un dispositif d'évitement de seuil; fractionner un envoi pour contourner un plafond ou un contrôle constitue du fractionnement, et le noyau refuse par conception les envois au-dessus du plafond.
- **Une seule réclamation.** Les codes sont stockés hachés et montrés une fois à la création. Les transferts expirent après 72 heures.

## Comment « instantané » fonctionne réellement

Instantané n'est pas un slogan : ce sont trois mécanismes, et la conception porte les trois.

1. **Fonds de paiement préfinancés.** L'opérateur garde des fonds prépositionnés auprès du réseau de paiement. Quand un transfert est libéré, le côté paiement paie immédiatement à partir de ces fonds au lieu d'attendre le règlement de l'argent de la personne expéditrice. C'est ainsi que tout service instantané fonctionne réellement : la vitesse s'achète avec des fonds prépositionnés.
2. **Paiement expéditeur instantané.** La personne expéditrice paie par carte (autorisée en quelques secondes) ou par paiement bancaire instantané quand il est disponible. Des rails de paiement lents font des transferts lents : la page d'envoi propose d'abord les rails instantanés.
3. **Contrôle automatisé en quelques secondes.** La référence de vérification d'identité, les contrôles de sanctions et de fraude s'exécutent automatiquement à la libération. Un transfert propre est libéré aussitôt; seul un résultat de contrôle positif attend un examen humain.

**Résultat, par méthode de paiement (cibles de conception, présentées comme des cibles) :**
- **Portefeuille :** utilisable dès la réclamation terminée, en quelques secondes.
- **Retrait en espèces :** payable au point de retrait dans les minutes qui suivent l'envoi; la personne destinataire entre avec le code et sa pièce d'identité et ressort avec les espèces.

**Où l'instantané ralentit honnêtement :** la vérification d'identité unique d'une première personne expéditrice (quelques minutes, une fois), un résultat de contrôle qui exige un examen humain, et un point de retrait fermé pour la nuit. Rien de tout cela n'est caché à la personne expéditrice : la page d'envoi montre la disponibilité attendue avant le paiement.

## Ce que contient le prototype

- `cashlink/core.py` : la machine à états du transfert (créé, réclamable, réclamé / expiré / annulé), l'application du plafond, les codes de réclamation hachés, le stockage en fichier JSON
- `cashlink/__main__.py` : démonstration en ligne de commande du parcours complet
- `tests/` : refus au-dessus du plafond, refus de mauvais code, refus de double réclamation, code jamais stocké en clair, parcours de réclamation complet

```bash
python -m cashlink create --sender "Sender" --recipient "Receiver" \
    --amount 250 --method cash_pickup --sender-id-ref IDV-001
python -m cashlink claim --id CL-XXXXXXXX --code XXXXXXXXXX \
    --payout-ref "Pickup point 4421, ID shown"
python -m pytest tests/ -q   # 5 passed
```

## Statut et décision ouverte

Prototype local seulement : **aucun argent réel ne circule et aucun fournisseur n'est connecté.** La décision de route reste ouverte, exactement comme consignée : **réseau partenaire** (réseaux de retrait sous licence existants, lancement le plus rapide) contre **licence propre d'entreprise de services monétaires et carte prépayée propre** (plus de contrôle, beaucoup plus lourd). Rien ne se lance tant que cette décision n'est pas prise et qu'une route sous licence ne porte pas les transferts.

Partie du chantier paiements d'OVIA.

Sous licence Apache License 2.0.
