Voici la séquence d'exécution de notre programme MicroPython :

1. **Début** :
   - Importation des modules nécessaires (`time`, `random`, `machine`, `utime`, `network`, `socket`, `_thread`).
   - Définition des pins pour le décodeur 74LS47 et les transistors des afficheurs 7 segments.
   - Définition des séquences pour chaque chiffre sur les 7 segments.
   
2. **Sélection du mode de connexion** :
   - Affichage du message pour sélectionner le mode de connexion.
   - Lecture de l'entrée de l'utilisateur pour sélectionner entre le mode USB et le mode Wi-Fi.

3. **Mode USB** :
   - Lancement d'un nouveau thread pour exécuter `main_usb`.
   - **`main_usb`** :
     - Initialisation de l'affichage et du contrôle du servo.
     - Création d'un objet `DHT11`.
     - Boucle infinie :
       - Mise à jour des données du capteur DHT11.
       - Attente de 10 secondes.

4. **Mode Wi-Fi** :
   - Connexion au Wi-Fi avec SSID et mot de passe définis.
   - Lancement d'un nouveau thread pour exécuter `web_server`.
   - **`web_server`** :
     - Initialisation de l'affichage et du contrôle du servo.
     - Création d'un objet `DHT11`.
     - Configuration et démarrage du serveur web.
     - Boucle infinie :
       - Acceptation des connexions clients.
       - Lecture des requêtes des clients.
       - Si la requête contient `/open` :
         - Ouverture de la porte (servo à 90 degrés).
       - Si la requête contient `/close` :
         - Fermeture de la porte (servo à 0 degrés).
       - Lecture des données du capteur DHT11.
       - Mise à jour des données du capteur.
       - Envoi de la réponse HTML au client.

### Détails des classes et fonctions :

- **`connect_to_wifi`** :
  - Connexion au réseau Wi-Fi et affichage de l'adresse IP.

- **`display_digit`** :
  - Affichage d'un chiffre sur les 7 segments.

- **`toggle_digits`** :
  - Basculer entre les chiffres des unités et des dizaines pour les afficheurs 7 segments.

- **Classe `Display`** :
  - **`__init__`** : Initialisation des pins.
  - **`display_temperature`** : Affichage de la température en basculant entre les chiffres des unités et des dizaines.

- **Classe `ServoControl`** :
  - **`__init__`** : Initialisation du PWM pour le contrôle du servo.
  - **`set_servo_angle`** : Définir l'angle du servo.
  - **`control_servo`** : Contrôle du servo en fonction de la température.

- **Classe `DHT11`** :
  - **`__init__`** : Initialisation des pins, de l'affichage et du contrôle du servo.
  - **`read_data`** : Lecture des données du capteur DHT11.
  - **`update`** : Mise à jour des données, affichage de la température et contrôle du servo.

- **`html_response`** :
  - Génération de la réponse HTML pour le serveur web.

- **`main`** :
  - Sélection du mode de connexion (USB ou Wi-Fi) et lancement des threads correspondants.
