Système de Contrôle d'Accès par Identification Acoustique

| | |
|-|-|
|`Author` | Costoiu Nicolae-Dragos

Ce projet consiste en un système de sécurité intelligent qui déverrouille une serrure électronique uniquement lorsqu'un rythme de frappe spécifique est détecté. Un capteur piézoélectrique capte les vibrations mécaniques, lesquelles sont converties en signaux numériques par l'Arduino. Le microcontrôleur mesure les intervalles de temps entre les frappes et les compare à un modèle enregistré. Si le rythme est correct, un servomoteur actionne le verrou. Le système permet également d'enregistrer de nouveaux rythmes grâce à un mode programmation et sauvegarde les données dans la mémoire EEPROM.

L'objectif est d'explorer le traitement de signaux analogiques en temps réel et la gestion de la mémoire non-volatile. Contrairement aux systèmes à code PIN classiques, l'identification acoustique offre une méthode d'authentification biométrique alternative, tout en mettant en œuvre des concepts avancés d'architecture des microprocesseurs comme les interruptions temporelles et la conversion Analogique-Numérique (ADC).

## Architecture

L'architecture du système repose sur une gestion temps réel des signaux analogiques et une structure de contrôle par états.

1. Structure Matérielle (Hardware)
Le système est organisé en trois couches fonctionnelles :

Entrée : Capture des vibrations via un capteur piézoélectrique relié au convertisseur analogique-numérique (ADC) de l'Arduino.

Traitement : Analyse temporelle des signaux par le processeur ATmega328P, utilisant les Timers internes pour calculer les deltas de temps.

Sortie : Feedback visuel/sonore (LCD I2C, LEDs, Buzzer) et actionnement mécanique via PWM (Servomoteur).

Mémoire : Utilisation de l'EEPROM pour le stockage permanent du rythme de référence.

2. Logique Logicielle (Software)
Le micrologiciel fonctionne comme une Machine à États Finis (FSM) :

IDLE : Veille et surveillance du seuil de tension analogique.

LISTENING : Enregistrement des intervalles de temps dans un tableau dynamique.

VALIDATING : Comparaison algorithmique avec une marge d'erreur tolérante de 15%.

ACTION : Activation du verrou (succès) ou signal d'alerte (échec).

LEARNING : Mode de réécriture de la mémoire EEPROM pour un nouveau code rythmique.

### Block diagram

<!-- Make sure the path to the picture is correct -->
![Block Diagram]()


### Schematic

![Schematic](schematics/kicad_schematic.png)

### Components


<!-- This is just an example, fill in with your actual components -->

| Device | Usage | Price |
|--------|--------|-------|
Arduino Nano |Microcontrôleur (Unité centrale)|	28 RON
Capteur Piézoélectrique	|Détection des impacts/vibrations|	3 RON
Servomoteur SG90	|Actionnement du verrou|	12 RON
Écran LCD 1602 I2C	|Interface utilisateur visuelle|	24 RON
Buzzer Pasif|	Retour sonore|	1.5 RON
Push Button	|Bouton de programmation|	1 RON
LEDs (Set)|	Indicateurs d'état|	8 RON
Breadboard 830 points	|Support de prototypage|	12 RON
Jumper Wires|	Connexions électriques	|10 RON

### Libraries

<!-- This is just an example, fill in the table with your actual components -->

| Library | Description | Usage |
|---------|-------------|-------|
| [LiquidCrystal_I2C](https://github.com/johnrickman/LiquidCrystal_I2C) | Permet la communication avec l'écran LCD via le protocole série I2C | Utilisée pour afficher les messages d'état (ex: "Écoute...", "Accès Accordé") |
| [Servo](https://www.arduino.cc/reference/en/libraries/servo/) | Bibliothèque standard pour le contrôle des servomoteurs| Utilisée pour piloter le servomoteur SG90 qui actionne physiquement le verrou |
EEPROM-https://www.arduino.cc/en/Reference/EEPROM|Permet la lecture et l'écriture dans la mémoire non-volatile du microcontrôleur|Utilisée pour sauvegarder le rythme secret afin qu'il ne soit pas effacé après un redémarrage
Wire-https://www.arduino.cc/en/reference/wire|Gère la communication I2C au niveau matériel|Requise comme base pour le fonctionnement de la bibliothèque LiquidCrystal_I2C
## Log

<!-- write every week your progress here -->

### Week 6 - 12 May

### Week 7 - 19 May

### Week 20 - 26 May


## Reference links

<!-- Fill in with appropriate links and link titles -->

[Tutorial 1](https://www.youtube.com/watch?v=wdgULBpRoXk&t=1s&ab_channel=BenEater)

[Article 1](https://www.explainthatstuff.com/induction-motors.html)

[Link title](https://projecthub.arduino.cc/)
