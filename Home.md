# Créer une nouvelle interface (sans événement):
* Créer un nouveau fichier .c et .h dans layouts (nomenclature : iXxxx.c où Xxxx est le nom de l’interface)
* Fonctions à créer	 : 
  - update_xxxx(Window, Renderer, Datas) -> Fonction appelée à chaque réinitialisation de la fenêtre (pour le dessin de la page). Elle pourra posséder les images, texts... de l'interface à l'aide des paramètres de façon à être simplement exploitée.
  - (facultatif et déconseillé pour l'instant) init_xxxx(y,z) -> Fonction appelée à l'initialisation de l'interface. 
* Ajouter l’appel de update_xxxx au niveau dans update de layoutLoader
* Ajouter l’appel de init_xxxx avant le return 1 de initLayout de layoutLoader
