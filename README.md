# ursim_wsl
Configuring WSL2 envronnement for URSim and ROS2

**URSim + ROS 2 Jazzy sous WSL Ubuntu**

## 1. Préparation du WSL

Configuration WSL (déjà réalisée) :

```bash
/etc/wsl.conf
/etc/wsl-distribution.conf
```

Création de l'espace de travail :

```bash
mkdir -p ~/workspace
```

Mise à jour système :

```bash
sudo apt update && sudo apt upgrade -y
```

Installation des outils de base :

```bash
sudo apt install -y \
  build-essential \
  ca-certificates \
  curl \
  git \
  unzip \
  jq \
  net-tools \
  iproute2
```

---

## 2. Installation de Docker

Ajout du dépôt Docker :

```bash
sudo apt install -y ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu noble stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Installation :

```bash
sudo apt update

sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io
```

Activation :

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Ajout de l'utilisateur au groupe Docker :

```bash
sudo usermod -aG docker $USER
```

Déconnexion/reconnexion WSL puis validation :

```bash
docker run hello-world
```

---

## 3. Réseau Docker dédié URSim

Création du réseau :

```bash
docker network create ur-net
```

---

## 4. Installation de ROS 2 Jazzy

Pré-requis :

```bash
sudo apt install -y \
  locales \
  software-properties-common \
  curl \
  gnupg \
  lsb-release

sudo add-apt-repository universe
```

Ajout du dépôt ROS :

```bash
export ROS_APT_SOURCE_VERSION=$(curl -s \
https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest \
| grep -F "tag_name" \
| awk -F\" '{print $4}')
```

```bash
curl -L -o /tmp/ros2-apt-source.deb \
https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo $VERSION_CODENAME)_all.deb
```

```bash
sudo dpkg -i /tmp/ros2-apt-source.deb
sudo apt update
```

Installation de ROS 2 :

```bash
sudo apt install -y ros-jazzy-desktop
```

Chargement automatique :

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

---

## 5. Installation des packages UR

Pilote Universal Robots :

```bash
sudo apt install ros-jazzy-ur
```

MoveIt :

```bash
sudo apt install -y \
  ros-jazzy-moveit \
  ros-jazzy-ur-moveit-config
```

Contrôleurs ROS 2 :

```bash
sudo apt install -y \
  ros-jazzy-ros2-control \
  ros-jazzy-ros2-controllers
```

---

## 6. Organisation de l'espace de travail

Structure retenue :

```text
~/workspace
├── urcaps
├── programs
└── installation
```

Création :

```bash
mkdir -p ~/workspace/urcaps
mkdir -p ~/workspace/programs
mkdir -p ~/workspace/installation
```

---

## 7. Images URSim utilisées

Téléchargement des images :

```bash
docker pull universalrobots/ursim_e-series
docker pull universalrobots/ursim_cb3
```

---

## 8. Volumes de cache GUI

Création des volumes persistants :

```bash
docker volume create ursim-gui-cache-ur5e
docker volume create ursim-gui-cache-ur10e

docker volume create ursim-gui-cache-ur5
docker volume create ursim-gui-cache-ur10
```

Ces volumes évitent la reconfiguration de PolyScope à chaque redémarrage.

---

## 9. Lancement d'URSim e-Series

Commande validée :

```bash
docker run -d --rm \
  --name ursim-ur10e \
  --network ur-net \
  -e ROBOT_MODEL=ur10 \
  -p 6080:6080 \
  -p 29999:29999 \
  -p 30001-30004:30001-30004 \
  --mount source=ursim-gui-cache-ur10e,target=/ursim/GUI \
  -v ~/workspace/urcaps:/urcaps \
  -v ~/workspace/programs:/ursim/programs \
  universalrobots/ursim_e-series
```

### Important

```text
Nom du conteneur : ursim-ur10e
ROBOT_MODEL      : ur10
```

Le suffixe `e` n'est pas utilisé dans `ROBOT_MODEL`.

---

## 10. Lancement d'URSim CB3

Commande validée :

```bash
docker run -d --rm \
  --name ursim-ur5 \
  --network ur-net \
  -e ROBOT_MODEL=ur5 \
  -p 6080:6080 \
  -p 29999:29999 \
  -p 30001-30004:30001-30004 \
  --mount source=ursim-gui-cache-ur5,target=/ursim/GUI \
  -v ~/workspace/urcaps:/urcaps \
  -v ~/workspace/programs:/ursim/programs \
  universalrobots/ursim_cb3
