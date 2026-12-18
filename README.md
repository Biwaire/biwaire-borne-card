# Biwaire Borne Card

Une carte Home Assistant pour piloter sa borne de recharge : puissance, démarrage, modes, planning, statistiques et une ou plusieurs voitures. Un bouton en haut à droite ouvre la carte en plein écran.

![Aperçu](images/apercu.jpg)

## Installation

**Home Assistant 2026.11 ou plus récent** : Paramètres → Marketplace → Ajouter depuis un lien → `https://github.com/Biwaire/biwaire-borne-card`.

**Home Assistant 2026.10 ou plus ancien** : HACS → Dépôts personnalisés → même lien (type *Dashboard*) → Télécharger.

🔄 Après la mise à jour, vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant.

## Utilisation

```yaml
type: custom:biwaire-borne-card
```

Tout se choisit dans l’éditeur visuel, y compris la photo de fond et celles des voitures : aucune entité n'est imposée et un champ vide masque l'élément. Sans borne choisie, la carte affiche une démonstration.

```yaml
borne:
  switch: switch.xxx_start_charging
  power: number.xxx_max_charging_power
  status: sensor.xxx_charging_state
  mode: select.xxx_control_mode
  energy: sensor.xxx_energy
  price: 0.2
car1:
  name: Ma voiture
  image: /local/ma-voiture.png
  soc: sensor.xxx_battery
```

Le bouton de démarrage demande une confirmation. La carte affiche et commande : la recharge intelligente elle-même reste gérée par ta borne ou tes automatisations.

## Licence

[CC BY-NC-SA 4.0](LICENSE) : partage et modification autorisés, sans usage commercial, en citant l'auteur et sous la même licence.

## Assistance

Le support est donné uniquement pour la version officielle, non modifiée, de ce dépôt.
