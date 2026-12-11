# Un poste de développement avec agents de code dans une machine Linux

> **Expérimental, non validé sur un vrai téléphone arm64.** Ce guide décrit comment faire tourner, dans une
> **machine Linux** Pocketdock, une application web de développement écrite en Python qui pilote des agents de code
> (CLI Claude Code ou GitHub Copilot) sur des dépôts git. Exemple de référence : Codev Studio (serveur FastAPI sur
> `127.0.0.1:9050`).

## Machine Linux, pas moteur Docker

| | Moteur Docker | Machine Linux |
|---|---|---|
| Technique | VM Alpine exécutée par QEMU | rootfs exécuté par proot |
| Processeur | émulé (pas de KVM sans root) | celui du téléphone |
| Réseau | ports redirigés vers `127.0.0.1` | celui d'Android |

Un serveur Python, git, Node.js et les tests d'un projet sont trop lents sur un processeur émulé (voir
[Performances](../../README.md#performances)). Dans une machine Linux, ils tournent sur le vrai processeur ; seuls les
appels système passent par proot. Et un serveur qui écoute sur `127.0.0.1` s'ouvre directement dans le navigateur
du téléphone.

## Prérequis

- Téléphone **arm64**, Android 8 ou plus, **6 Go de RAM** ou plus conseillés.
- Quelques Go libres : Ubuntu, dépendances Python et Node, dépôts de travail.

## Installation (Ubuntu 24.04)

1. Onglet **Machines** → **+** → **Ubuntu 24.04 LTS**, puis ouvrir son terminal.
2. Paquets :

   ```bash
   apt update && apt install -y python3 python3-venv python3-pip git nodejs npm curl ca-certificates
   ```

3. Travailler dans le dossier de la machine (`~/code/…`), **pas** sur `/mnt/sdcard` : le stockage partagé
   d'Android est lent et ne garde pas les droits Unix (bit d'exécution des scripts, git).
4. Installer l'application selon sa propre documentation (environnement virtuel Python, dépendances, CLI des
   agents par `npm install -g`), puis la lancer **au premier plan** dans le terminal :

   ```bash
   .venv/bin/python -m uvicorn <module>:app --host 127.0.0.1 --port 9050
   ```

5. Ouvrir `http://127.0.0.1:9050` dans le navigateur du téléphone.

## Garder les runs en vie

- Réglages Pocketdock : activer le **maintien du processeur éveillé**. Un run d'agent dure plusieurs minutes et
  Android ralentit ou arrête les applications en arrière-plan.
- Pas de systemd dans une machine proot : pas de service ni de démarrage automatique ; fermer le terminal arrête le
  serveur.
- Pour un accès depuis un autre appareil, ne pas écouter sur `0.0.0.0` : passer par un tunnel privé (par exemple
  `tailscale serve`) et l'authentification de l'application.

## Points à vérifier sur un téléphone réel

| # | Vérification | Risque |
|---|---|---|
| 1 | `pip install` aboutit | extensions natives sans roue arm64, à compiler |
| 2 | Les CLI d'agents (Node, binaires Linux arm64) démarrent et répondent | binaires embarqués |
| 3 | Les terminaux de l'application s'ouvrent | pseudo-terminaux sous proot |
| 4 | Une commande arrêtée à son délai arrête bien tout son groupe de processus | signaux et groupes sous proot |
| 5 | Un run de 15 min va au bout, écran éteint | arrêt en arrière-plan par Android |
| 6 | Mémoire suffisante sans que Android arrête Pocketdock | 6 à 8 Go partagés |
| 7 | `git status` sur un dépôt moyen reste sous quelques secondes | appels système ralentis par proot |

Les résultats sont bienvenus dans une issue du dépôt.
