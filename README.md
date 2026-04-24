


<img width="550" height="767" alt="1" src="https://github.com/user-attachments/assets/02695a5a-c328-49c2-bb1c-82d32bb192aa" />

<img width="846" height="806" alt="2" src="https://github.com/user-attachments/assets/3afe81eb-00a5-4071-8015-4b704c20b4c0" />

<img width="853" height="841" alt="3" src="https://github.com/user-attachments/assets/1375b304-89c8-4753-8456-d9eef2e0270f" />

<img width="677" height="521" alt="4" src="https://github.com/user-attachments/assets/5ee72931-57f6-44ab-80b7-be719a97ad49" />

Conclusion générale
L’application Android « JNIDemo » intègre un mécanisme de détection d’environnement suspect (root, debugging, injection de bibliothèques malveillantes). Ce mécanisme repose sur :

Analyse de /proc/self/maps (fichier 3.png) :

Recherche de noms de bibliothèques suspects comme frida, xposed, gdbserver, magisk, etc.

Si une correspondance est trouvée, l’application considère l’environnement comme compromis.

Comportement conditionnel (fichier 2.png) :

En environnement suspect : affichage d’un message d’alerte, blocage du texte natif et du calcul factoriel.

En environnement clean : exécution normale de la fonction native helloFromJNI() et du calcul factoriel.

Résultat observé (fichier 1.png) :

L’écran affiche « Etat securite : environnement suspect detecte » → la détection a déclenché le mode bloqué.

Les fonctions natives et le calcul sont effectivement désactivés comme prévu par le code.

Configuration native (fichier 4.png) :

Le projet utilise CMake pour compiler une bibliothèque native (native-lib).

La bibliothèque log est liée, suggérant la présence de logs dans la couche C/C++.

Points clés à retenir
 L’application applique une logique de sécurité réactive (détection → blocage).
 La détection se fait au niveau du fichier /proc/self/maps (technique courante anti-debug/injection).
 En environnement suspect, le code natif n’est même pas appelé (renforcement côté Java/Kotlin également).
 Ce type de protection reste contournable (hook de fopen, modification de maps, renommage de bibliothèques).
 Aucune obfuscation ou chiffrement des chaînes de caractères suspectes n’est présent → la détection est facilement identifiable.
