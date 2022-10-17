

# External-APIs

## Jackpot API


<!-- theme: info -->

> #### Contacts
>
> Hélène GOUNOT
>
> Marion LANOT 6

### Accès API


API Key : GBVEZF

API Signature : JXbrHPG53OcGL6hwB8kWrcrPyYxZ26n6

API Client Secret : EnlyRE2Sl4Ig3HmH3k22UUnqXP4vlLJt



Lien vers le BO : admin.test.jackpot.cm
 
Pour mémo :
Le swagger api est disponible ici : 
https://api.test.jackpot-io.com/documentation

La documentation technique ici : 
https://documentation.jackpot-io.com/en/welcome-api-2

Et ici une collection postman utilisable avec vos clés API :
https://documenter.getpostman.com/view/14903117/Tz5p5dDT#intro  

ainsi qu’une vidéo explicative si besoin était : https://www.loom.com/share/6018eb97eb4441b1834b7a62bff2806d.
 


Hélène GOUNOT

API Jackpot Giftcards

+33 6 03 64 36 78

BIMPLI - Une marque du Groupe BPCE


### Informations complémentaires exploitation

1 - Sur la demo en ligne, les pourcentages de remises sont environ 3 fois supérieurs à ceux que l’on peut constater au niveau de l’appel api (différemment, ce entre value et price. 
J’en comprends que le pourcentage de réduction issu de l’appel API est uniquement celui disponible pour le consommateur final, après la mise en œuvre du revenue sharing, ma compréhension est bien la bonne ?

*En effet, nous sommes sur un partage de la remise enseigne entre Kaspule & Bimpli. Or le site de démo ne prend pas en compte ce partage. Les paliers, ci-dessous :
Jusqu’à 0,5 M€ de commandes sur l’année : vous bénéficiez de 30% de la remise enseigne
De 0,5 à 1M€ : 40%
Au-delà de 1M€ : 50% de la commission*
 
2 - Concernant spécifiquement le magasin big moustache, il semble que le webhook ne renseigne pas l’état ‘ready’ du coupon, sur le webhook (uniquement ce magasin, pour les autres c’est ok) - info pour vous

*En effet, nous avions une petite erreur de paramétrage sur l’enseigne Big Moustache, tu as dû recevoir les coupons ce matin. Nous avions la même chose sur l’enseigne Jaiio, mais plutôt que de débloquer le coupon, je l’ai annulé afin que vous puissiez également appréhender une annulation de coupon depuis le BO Jackpot.*
 

3 - Enfin, pour être sur, lorsque l’appel de réservation (session client) est effectué, on est bien d’accord, qu’au préalable nous devons assurer le paiement au travers notre application. Considérant que l’appel de réservation, a une validation automatique et que le coupon est émis en suivant, il sera indispensable pour nous de valider le paiement au préalable

*En validant le paiement en amont de la réservation du coupon, il pourrait arriver que le coupon bien que payé par le client (mais pas encore réservé) ne soit plus disponible. Le client aurait alors effectué une commande que vous ne pourriez honorer. En revanche, en réservant le coupon en amont de la validation du paiement (dès lors que le client ajoute le coupon à son panier par exemple) cela permet de garantir que le coupon est bien disponible avant que le client n’ait procédé au paiement.
Kaspule est actuellement paramétré sur un mode « Confirmation automatique ».  En passant sur un mode « Confirmation obligatoire » (je peux effectuer ce changement sur votre validation) cela permettrait que le code soit bien réservé pour vous en amont du paiement. Le client peut ensuite procéder au paiement de son panier – si le paiement est validé : le coupon est délivré / Si le paiement échoue, 2 options : Kapsule programme un appel de la route Cancel pour annuler le coupon immédiatement ou l’annulation intervient automatiquement au bout de 24h.*


## Weather API
** OpenWeather Map API**
 
 Name : kapsule

 pwd : POUNePOUNe33

 kevin.sala@gmail.com

Clé API : 8560e284b12e8b11d9cc568554e89a60

## Nodered API
https://nodered.org/docs/api/admin/

Il faut utiliser au maximum les subflow
et identifier les liens dans les wire.
les identifiants "id" sont à mettre par nous , et nodered se chargera d'en redonner apres, le but est simplement de mettre un identifiant déjà existant.

```json
{
    "id": "d05c14b22c9a5d36",
    "label": "Sheet Test API",
    "nodes": [
        {
            "id": "ref_client_01",
            "type": "inject",
            "z": "d05c14b22c9a5d36",
            "name": "ENERGY_MONITOR_ID_MOUILLAC",
            "props": [
                {
                    "p": "energy_monitor_id",
                    "v": "C45BBE7885D6",
                    "vt": "str"
                },
                {
                    "p": "solar_string_1_monitor_id",
                    "v": "C45BBE7816A3",
                    "vt": "str"
                },
                {
                    "p": "solar_string_2_monitor_id",
                    "v": "23925403",
                    "vt": "str"
                },
                {
                    "p": "battery_id",
                    "v": "23925403",
                    "vt": "str"
                },
                {
                    "p": "power_installation_type",
                    "v": "triphase",
                    "vt": "str"
                },
                {
                    "p": "inverter_type",
                    "v": "FRONIUS",
                    "vt": "str"
                },
                {
                    "p": "color_bulb_id",
                    "v": "E8DB84A9CE4C",
                    "vt": "str"
                }
            ],
            "repeat": "",
            "crontab": "",
            "once": true,
            "onceDelay": "0.5",
            "topic": "",
            "x": 290,
            "y": 240,
            "wires": [
                [
                    "ref_client_02"
                ]
            ],
            "info": "Identifiant unique de la Kapsule"
        },
        {
            "id": "ref_client_03",
            "type": "subflow:e94486080913a1d3",
            "z": "d05c14b22c9a5d36",
            "name": "MONITOR_MOUILLAC[FBV2]",
            "x": 990,
            "y": 240,
            "wires": [],
            "subflow": "e94486080913a1d3"
        },
        {
            "id": "ref_client_02",
            "type": "subflow:c9b597362fce5cba",
            "z": "d05c14b22c9a5d36",
            "x": 660,
            "y": 240,
            "wires": [
                [
                    "ref_client_03"
                ]
            ],
            "subflow": "c9b597362fce5cba"
        }
    ]
}
```

## Fintecture API
 Description

 ![Capture d’écran 2022-06-23 à 14.15.55.png](https://stoplight.io/api/v1/projects/cHJqOjEzNzk1NQ/images/EI418JTK9W4)

 ![Capture d’écran 2022-06-23 à 14.20.36.png](https://stoplight.io/api/v1/projects/cHJqOjEzNzk1NQ/images/JQ0OUq4hAbc)


