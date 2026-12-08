# Éclairage automatique selon les lux

Ce blueprint Home Assistant allume et éteint une ou plusieurs lumières selon
l’éclairement mesuré. Il permet aussi de tenir compte de la présence et de
choisir l’intensité, la couleur ou la température de blanc à l’allumage.

Il vous faut **Home Assistant 2024.10 ou ultérieur**, un capteur d’éclairement
en lux et au moins une entité de type `light`.

## Installation

[![Import to HA](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FTheoLgrd%2FHA-Eclairage-Auto%2Frefs%2Fheads%2Fmain%2Feclairage_automatique_lux.yaml)

Ce bouton ouvre la fenêtre d’import de votre instance Home Assistant avec le
fichier YAML de GitHub déjà sélectionné. Cliquez sur **Aperçu**, puis sur
**Importer**. Créez ensuite une automatisation depuis le blueprint importé.

### Installation manuelle

1. Récupérez le fichier [eclairage_automatique_lux.yaml](./eclairage_automatique_lux.yaml).
2. Dans le dossier de configuration de Home Assistant, à côté de
   `configuration.yaml`, créez le dossier `blueprints/automation/codex/`
   si nécessaire et copiez-y le fichier YAML.
3. Dans **Outils de développement → YAML**, sélectionnez **Automatisations**
   dans la section de rechargement. [Documentation sur le rechargement](https://www.home-assistant.io/docs/automation/yaml/#reloading-automations)
4. Ouvrez **Paramètres → Automatisations et scènes → Blueprints**. Choisissez
   **Éclairage automatique selon les lux**, remplissez les quatre champs
   obligatoires, donnez un nom à l’automatisation et enregistrez.
   [Guide des blueprints Home Assistant](https://www.home-assistant.io/docs/automation/using_blueprints/#creating-an-automation-from-a-blueprint)

## Réglages obligatoires

| Champ | Valeur à renseigner |
|---|---|
| **Capteur d’éclairement** | Le capteur qui mesure la lumière ambiante de la pièce en lux (lx). Il doit être déclaré avec la classe `illuminance` dans Home Assistant. |
| **Lumières à piloter** | Une ou plusieurs lumières. Sélectionnez les ampoules individuellement si elles ont des capacités de couleur différentes. |
| **Seuil d’allumage** | La pièce est assez sombre pour allumer à cette valeur ou en dessous. Essayez **50 lx** pour commencer. |
| **Seuil d’extinction** | La lumière ambiante suffit à cette valeur ou au-dessus. Essayez **100 lx** avec un seuil d’allumage à 50 lx. |

Avec ces valeurs, les lampes s’allument à **50 lx ou moins**, gardent leur
état **au-dessus de 50 lx et en dessous de 100 lx**, puis s’éteignent à
**100 lx ou plus**. Cet écart entre les deux seuils s’appelle
l’**hystérésis**. Il évite des allumages et extinctions répétés lorsque
la mesure fluctue légèrement.

Le seuil d’extinction doit être **strictement supérieur** au seuil
d’allumage. Des seuils égaux ou inversés désactivent le pilotage par les
lux. Une mesure inconnue, indisponible ou non numérique est ignorée.

**Si les lampes s’allument et s’éteignent en boucle**, regardez la valeur du
capteur de nuit, lampes allumées. S’il monte à **120 lx** à cause de leur
lumière, essayez un seuil d’extinction à **150 lx** ou éloignez le capteur
de leur lumière directe.

## Temporisations facultatives

| Réglage | Exemple avec des seuils de 50 et 100 lx |
|---|---|
| **Temporisation d’allumage** | À **10 s**, l’éclairement doit rester à **50 lx ou moins pendant 10 secondes d’affilée**. |
| **Temporisation d’extinction** | À **30 s**, l’éclairement doit rester à **100 lx ou plus pendant 30 secondes d’affilée**. |

Une mesure qui quitte la plage requise ou devient indisponible annule le
décompte. La prochaine mesure valide qui satisfait un seuil peut lancer un
décompte si une lumière doit changer d’état. Les variations qui restent dans
la plage requise laissent le décompte en cours continuer.
`0` seconde, la valeur par défaut des deux réglages, applique le seuil
immédiatement.

Le passage de la présence sur **OFF** éteint les lumières immédiatement.
Au retour sur **ON**, si la pièce est déjà assez sombre, le délai d’allumage
commence à ce moment-là. Un redémarrage de Home Assistant ou un rechargement
de l’automatisation recommence le décompte si la mesure remplit la condition.

## Vérifier le déclenchement

Avec des seuils de **50 lx** et **100 lx**, essayez un passage de **75 à
45 lx** pour l’allumage, puis de **75 à 105 lx** pour l’extinction. Attendez
la temporisation configurée. Un passage de **65 à 75 lx** reste dans la
plage où les lumières gardent leur état.

Vérifiez que la valeur de l’entité choisie change bien dans **Outils de
développement → États**, puis ouvrez les **Traces** de l’automatisation pour
voir le déclencheur et l’étape atteinte. [Dépannage des automatisations Home Assistant](https://www.home-assistant.io/docs/automation/troubleshooting/)

## Présence facultative

Dans **Présence**, vous pouvez sélectionner un interrupteur `switch`, un
interrupteur virtuel `input_boolean` ou un capteur binaire de présence ou
d’occupation. Un interrupteur virtuel nommé **Présence salon** permet par
exemple d’indiquer votre présence depuis le tableau de bord. [Créer un interrupteur virtuel dans Home Assistant](https://www.home-assistant.io/integrations/input_boolean/#configuration)

| État de la présence | Effet |
|---|---|
| **ON** | Les seuils en lux et leurs temporisations s’appliquent. |
| **OFF** | Les lampes sélectionnées s’éteignent, y compris si elles sont allumées manuellement pendant l’absence. Cette règle s’applique même si le capteur de lux est indisponible. |
| **Inconnu ou indisponible** | L’allumage automatique attend le retour de l’état ON. Une mesure suffisamment haute peut toujours éteindre les lampes. |
| **Champ laissé vide** | Seule la mesure en lux pilote l’éclairage. |

## Intensité et couleur à l’allumage

L’**intensité lumineuse** s’applique aux ampoules qui peuvent varier.
Essayez **40 %** pour un éclairage doux. La valeur **0 %** laisse l’intensité
à la charge de l’ampoule ou d’une autre intégration.

| Mode de couleur | Comportement |
|---|---|
| **Aucun réglage de couleur** | Le blueprint laisse la lumière s’allumer avec sa couleur ou sa température habituelle. |
| **Couleur RVB, avec température de blanc en repli** | Une ampoule couleur reçoit la teinte choisie. Une ampoule à blanc réglable reçoit la température de blanc configurée. |
| **Température de blanc** | Les ampoules compatibles reçoivent la température choisie. Essayez **2 700 K** pour un blanc chaud ou **4 000 K** pour un blanc neutre. |

Le blueprint adapte la température à la plage déclarée par chaque ampoule.
Une ampoule à blanc fixe s’allume avec les réglages qu’elle prend en charge.
Les paramètres d’apparence s’appliquent quand le blueprint allume une
ampoule éteinte.

## Utiliser Adaptive Lighting

Adaptive Lighting peut faire varier l’intensité et la température de blanc
selon l’heure de la journée. Ajoutez les mêmes lumières à un profil
Adaptive Lighting actif. Dans le blueprint, laissez l’intensité à **0 %**
et choisissez **Aucun réglage de couleur**. Le blueprint décide alors
quand allumer et éteindre les lampes, et Adaptive Lighting ajuste leur
apparence. [Installation et configuration d’Adaptive Lighting](https://github.com/basnijholt/adaptive-lighting#-installation--quick-start)
