# Tazzdel-Biwaire Centrale Card

Deux vues animées de **tazzdel** dans une carte Home Assistant : le **Tableau de bord** énergétique et la **Centrale Hydro**.

Touche ou clique la flèche sur le côté pour changer de vue ; sur smartphone et tablette, tu peux aussi glisser le doigt. La carte retient la dernière page choisie sur chaque appareil (changer « Vue affichée en premier » reprend le dessus).

La carte détecte toute seule les batteries **Izypower / Isypower** ou **Zendure**, ainsi que le compteur réseau, le solaire, la voiture et le ballon.

## Installation

**Home Assistant 2026.11 ou plus récent** : Paramètres → Marketplace → Ajouter depuis un lien → `https://github.com/Biwaire/Tazzdel-Biwaire-centrale-card`.

**Home Assistant 2026.10 ou plus ancien** : HACS → Dépôts personnalisés → même lien (type *Dashboard*) → Télécharger.

🔄 Après la mise à jour, vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant.

## Utilisation

```yaml
type: custom:tazzdel-biwaire-centrale-card
```

Tout se règle dans l'éditeur visuel. Remplis seulement ce qui est mal détecté.

```yaml
first_view: tableau          # ou centrale
show_dashboard: true
show_hydro: true
grid: sensor.xxx_total_active_power        # + = achat
solar: sensor.xxx_output_power
batteries:
  - name: Batterie 1
    level: sensor.xxx_pile_average
    power: -sensor.xxx_bat_in_out          # + = décharge
```

## Crédits

Création : **tazzdel** · Intégration en carte : **Biwaire**

## Licence

[CC BY-NC-SA 4.0](LICENSE) : partage et modification autorisés, sans usage commercial, en citant les auteurs et sous la même licence.

## Assistance

Le support est donné uniquement pour la version officielle, non modifiée, de ce dépôt.
