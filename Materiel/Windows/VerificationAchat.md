# Vérifications pendant l'achat d'un PC portable

## Contrôles prioritaires — 10 à 15 minutes

### 1. Identité, démarrage et réinstallation

-  Le PC démarre et le modèle correspond à l'annonce.
-  Accès au BIOS / UEFI possible, sans mot de passe superviseur qui empêcherait de modifier l'ordre de démarrage.
-  Pas de verrouillage matériel ou de gestion d'entreprise bloquant l'utilisation.
-  Windows est activé : **Paramètres > Système > Activation**.

### 2. État physique et batterie

-  Pas de fissure, déformation, liquide, corrosion ou odeur de brûlé.
-  Charnières fermes, coque bien assemblée, vis et pieds présents.
-  Pas de batterie gonflée : coque bombée, PC instable ou trackpad soulevé. **Dans ce cas, ne pas acheter.**
-  Chargeur fourni, en bon état et suffisamment puissant.
-  La batterie tient sans chargeur et charge normalement. (au moins 1h ?)

Pour le rapport batterie, ouvrir un terminal et exécuter :

```powershell
powercfg /batteryreport
```

Ouvrir le fichier HTML indiqué par Windows et comparer **Design Capacity** à **Full Charge Capacity**. Une capacité actuelle d'au moins 80 % est un repère indicatif, pas une garantie ; le nombre de cycles n'est pas toujours disponible.

### 3. Écran, clavier et trackpad

-  Afficher des aplats noir, blanc, rouge, vert et bleu : pixels morts, taches, marques ou burn-in. 
   -  [EIZO monitors for offices, photos & design, medicine, gaming and industry](https://www.eizo.be/monitor-test/)
-  Vérifier la luminosité, les angles de vue et la fréquence annoncée.
-  Tester toutes les touches, y compris Fn, Ctrl, Alt, Windows, les deux Shift et les touches de fonction.
-  Vérifier le rétroéclairage et la disposition AZERTY / QWERTY.
-  Tester le curseur, les clics et le défilement à deux doigts.

### 4. SSD et caractéristiques

-  Avec CrystalDiskInfo, vérifier le modèle, la capacité, les alertes SMART et les erreurs.
-  Examiner les heures d'utilisation, les écritures et les autres attributs SMART selon le fabricant.
-  Avec CPU-Z / HWiNFO, confronter CPU, RAM et GPU à l'annonce.
-  Ne pas se fier uniquement à un indicateur de santé « Correct » : les attributs SMART varient selon le SSD.

### 5. Ports, audio et réseau

-  Tester les ports USB avec une clé, une souris ou un téléphone.
-  Tester la charge USB-C sur chaque port annoncé compatible, avec un chargeur adapté.
-  Tester HDMI / USB-C vidéo, jack et lecteur SD si possible.
-  ⚠️ Ne pas oublier : Écouter les haut-parleurs ; tester le micro et la webcam.
-  Se connecter au Wi-Fi, vérifier que le 5 GHz fonctionne
   -  tenter un speedtest 
-  Appairer un appareil Bluetooth.

## Si le rendez-vous dure plus longtemps

-  Faire un test de charge bref seulement avec l'accord du vendeur ; arrêter si le PC chauffe anormalement, plante ou fait un bruit inquiétant.
-  Éviter les stress tests prolongés et les benchmarks qui écrivent sur le SSD pendant un rendez-vous court.

## Avant de payer

-  Comparer les caractéristiques réelles à l'annonce.
-  Vérifier facture, garantie, chargeur et accessoires promis.
-  Faire confirmer par écrit le modèle, le numéro de série et le prix.
-  Ne pas payer avant d'avoir terminé les vérifications et clarifié tout verrouillage.
-  Si possible, confirmer que le PC peut démarrer sur une clé USB avant l'achat.

## Commandes Windows utiles

| Vérification | Commande ou menu |
|---|---|
| Rapport de batterie | `powercfg /batteryreport` |
| Numéro de série | PowerShell : `Get-CimInstance Win32_BIOS \| Select-Object SerialNumber` |
| Informations système | `msinfo32` |
| Activation Windows | **Paramètres > Système > Activation** ou `slmgr /xpr` |
| Gestionnaire de périphériques | `devmgmt.msc` |
| Gestion des disques | `diskmgmt.msc` |
| Informations graphiques | `dxdiag` |
