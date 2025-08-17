# Go-Linky

## 🔌 Connectez votre compteur Linky à MQTT en toute simplicité

L’arrivée des compteurs _Linky_ a ouvert la porte à de nouvelles possibilités pour suivre et analyser sa consommation d’énergie en temps réel. Pourtant, exploiter directement les données issues du port TIC n’est pas toujours simple…

C’est là qu’intervient **Go-Linky**, une application légère écrite en _Go_, conçue pour collecter les données du compteur _Linky_ et les publier vers un serveur _MQTT_. Vous pouvez ainsi intégrer vos mesures de consommation et de production électrique dans vos outils préférés comme **Home Assistant**, **Node-RED** ou **Grafana**.

## 🚀 Pourquoi utiliser Go-Linky ?

Avec Go-Linky, vous pouvez :

- Lire en direct les données de votre compteur via son port série (TIC).
- Bénéficier d’une compatibilité avec les deux modes de sortie : Historique et Standard.
- Publier les données vers un broker MQTT (par ex. Mosquitto).
- Visualiser vos courbes de consommation dans Home Assistant, Grafana, ou tout autre outil MQTT-compatible.
- Éviter de dépendre de services tiers ou de l’API Enedis.
  
En résumé : **autonomie**, **simplicité** et **rapidité**.

## 🔦 Fonctionnement

![](./test.png)
```mermaid
  info
```
```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```