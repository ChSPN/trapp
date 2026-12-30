<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/bandeau-fixe.svg" />
  <img width="100%" alt="TrApp : suivre le diable de Tasmanie, même sans réseau" src="docs/images/bandeau.svg" />
</picture>

Le diable de Tasmanie est menacé par un cancer contagieux, qui se transmet par morsure. Pour suivre la maladie, des équipes de l'Université de Tasmanie capturent des animaux, les mesurent, puis les relâchent.

Aujourd'hui, elles remplissent des fiches en papier et les recopient le soir dans une base de données. TrApp remplace ces fiches par une application sur tablette.

> Projet de formation, conçu et développé seule. L'application n'est pas encore en service et son code n'est pas public : cette page la présente en images, avec un extrait.

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## Le parcours d'une donnée

<img width="100%" alt="Sur le terrain, la saisie se fait sans réseau. Au retour du réseau, les saisies partent vers le serveur, qui les contrôle, puis la superviseure les valide. Les chercheurs lisent les données validées." src="docs/images/schema.svg" />

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## L'application en images

### 1. Lucas, volontaire, saisit une capture sans réseau

La puce de l'animal suffit pour retrouver son nom et ses anciennes mesures. La capture est enregistrée sur la tablette, puis elle part toute seule quand le réseau revient.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/sans-reseau.jpg" />
  <img width="100%" alt="Démonstration : hors ligne, Lucas ouvre un piège sur la carte, saisit la puce de l'animal et enregistre la capture. Au retour du réseau, elle est envoyée." src="docs/images/demo.webp" />
</picture>

### 2. Marie, superviseure, contrôle les saisies

Elle valide chaque capture, ou la rejette en expliquant pourquoi. Lucas peut alors la corriger.

<img width="100%" alt="Le tableau de bord de la superviseure, avec trois captures à valider" src="docs/images/superviseure.jpg" />

### 3. Emma, chercheuse, étudie les résultats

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

## Un extrait du code

Le réseau est revenu, mais le serveur ne répond pas encore. La tablette réessaie seule, en attendant de plus en plus longtemps. Après cinq nouveaux essais, elle s'arrête pour économiser la batterie, jusqu'au prochain changement de réseau.

La règle :

```csharp
private static readonly TimeSpan[] Delays =
[
    TimeSpan.FromSeconds(10),
    TimeSpan.FromSeconds(30),
    TimeSpan.FromSeconds(60),
    TimeSpan.FromMinutes(2),
    TimeSpan.FromMinutes(5)
];

/// <summary>Gets how long to wait before the next attempt.</summary>
/// <param name="failures">How many attempts have failed in a row, 1 or more.</param>
/// <returns>The wait before the next attempt; null when the attempts are used up.</returns>
/// <exception cref="ArgumentOutOfRangeException"><paramref name="failures"/> is less than 1.</exception>
public static TimeSpan? DelayAfter(int failures)
{
    ArgumentOutOfRangeException.ThrowIfLessThan(failures, 1);

    return failures <= Delays.Length ? Delays[failures - 1] : null;
}
```

L'un de ses tests :

```csharp
[TestMethod]
public void DelayAfter_ShouldGiveUpOnceTheRetriesAreUsedUp()
{
    Assert.IsNotNull(SyncRetryPolicy.DelayAfter(SyncRetryPolicy.MaxRetries));
    Assert.IsNull(SyncRetryPolicy.DelayAfter(SyncRetryPolicy.MaxRetries + 1));
    Assert.IsNull(SyncRetryPolicy.DelayAfter(1000));
}
```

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
