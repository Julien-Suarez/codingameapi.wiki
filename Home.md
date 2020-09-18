# API CodinGame

API permettant de gérer les test CodinGame depuis la plateforme T-Book

## Sommaire  

  - [Installation](#installation)
    * [Configuration initiale](#configuration)
  - [Instanciation de l'API](#instanciation)
	* [Mode debug](#debug)
  - [Appels API et retours](#appels-api-et-retours)
    * [Récupération de la liste des campagnes](#getCampaigns)
	* [Création d'un test](#createTest)
	* [Annulation d'un test](#cancelTest)
	* [État d'un test](#getTestStatus)
	* [Gestion des erreurs](#errorHandling)
  - [Webhook](#webhook)
	* [Récupération de l'URL du webhook](#getWebhook)
	* [Modification de l'URL du webhook](#setWebhook)
	* [Suppression du webhook](#deleteWebhook)
	* [Callback webhook](#webhookCallback)

<a name="installation"></a>
## Installation

Copier le fichier `codingameapi.php` sur votre serveur.
Si vous souhaitez utiliser le webhook (Voir [Webhook](#webhook)), installez également le fichier `webhook.php`. Celui-ci doit être accessible de l'exterieur.

<a name="configuration"></a>
### Configuration initiale

Dans le fichier `codingameapi.php` en ligne 5, renseigner la clé API CodinGame qui vous a été fournie.
Dans le fichier `webhook.php` en ligne 15, renseigner les identifiants pour se connecter à la base de données de votre site.

Plus d'informations sur la configuration du webhook se trouvent dans la section [Webhook](#webhook).

<a name="installation"></a>
## Instanciation de l'API
Pour utiliser les fonctions de l'API, il faut instancier la classe `CodinGameApi` de la manière suivante : 

```php
require_once("chemin/vers/codingameapi.php");
	
$api = new CodinGameApi();
```


<a name="debug"></a>
### Mode debug

Il est possible d'afficher des informations de debug sur les échanges avec le serveur de CodinGame en instanciant l'API de manière suivante : 

```php
require_once("chemin/vers/codingameapi.php");
	
$api = new CodinGameApi(true);
```

<a name="apicalls"></a>
## Appels API et retours

Le dossier `example/` contient un exemple complet d'utilisation de l'API utilisant le [Webhook](#webhook)

<a name="getCampaigns"></a>
### Récupération de la liste des campagnes

```php
$api->getCampaigns();
```

L'appel renvoie un tableau d'objets contenant les informations de chaque campagne, ou NULL en cas d'échec

```php
[
	{
		"id": 121,	// the campaign id
		"name": "Java Junior campaign", // the campaign name
		"pinned": true, // true is the campaign is pinned, false otherwise
		"archived": false // true is the campaign is archived, false otherwise	
	}
]
```

<a name="createTest"></a>
### Création d’un test

```php
$api->createTest($campaign_id, $candidate_email, [$candidate_name, $recruiter_email, $tags, $send_invitation_email])
```

*campaign_id* : id de la campagne  
*candidate_email* : adresse email de l'apprenant  
*candidate_name* : nom de l'apprenant (optionel)  
*recruiter_email* : adresse email du professeur (optionel)  
*tags* : tags du test, séparés par des virgules (optionel)  
*send_invitation_email* : une invitation au test doit-elle être envoyée par mail à l'apprenant ? (optionel, `false` par défaut)


L'appel renvoie un object avec la structure suivante, ou NULL en cas d'échec

```php
{
    "id": 42, // the test id
    "test_url": "string" // the test url
}
```

<a name="cancelTest"></a>
### Création d’un test

```php
$api->cancelTest($test_id)
```

*test_id* : id CodinGame du test  


L'appel renvoie NULL en cas d'échec. En cas de succès, il n'y a pas de valeur de retour (chaine de caractères vide `''`)  
  
**Attention**: Seuls les tests non commencés peuvent-être annulés. Si l'apprenant à déjà lancé le test, l'API renvoie un message d'erreur (Voir [Gestion des erreurs](#errorHandling)).

<a name="getTestStatus"></a>
### État d’un test

```php
$api->getTestStatus($test_id)
```

*test_id* : id CodinGame du test  
  
L'appel renvoie toutes les données du test en cas de succès, et NULL en cas d'échec.

```php
{
	status,             // Nouveau status du test - "aborted", "canceled", "completed", "expired", "in progress", "waiting"
	url,                // URL du rapport
	report,             // Données du rapport en brut
	id,                 // ID Codingame du test
	candidate_name,     // Nom du candidat
	candidate_email,    // E-mail du candidat
	tags,               // Tags du test
	send_time,          // Timestamp de la date d'invitation
	start_time,         // Timestamp du début du test
	end_time,           // Timestamp de la fin du test
	test_url            // URL du test
}
```

Le format de données brut du rapport est définie dans la [documentation de CodinGame](https://www.codingame.com/assessment/api-docs#operation/testStatus) sous l'onglet "200 - Return the test status".

<a name="errorHandling"></a>
### Gestion des erreurs

Tout appel à l'API renvoie NULL en cas d'erreur. 
  
Dans ce cas, il est possible de récupérer le dernier messge d'erreur renvoyé par le serveur CodinGame via la fonction suivante :

```php
$api->getError()
```

Cette fonction renvoie le message d'erreur sous forme de `string`

<a name="webhook"></a>
## Webhook

CodinGame propose pour chaque test un système de callback sous forme de webhook. Ce webhook prend la forme d'un script php qui sera appelé par le serveur de CodinGame dès que l'état d'un test est modifié.  
  
Il présente une alternative à appeler la fonction [getTestStatus](#getTestStatus) manuellement.  

<a name="getWebhook"></a>
### Récupération de l'URL du webhook

```php
$api->getWebhook()
```

Cette fonction renvoie l'URL du webhook actuellement enregistré, ou NULL en cas d'erreur ou si aucun webhook n'est enregistré

<a name="setWebhook"></a>
### Modification de l'URL du webhook

```php
$api->setWebhook($url)
```

*url* : URL du webhook  
  
**Attention**: Il ne peut y avoir qu'un seul webhook par compte CodinGame. Si un webhook existe déjà et que cette fonction est appelée, l'ancien webhook est supprimé. Cette fonction renvoie NULL en cas d'erreur.  

<a name="deleteWebhook"></a>
### Suppression du webhook

```php
$api->deleteWebhook()
```

Cette fonction supprime le webhook actuellement enregistré. Elle renvoie NULL en cas d'erreur.

<a name="webhookCallback"></a>
### Callback webhook
Dès que l'état d'un test change, l'URL webhook est appelée avec les arguments suivant en corps de requête: 

```php
$body = file_get_contents('php://input');
$json = json_decode($body);
	
$event = $json->event;  // À priori cette valeur sera toujours "test_status_changed"
$data = $json->data;    // Les données du test
```

Les données du test sont les mêmes que celles renvoyées par la fonction [getTestStatus](#getTestStatus).  
  
Selon la documentation CodinGame, le webhook doit renvoyer un code HTTP 204 en cas de succès, ou 500 en cas d'erreur.