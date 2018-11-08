# Créer une nouvelle interface (sans événement):
* Créer un nouveau fichier .c et .h (nomenclature : iXxxx.c où Xxxx est le nom de l’interface)
* Fonctions à créer	 : 
  1. initLayout_xxxx(Renderer, Surface) -> Fonction qui initialise des données propres au layout
  2. update_xxxx(Window, Renderer, Surface) -> Fonction appellé à chaque réinitilisation de la fenetre (pour le dessin de la page)
* Ajouter l’appel de initLayout à la fin de postInit () du kernel
* Ajouter l’appel de update au niveau du commentaire de updateApp du kernel
