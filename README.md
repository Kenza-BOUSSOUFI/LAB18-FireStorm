# LAB18-FireStorm

# Rapport d'Analyse Technique : Challenge Firestorm

# 1. Introduction

Objectif : Récupérer le "Flag" stocké sur une base de données Firebase sécurisée.

Outils utilisés : * JADX-GUI : Pour l'ingénierie inverse (Reverse Engineering) du code Java.

Frida : Pour l'instrumentation dynamique et l'interception de données en mémoire.

Python (Pyrebase) : Pour simuler l'authentification et l'extraction finale.

# 2. Analyse Statique (Reconnaissance)

Dans cette phase, l'application est analysée sans être exécutée.

A. Analyse du Manifeste (AndroidManifest.xml)

L'examen du fichier manifeste a révélé des points critiques :

Permissions : L'application requiert INTERNET, confirmant une communication externe.

Composants : Présence de services Firebase (FirebaseAuth, FirebaseDatabase), indiquant que le flag est distant.

Point d'entrée : La MainActivity est l'activité principale où la logique métier débute.

<img width="977" height="570" alt="image" src="https://github.com/user-attachments/assets/cce7ab0f-452d-4fa5-a653-153c762fb69b" />


B. Analyse du Code Java via JADX

L'étude de la classe com.pwnsec.firestorm.MainActivity a permis de comprendre le mécanisme de sécurité :

Le Puzzle de Strings : La méthode Password() récupère des segments de chaînes de caractères (substring) depuis le fichier res/values/strings.xml.

La Barrière Native : Le résultat assemblé est envoyé à une méthode native generateRandomString(str).

Observation : Cette méthode est liée à la bibliothèque libfirestorm.so. Le code de transformation est donc compilé en binaire (C++), rendant sa lecture directe complexe.

<img width="1466" height="757" alt="image" src="https://github.com/user-attachments/assets/f4a5b2d6-afd0-4510-a372-f4d637ff90db" />


# 3. Analyse Dynamique (Exploitation)

Puisque le mot de passe est "calculé" par du code natif, la méthode la plus efficace est l'interception au moment de l'exécution.

A. Hooking avec Frida

J'ai utilisé Frida pour "écouter" la méthode Password() de la MainActivity.

Principe : On force l'application à afficher le résultat de la fonction juste avant qu'elle ne l'envoie au serveur.

Résultat obtenu : C7_dotpsC7t7f_._In_i.IdttpaofoaIIdIdnndIfC.

<img width="945" height="380" alt="image" src="https://github.com/user-attachments/assets/fbeec6a9-7c63-4c14-9a4d-efe4b11dd85f" />


B. Extraction des constantes Firebase

En fouillant strings.xml, j'ai récupéré les identifiants techniques :

google_api_key

firebase_database_url

firebase_email

<img width="991" height="192" alt="image" src="https://github.com/user-attachments/assets/d4a0fe81-adff-4e2f-9521-dd409950a664" />


4. Récupération du Flag

La dernière étape consiste à utiliser les éléments récoltés pour s'authentifier hors de l'application Android.

Script de simulation : Un script Python utilisant la bibliothèque Pyrebase a été conçu pour :

Initialiser la connexion avec l'API Key.

S'authentifier avec l'Email et le mot de passe extrait par Frida.

Interroger la Realtime Database pour lire la valeur du Flag.

<img width="1037" height="937" alt="image" src="https://github.com/user-attachments/assets/d9d967b5-9d9a-46ee-9a4a-ed4aa2d1609c" />


<img width="945" height="255" alt="image" src="https://github.com/user-attachments/assets/e588277a-ed7d-4831-b475-58c8f1e14dcd" />


5. Conclusion

L'analyse a démontré que malgré l'utilisation d'une bibliothèque native pour masquer le secret, l'instrumentation dynamique (Frida) permet de contourner l'obfuscation. 

La sécurité reposait sur le "Secret par l'obscurité", ce qui s'est avéré insuffisant face à une analyse combinée (statique + dynamique).

Flag récupéré : PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!0R!5_!t???}
