# beam-mg

Sandbox de conduite et de crash inspiré de BeamNG.drive, ancré à Madagascar.
Le cœur du jeu est la **physique soft-body** : les véhicules se déforment, se
cassent et perdent des pièces.

## Statut

**P0 — cadrage.** Le dépôt contient la vision, l'étude de faisabilité et le
squelette du projet Unity. Le projet Unity n'est pas encore initialisé.

## Documentation

- [`AGENTS.md`](AGENTS.md) — mémoire projet, conventions et règles pour les agents.
- [`docs/ETUDE.md`](docs/ETUDE.md) — concept BeamNG, faisabilité technique,
  stratégie d'import des maps.
- [`docs/CREDITS.md`](docs/CREDITS.md) — attributions et licences.
- [`docs/maps/test-map.md`](docs/maps/test-map.md) — spécification de la map de test.
- [`docs/adr/`](docs/adr/) — décisions d'architecture.

## Décisions verrouillées

| Sujet | Choix |
|---|---|
| Vision | Sandbox crash + freeroam à Madagascar |
| Plateformes | Desktop d'abord, mobile ensuite, web en démo (tertiaire) |
| Moteur | Unity 6 LTS + URP |
| Physique | Solveur soft-body custom (XPBD) en C# + Burst |
| Maps | OSM + DEM en base, partenariats avec les auteurs de mods malgaches |
| Véhicules | Modèles originaux ou licences explicites ; mods BeamNG bien notés = référence, pas d'import direct |

## Stack prévue

Unity 6 LTS · URP · Input System · Cinemachine · Splines · Addressables ·
Burst/Collections/Mathematics · Blender · OpenStreetMap + DEM ·
WebGPU/WebGL2 (démo web).

## Démarrage

Prérequis : Unity 6 LTS (via Unity Hub), Git, Git LFS.

```bash
git lfs install
# Ouvrir le dossier dans Unity Hub une fois le projet Unity initialisé
```

L'initialisation du projet Unity (Packages, ProjectSettings, scènes) reste à
faire ; voir la roadmap de `AGENTS.md`. Les assembly definitions de
`Assets/_Project/Code/` sont déjà en place.

## Structure

```
Assets/_Project/
├─ Art/         # modèles, textures, matériaux
├─ Audio/
├─ Code/
│  ├─ Simulation/   # solveur, physique — aucun using UnityEngine
│  ├─ Runtime/      # adaptateurs Unity
│  ├─ Gameplay/     # modes de jeu, scénarios, UI
│  ├─ Editor/       # outils
│  └─ Tests/
├─ Data/        # ScriptableObjects, JSON
├─ Scenes/
└─ Settings/    # URP, quality, input
```

## Licence

**À définir.** Aucun droit d'utilisation, de modification ou de redistribution
n'est accordé pour l'instant. Les assets tiers (OSM, DEM, packs) conservent
leurs licences respectives — voir [`docs/CREDITS.md`](docs/CREDITS.md).
