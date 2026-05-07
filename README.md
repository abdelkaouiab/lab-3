# Lab 3 — Observation du trafic Android avec Burp Suite

## Présentation

Ce laboratoire a pour objectif de découvrir le fonctionnement d’un proxy HTTP dans un environnement Android de test. Le lab consiste à configurer Burp Suite comme proxy d’observation afin d’intercepter et d’analyser le trafic réseau généré par un Android Emulator.

L’objectif n’est pas de modifier ou d’attaquer le trafic, mais de comprendre comment un navigateur Android communique avec un serveur web, comment les requêtes HTTP apparaissent dans Burp Suite, et comment documenter une trace d’audit simple.

Le laboratoire permet également de comprendre la différence entre HTTP et HTTPS, le rôle du certificat CA dans un environnement de test, ainsi que les éléments fondamentaux d’une requête réseau.

---

# Objectifs pédagogiques

À la fin du lab, il devient possible de :

- Vérifier qu’un navigateur Android envoie son trafic via Burp.
- Identifier les éléments essentiels d’une requête HTTP.
- Comprendre le rôle du proxy dans l’observation du trafic.
- Expliquer la différence entre HTTP et HTTPS.
- Produire une trace d’audit simple avec preuves et captures.
- Comprendre le rôle des headers, paramètres, cookies et statuts HTTP.

---

# Prérequis

- Burp Suite Community installé sur la machine hôte.
- Android Emulator fonctionnel.
- Réseau de laboratoire isolé.
- Cible de test autorisée.
- Navigateur Android dans l’émulateur.

---

# Règles de sécurité

- Intercepter uniquement du trafic autorisé.
- Ne jamais utiliser de comptes personnels.
- Éviter toute donnée sensible.
- Supprimer le certificat de laboratoire après les tests.
- Travailler uniquement dans un environnement pédagogique.

---

# Étape 1 — Préparation de Burp Suite

La première étape consiste à lancer Burp Suite et ouvrir un projet temporaire de laboratoire. Ensuite, il faut accéder à l’onglet **Proxy** puis vérifier que l’état **Intercept is off** apparaît.

Cette étape permet de confirmer que Burp est prêt à recevoir du trafic sans bloquer immédiatement les requêtes du navigateur.

## Observations

- L’onglet HTTP history est disponible.
- Le bouton d’interception est accessible.
- Burp attend du trafic réseau.

## Capture

![Étape 1](images/1.png)

---

# Étape 2 — Vérification du Proxy Listener

Dans les paramètres de Burp Suite, il faut ouvrir la section **Proxy settings** afin de vérifier qu’un listener HTTP est actif.

Le listener observé écoute sur l’adresse locale `127.0.0.1` avec le port `8080`.

Cette configuration permet à Burp Suite de recevoir les connexions provenant du navigateur Android.

## Observations

- Listener actif.
- Port proxy configuré.
- Proxy prêt à recevoir le trafic.

## Capture

![Étape 2](images/2.png)

---

# Étape 3 — Identification de l’adresse IP de la machine hôte

Afin que l’émulateur Android puisse communiquer avec Burp Suite, il est nécessaire d’identifier l’adresse réseau de la machine hôte.

La commande `ifconfig` a été utilisée afin d’afficher les interfaces réseau disponibles.

Cette étape permet de déterminer l’adresse IP à utiliser dans la configuration proxy de l’émulateur Android.

## Observations

- Présence des interfaces réseau.
- Vérification des interfaces actives.
- Identification de l’environnement réseau du laboratoire.

## Capture

![Étape 3](images/3.png)

---

# Étape 4 — Configuration du proxy dans Android Emulator

Dans l’émulateur Android, les paramètres Wi-Fi ont été ouverts afin de configurer manuellement le proxy réseau.

Le mode **Manual** a été sélectionné puis l’adresse IP de la machine hôte et le port du proxy ont été renseignés.

Cette étape force le navigateur Android à envoyer son trafic vers Burp Suite.

## Observations

- Proxy configuré manuellement.
- Adresse IP et port renseignés.
- Configuration réseau enregistrée.

## Capture

![Étape 4](images/4.png)

---

# Étape 5 — Premier test de navigation via le proxy

Après la configuration du proxy, un premier test de navigation a été réalisé depuis le navigateur Android.

Une erreur de connexion est apparue lors du premier essai, ce qui indique que le navigateur tente effectivement d’utiliser Burp Suite comme proxy réseau.

Cette étape est importante car elle confirme que le trafic passe désormais par le proxy configuré.

## Observations

- Tentative de connexion via Burp.
- Validation du routage réseau.
- Le navigateur dépend désormais du proxy.

## Capture

![Étape 5](images/5.png)

---

# Étape 6 — Analyse du trafic dans HTTP History

Une fois le proxy fonctionnel, Burp Suite commence à enregistrer les requêtes HTTP dans l’onglet **HTTP history**.

Les requêtes observées montrent plusieurs éléments importants :

- Méthode HTTP.
- URL demandée.
- Code de statut.
- Taille des réponses.
- Type MIME.
- Adresse IP distante.

Cette étape permet de comprendre la structure générale d’une communication HTTP.

## Observations

- Apparition des requêtes réseau.
- Visualisation des statuts HTTP.
- Consultation des détails des requêtes et réponses.

## Capture

![Étape 6](images/6.png)

---

# Étape 7 — Analyse détaillée d’une requête HTTP

Une requête HTTP spécifique a ensuite été sélectionnée afin d’étudier son contenu détaillé.

Les informations suivantes sont visibles :

- Ligne de requête HTTP.
- Headers du navigateur.
- User-Agent Android.
- Accept-Encoding.
- Réponse HTTP du serveur.
- Code de statut `200 OK`.

Cette étape permet de comprendre concrètement comment un navigateur échange des informations avec un serveur web.

## Observations

- Requête GET observée.
- Réponse serveur complète.
- Headers HTTP visibles.
- Analyse du contenu HTML.

## Capture

![Étape 7](images/7.png)

---

# Étape 8 — Interception contrôlée des requêtes

L’interception a ensuite été activée dans Burp Suite afin d’observer le comportement du proxy lorsqu’une requête est bloquée temporairement.

Une requête HTTP issue du navigateur Android apparaît alors dans l’onglet **Intercept** avant d’être transmise au serveur.

Cette étape démontre le rôle du proxy comme point de passage entre le client Android et le serveur distant.

## Observations

- Interception active.
- Requête en attente dans Burp.
- Possibilité d’observer les headers avant transmission.

## Capture

![Étape 8](images/8.png)

---

# Résultats obtenus

Le laboratoire a permis de :

- Configurer Burp Suite comme proxy HTTP.
- Relier un Android Emulator au proxy.
- Capturer du trafic réseau réel.
- Observer les requêtes HTTP et les réponses serveur.
- Comprendre le rôle des headers HTTP.
- Produire une trace d’audit simple avec captures.
- Comprendre le fonctionnement général d’un proxy d’analyse réseau.

---

# Conclusion

Ce laboratoire constitue une introduction pratique à l’analyse réseau sur Android avec Burp Suite.

La configuration du proxy et l’observation du trafic permettent de mieux comprendre les échanges entre un client mobile et un serveur web.

Le lab montre également l’importance de la configuration réseau, des listeners proxy et du rôle du navigateur dans les communications HTTP.

Enfin, cette expérience fournit une base solide pour les futurs laboratoires liés à l’analyse du trafic HTTPS, aux certificats CA de laboratoire et à l’observation avancée des applications Android.
