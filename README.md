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

## 📅 Planning de recharge (package)

La carte affiche et règle le planning, mais ce sont des **automatisations** qui lancent vraiment la charge. Le fichier [`packages/biwaire_borne_planning.yaml`](packages/biwaire_borne_planning.yaml) les crée pour toi.

**Ce que le package ajoute**
- 1 interrupteur : `input_boolean.borne_planning`
- 4 heures : début et fin de 2 créneaux (`input_datetime.borne_planning_*`)
- 2 automatisations : début de charge et fin de charge

**Installation**
1. Copie `biwaire_borne_planning.yaml` dans `/config/packages/`.
2. Vérifie dans `configuration.yaml` :
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. Ouvre le fichier et remplace `switch.xxx_demarrer_la_recharge` et `select.xxx_mode_de_controle` par les entités de ta borne (le `select` est facultatif).
4. Redémarre Home Assistant.
5. Dans la carte, section **Planning**, choisis `input_boolean.borne_planning` et les 4 heures.

> 💡 Les options `manual` et `smart` dépendent de ta borne. Adapte-les au texte exact de ton `select`, ou supprime ces blocs si ta borne n'a qu'un interrupteur.

Sans ce package, la carte fonctionne quand même (intensité, démarrage, arrêt, page Énergie) ; seul le planning n'a alors aucun effet.

## Licence

[Licence d'utilisation personnelle](LICENSE) : tu peux installer la carte et la modifier pour ton propre usage. Elle ne peut pas être republiée ni redistribuée, modifiée ou non, ni vendue. Pour la partager, renvoie vers ce dépôt.

## Assistance

Le support est donné uniquement pour la version officielle, non modifiée, de ce dépôt.

## 💬 Communauté

Une question, une idée, besoin d'aide ? Rejoins le groupe Facebook **Cartes Home Assistant et entraide Biwaire & Tazzdel** : https://www.facebook.com/share/g/1CZotd3ZxV/
