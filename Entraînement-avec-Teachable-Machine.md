a) Entraînement avec Teachable Machine
- Accédez à Teachable Machine : https://teachablemachine.withgoogle.com/
- Cliquez sur “Ouvrir le projet à partir du fichier” : ouvrir le fichier “project.tm”


![Image3](https://github.com/user-attachments/assets/1d010e45-6ab4-4fc2-8ae6-11c0e39c1aee)

- Classes actuelles : Il y a actuellement deux classes, la classe “Ballon” et la classe “Canette”. 


![Image4](https://github.com/user-attachments/assets/59c9cbcc-13df-446b-be9c-d062138a796c)

- Ajoutez des échantillons : Vous avez la possibilité de rajouter des classes (“bouteille, pot de yaourt, etc”. Pour cela, capturez des images des objets correspondants pour chaque classe en utilisant votre caméra ou en important des images existantes (vous pouvez lancer le code “test.d” et lancer les objets devant la caméra, cela prendra des images des objets en mouvement).

- Entraînez le modèle : Lancez l’entraînement directement sur la plateforme pour vérifier que cela fonctionne bien.
- Exportez le modèle : Une fois l’entraînement terminé, exportez le modèle au format TensorFlow ou TensorFlow Lite.

b) Intégration dans le projet :
- Combinez avec le code de capture : Modifiez le script de détection de mouvement pour intégrer le modèle de reconnaissance. Utilisez une bibliothèque comme TensorFlow Lite pour charger le modèle et effectuer des prédictions.
- Classification des objets :
 Appliquez la classification sur chaque image capturée.
 Associez chaque objet à son réceptacle correspondant (ex. : Ballon -> bac plastique, Canette -> bac métal).

c) Test de reconnaissance :
- Testez le système en jetant différents objets dans le panier et vérifiez que la classification est correcte.
- Analysez les résultats et réentraînez le modèle si nécessaire pour améliorer la précision.
