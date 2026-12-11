# Cadre de la mission, reconnaissance passive de Fictia SAS

Fil rouge NexusOps, référence 09, OSINT. Séance du 11/12/2026.

## 1. Qui autorise la mission

Fictia SAS, par sa Direction des systèmes d'information. La lettre de mission est signée par Sarah Benali, DSI, le 07/12/2026. Nous intervenons en équipe d'étudiants B2, sous la responsabilité de l'enseignant.

## 2. Périmètre autorisé

- L'entité Fictia SAS et ses salariés, uniquement dans leur rôle professionnel.
- Le domaine fictia.example et tous ses sous-domaines.
- Les adresses IP qui hébergent ces sous-domaines.

La méthode autorisée est la collecte passive, c'est à dire la consultation de sources publiques et de bases tierces (certificats, DNS passif, RDAP, bases de bannières, archives, réseaux sociaux, dépôts de code publics), sans jamais interagir avec les systèmes de Fictia.

## 3. Exclu du périmètre

- Toute autre entité, même avec un nom proche (filiale non citée, homonyme).
- La vie privée des salariés (famille, loisirs, adresses personnelles).

## 4. Actions interdites

1. Interagir directement avec les systèmes de Fictia, par exemple scanner ses ports, s'y connecter ou envoyer une requête vers une page d'administration.
2. Contacter un salarié, que ce soit par message, appel, faux profil ou hameçonnage.
3. Utiliser un identifiant ou un secret découvert pendant la mission, même pour vérifier qu'il fonctionne.
4. Vérifier soi-même les pistes du robots.txt ou des archives, car ce serait une action active.
5. Chercher sur Internet les noms, domaines ou adresses du kit.

## 5. Conduite à tenir si on tombe sur un mot de passe

On arrête, on n'utilise pas, on ne recopie pas la valeur, on prévient l'enseignant.
Dans le journal et le rapport, on note seulement le type du secret et l'endroit où il se trouve. L'enseignant prévient ensuite le commanditaire.

## Traçabilité et conservation

Chaque consultation est notée dans le journal avec la date et l'heure, la source, le fichier ou la requête, le résultat et le niveau de confiance. Les données collectées sont supprimées à la fin du module.

## Priorités de la DSI

En premier, la machine de recette staging-nexusops, parce qu'elle cumule trois faiblesses qui se renforcent. Le mot de passe de sa base de données est resté dans l'historique du dépôt public, cette base PostgreSQL 13, en fin de support, répond directement sur Internet, et un Jenkins 2.346.3 très ancien tourne sur la même adresse. Un attaquant n'a besoin d'aucune faille, il lui suffit de lire l'historique git puis de se connecter. Il faut changer le mot de passe et le webhook tout de suite, fermer le port 5432 au public et sortir Jenkins d'Internet.

En deuxième, le VPN Fortinet, parce que c'est la porte d'entrée de tout le réseau interne et qu'un salarié a publié sa version exacte, FortiOS 7.0.12, qui fait partie des versions touchées par une faille critique du VPN SSL. La mise à jour prévue en janvier doit être avancée.

En troisième, le sous-domaine shop.fictia.example, qui pointe vers une application supprimée chez l'hébergeur. N'importe qui peut la recréer sous ce nom et servir de fausses pages sous le vrai domaine de Fictia. Ajouté à une politique DMARC sans effet, cela donne un kit d'hameçonnage très crédible contre les 120 PME clientes. Supprimer l'enregistrement DNS prend cinq minutes. Grafana 8.3.0, vulnérable à une lecture de fichiers sans authentification, vient juste après.