<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/bandeau-fixe.svg" />
  <img width="100%" alt="TrApp : suivre le diable de Tasmanie, même sans réseau" src="docs/images/bandeau.svg" />
</picture>

Le diable de Tasmanie est menacé par un cancer contagieux, qui se transmet par morsure. Pour suivre la maladie, des équipes de l'Université de Tasmanie capturent des animaux, les mesurent, puis les relâchent.

Aujourd'hui, elles remplissent des fiches en papier et les recopient le soir dans une base de données. TrApp remplace ces fiches par une application sur tablette.

> Projet de formation, conçu et développé seule. L'application n'est pas encore en service et son code n'est pas public : cette page la présente en images.

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## Le parcours d'une donnée

<img width="100%" alt="Sur le terrain, la saisie se fait sans réseau. Au retour du réseau, les saisies partent vers le serveur, qui les contrôle, puis la superviseure les valide. Les chercheurs lisent les données validées." src="docs/images/schema.svg" />

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## L'application en images

### 1. Lucas, volontaire, saisit une capture

La puce de l'animal suffit pour retrouver son nom et ses anciennes mesures.

<img width="100%" alt="Le formulaire de capture, en six étapes. La puce a permis de retrouver l'animal Ash et ses trois captures précédentes." src="docs/images/formulaire.jpg" />

### 2. Il n'a pas de réseau, la capture est quand même enregistrée

Le bandeau indique « Offline » et une saisie en attente d'envoi. Elle part toute seule quand le réseau revient.

<img width="100%" alt="La carte des pièges, hors ligne, avec le message Capture saved et une saisie en attente d'envoi" src="docs/images/sans-reseau.jpg" />

### 3. Marie, superviseure, contrôle les saisies

Elle valide chaque capture, ou la rejette en expliquant pourquoi. Lucas peut alors la corriger.

<img width="100%" alt="Le tableau de bord de la superviseure, avec trois captures à valider" src="docs/images/superviseure.jpg" />

### 4. Emma, chercheuse, étudie les résultats

Seules les captures validées entrent dans ses chiffres.

<img width="100%" alt="Le tableau de bord de la chercheuse : nombre d'animaux, de captures et part d'animaux malades" src="docs/images/chercheuse.jpg" />

<sub>Les personnes, les animaux et les mesures sont inventés pour ces images. Fond de carte : © State of Tasmania (CC BY 3.0 AU), © OpenStreetMap contributors.</sub>

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## Trois difficultés, trois réponses

| Difficulté | Réponse |
|---|---|
| **Travailler toute une journée sans réseau** | Chaque tablette a sa propre base de données. Les changements sont échangés avec le serveur dès que la connexion revient. |
| **Garder des données fiables** | La tablette vérifie la saisie tout de suite, et le serveur la vérifie à nouveau à l'arrivée. Une saisie refusée reste sur la tablette, avec un lien pour la corriger. |
| **Protéger les données si une tablette est perdue** | La base de la tablette est chiffrée, et un administrateur peut couper l'accès au serveur du compte utilisé dessus. |

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## Ce que j'ai réalisé

- L'étude du besoin et les maquettes des écrans
- L'application tablette, l'API et les bases de données
- Les droits de quatre rôles : volontaire, superviseur, chercheur et administrateur
- La reprise des anciennes données Access, que l'on peut relancer sans créer de doublons
- Plus de 2 300 tests automatisés

## Technologies

| Partie | Outils |
|---|---|
| Application tablette | C#, .NET MAUI, Blazor, Radzen, Leaflet |
| Serveur | ASP.NET Core, Entity Framework Core, JWT |
| Données | SQLite sur la tablette, SQL Server sur le serveur, Dotmim.Sync entre les deux |
| Qualité | MSTest, bUnit, Azure DevOps |

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## En savoir plus

- [Mon profil GitHub](https://github.com/ChSPN)
- [Mon profil LinkedIn](https://www.linkedin.com/in/charlene-scomparin/)
