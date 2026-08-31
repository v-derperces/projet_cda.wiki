# Stage Flow

Stage Flow est une application qui permet de préparer et coordonner le déroulement d'une représentation ou d'un spectacle.

## Problématique

Certaines écoles de musique et structures organisant des spectacles utilisent encore des tableurs Excel pour organiser l'ordre de passage des participants. Ces outils permettent de construire un planning, mais prennent difficilement en compte les différentes contraintes liées au déroulement réel du spectacle.

Par exemple, un groupe de rock peut passer juste après un ensemble de cordes. Il faut retirer les chaises et les pupitres, puis installer une batterie et des amplis avant que le groupe suivant puisse commencer. L'ordre prévu semble correct, mais ne laisse pas forcément assez de temps pour changer la configuration de la scène.

Un autre problème peut concerner les participants. Amine joue dans l'orchestre à 18h00, puis a un solo prévu à 19h00. Mais il doit impérativement quitter le spectacle à 19h45 au plus tard. À la suite d'un changement dans l'ordre de passage, son solo est déplacé à 20h00, à un moment où il n'est plus disponible. Le planning semble cohérent, mais Amine n'est plus disponible pour y participer.

Le matériel peut également créer des conflits. Deux groupes utilisent par exemple le même piano numérique. Le premier joue dans la salle principale tandis que le suivant est prévu sur une autre scène. Le planning peut sembler possible en regardant uniquement les horaires et les participants, alors que le même piano ne peut pas être disponible aux deux endroits.

Ces informations peuvent être dans différents tableaux ou connues des organisateurs sans que les liens entre elles soient visibles. Plus le spectacle contient de participants, de passages, de matériel et de contraintes, plus il devient difficile de vérifier que l'ensemble du programme est cohérent.

## Solution proposée

Stage Flow permet de centraliser les informations qui sont nécessaires à l'organisation d'un spectacle : les différents passages, les participants, les instruments ou le matériel utilisé, ainsi que les contraintes éventuelles.

L'organisateur construit lui-même l'ordre de passage. À partir des informations renseignées, Stage Flow analyse cet ordre et détecte les conflits qui ne sont pas forcément visibles dans un simple planning.

Par exemple, Stage Flow peut signaler qu'un participant est prévu dans deux passages trop rapprochés, qu'un même matériel est nécessaire à deux endroits différents ou qu'un changement de configuration de scène demande plus de temps que prévu.

L'objectif est d'aider l'organisateur à construire un déroulement cohérent avant le jour du spectacle et à identifier plus facilement les problèmes lorsqu'un passage est déplacé ou modifié.

## Public visé

Écoles de musique et personnes en charge d'organiser des spectacles ou des représentations.

## Objectifs du projet

* Faciliter la préparation et l'organisation d'un spectacle.
* Centraliser les informations nécessaires à son déroulé.
* Détecter les conflits entre les différents passages.
* Prendre en compte les contraintes et les temps de transition.
* Avoir une vision claire du déroulement prévu.

## Périmètre

Stage Flow se concentre sur la préparation et la coordination du déroulement d'un spectacle.

Le périmètre initial comprend :

* la création et la préparation d'un spectacle
* la gestion des participants et des passages
* la construction de l'ordre de passage
* la gestion des temps de transition
* la détection des conflits dans le déroulement prévu
* la génération d'un programme pour le spectacle.