```

---

## 11. Récupération de l'adresse IP du simulateur

Pour obtenir l'IP du conteneur :

```bash
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ursim-ur10e
```

Exemple :

```text
172.17.0.2
```

Cette adresse sera utilisée par le driver ROS.

---

## 12. Lancement du driver ROS 2 Universal Robots

Exemple pour un UR10e :

```bash
ros2 launch ur_robot_driver ur_control.launch.py \
  ur_type:=ur10e \
  robot_ip:=172.17.0.2 \
  launch_rviz:=false
```

Exemple pour un UR5e :

```bash
ros2 launch ur_robot_driver ur_control.launch.py \
  ur_type:=ur5e \
  robot_ip:=172.17.0.2 \
  launch_rviz:=false
```

### Points importants

- `robot_ip` doit être l'adresse IP du conteneur URSim.
- `ur_type` doit correspondre au robot simulé.
- L'URCap **External Control** doit être installé dans PolyScope.

---

## 13. Configuration de l'URCap External Control

Le driver ROS 2 Universal Robots nécessite l'URCap **External Control** pour pouvoir prendre le contrôle du robot simulé depuis ROS.

### Préparation de l'URCap

Copie du fichier JAR dans le dossier partagé avec le conteneur :

```bash
cp externalcontrol-1.0.5.jar ~/workspace/urcaps/
```

Vérification :

```bash
ls ~/workspace/urcaps
```

Le fichier doit apparaître :

```text
externalcontrol-1.0.5.jar
```

### Accès à PolyScope

Lancer le conteneur URSim puis ouvrir :

```text
http://localhost:6080
```

### Installation de l'URCap

Dans PolyScope :

```text
Menu
└── Settings
    └── System
        └── URCaps
```

Ajouter :

```text
externalcontrol-1.0.5.jar
```

Puis redémarrer PolyScope lorsque cela est demandé.

### Création du programme ROS

Après redémarrage :

```text
Program Robot
└── Add Node
    └── URCaps
        └── External Control
```

Ajouter un noeud **External Control** dans l'arbre du programme.

### Configuration du noeud External Control

Conserver les paramètres par défaut :

```text
Host IP : <adresse du PC exécutant ROS 2>
Port    : 50002
```

Dans le cas de la configuration validée sous WSL/Docker, le driver ROS ouvre automatiquement ce port.

### Vérification du driver

Démarrer le driver :

```bash
ros2 launch ur_robot_driver ur_control.launch.py \
  ur_type:=ur10e \
  robot_ip:=172.17.0.2 \
  launch_rviz:=false
```

Le terminal doit indiquer que le robot est connecté et que les contrôleurs sont chargés.

Vérification :

```bash
ros2 control list_controllers
```

Les contrôleurs doivent apparaître dans l'état :

```text
active
```

### Démarrage du programme robot

Dans PolyScope :

```text
Local Control
    ↓
Play
```

Le programme contenant le noeud **External Control** doit être lancé.

Tant que ce programme n'est pas en exécution, ROS peut communiquer avec le robot mais ne peut pas lui envoyer de mouvements.

### Validation

Lorsque le programme tourne et que le driver est connecté :

```bash
ros2 control list_controllers
```

```bash
ros2 topic list
```

```bash
ros2 action list
```

doivent retourner les interfaces du robot, et les commandes MoveIt ou ROS 2 Control peuvent alors piloter le simulateur.

### Points importants

- L'URCap External Control doit être installé une seule fois par cache GUI.
- L'utilisation des volumes `ursim-gui-cache-*` permet de conserver l'installation entre deux démarrages du conteneur.
- Pour chaque nouveau cache GUI, l'installation de l'URCap doit être refaite.
- Le programme contenant le noeud **External Control** doit être sauvegardé dans `~/workspace/programs` afin d'être réutilisable au redémarrage d'URSim.

### Particularité observée

Le volume suivant conserve correctement :

- l'installation des URCaps ;
- les préférences PolyScope ;
- les programmes enregistrés.

```bash
--mount source=ursim-gui-cache-ur10e,target=/ursim/GUI
---

# Résultat final

Architecture validée :

```text
Windows
└── WSL Ubuntu 24.04
    ├── Docker CE
    ├── ROS 2 Jazzy
    ├── ur_robot_driver
    ├── MoveIt
    ├── réseau Docker ur-net
    ├── URSim e-Series
    └── URSim CB3
```

Séquence typique :

```bash
./launch_eseries.sh ur10
```

Puis :

```bash
ros2 launch ur_robot_driver ur_control.launch.py \
  ur_type:=ur10e \
  robot_ip:=<ip_du_container>
```


