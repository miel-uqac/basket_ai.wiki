Exécution du programme :
- Télécharger les différents codes :
“testd.py”
“MobileNetSSD_deploy.caffemodel”
“MobileNetSSD_deploy.prototxt”
		
Les fichiers “MobileNetSSD_deploy.caffemodel” et “MobileNetSSD_deploy.prototx” sont des fichiers qui ne sont pas directement utilisés dans le code principal mais qui sont une deuxième solution pour la détection d’objet.
Si vous avez un problème avec le téléchargement de ces deux fichier, vous pouvez exécutez le script “download_models.py”.

Lancer la commande:

![Image2](https://github.com/user-attachments/assets/0e6bd02d-1c69-4a99-b15c-18b780ae03ba)

python3 testd.py --prototxt MobileNetSSD_deploy.prototxt --model MobileNetSSD_deploy.caffemodel --confidence 0.9