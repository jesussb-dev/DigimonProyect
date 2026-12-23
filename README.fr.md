<h1 align="center"><img src="docs/imagenes/cabecera.svg" alt="DigimonProyect" width="100%"></h1>

<p align="center"><strong>Cherchez n'importe quel Digimon, suivez ses évolutions et créez votre propre liste</strong></p>

<p align="center">
  <a href="README.md"><img src="docs/imagenes/idiomas/en.svg" alt="English" height="32"></a>
  <a href="README.es.md"><img src="docs/imagenes/idiomas/es.svg" alt="Español" height="32"></a>
  <a href="README.fr.md"><img src="docs/imagenes/idiomas/fr-actual.svg" alt="Français" height="32"></a>
  <a href="README.de.md"><img src="docs/imagenes/idiomas/de.svg" alt="Deutsch" height="32"></a>
  <a href="README.pt.md"><img src="docs/imagenes/idiomas/pt.svg" alt="Português" height="32"></a>
</p>

Application de bureau en Java Swing qui consulte les Digimon dans [Digi-API](https://digi-api.com) : leur image, leur
description, leurs techniques et leurs évolutions. Avec un compte, vous tenez aussi une liste personnelle, où vous pouvez
les modifier à votre goût. L'interface est en anglais.

![Chercher Agumon, lire sa fiche et passer à l'une de ses évolutions](docs/imagenes/busqueda.webp)

*De la recherche à la fiche, et de la fiche à une évolution. L'attente pendant le chargement des évolutions a été coupée.*

## Ce qu'elle fait

- **Recherche.** Tapez le nom d'un Digimon : son image et ses champs (*fields*) apparaissent.
- **Fiche complète.** Description, techniques, attributs, niveaux, types, année de création et présence de l'Anticorps X.
- **Évolutions.** Les suivantes et les précédentes, chacune avec son image et sa condition. Vous pouvez passer à n'importe
  laquelle et continuer à partir d'elle.
- **Comptes.** Inscription avec un nom d'utilisateur et un mot de passe. Il n'en faut pas pour chercher.
- **Liste personnelle.** Ajoutez les Digimon trouvés, clonez-les, créez-en de nouveaux et changez n'importe laquelle de
  leurs données.

### La liste personnelle

![S'inscrire, ajouter Omegamon à la liste et lui donner un surnom](docs/imagenes/lista.webp)

*S'inscrire, ajouter Omegamon et lui donner un surnom. Tout est enregistré à chaque changement.*

« Modify… » change la cellule sélectionnée. Le nom, le surnom et la date se tapent ; pour l'image, les techniques ou les
évolutions, vous tapez le nom d'un autre Digimon et elles sont copiées depuis celui-ci. C'est ainsi que vous créez les
vôtres.

Les images ont été enregistrées avec l'application connectée à la vraie API.

## Installation

Il faut **JDK 17** ou plus récent (testé avec le 25), **Maven** et une connexion à Internet :

```bash
git clone https://github.com/jesussb-dev/DigimonProyect
cd DigimonProyect
mvn package
java -jar target/DigimonProyect.jar
```

Il n'y a rien à configurer : ni base de données, ni clé pour l'API.

## Premiers pas

1. **Cherchez :** « Options » → « DigimonAPI.. », tapez `Agumon` et appuyez sur « Search ». Si vous n'êtes pas connecté,
   l'application vous prévient et vous laisse continuer.
2. **Regardez sa fiche** avec « Show information… » et ses évolutions avec « Show evolution chain… ». Pour les Digimon les
   plus connus, cela prend quelques secondes, car l'image de chaque évolution est téléchargée.
3. **Créez votre compte** dans « Options » → « Session.. » : remplissez les deux champs, appuyez sur « Sign Up », puis
   connectez-vous avec « Log In ».
4. **Remplissez votre liste** avec « Add to list » et ouvrez-la dans « Options » → « Personal list.. ».

## Vos données

Les comptes et les listes sont enregistrés dans `users.ser`, dans le dossier depuis lequel vous lancez l'application. Les
mots de passe ne sont **pas chiffrés** : n'en utilisez pas un qui vous sert ailleurs. Pour repartir de zéro, supprimez ce
fichier.

## Comment elle est faite

Elle suit le modèle MVC, dans `src/main/java/com/mycompany/digimonproyect/` :

| Dossier | Contenu |
|---|---|
| `model/` | Le Digimon tel que l'API le renvoie, et les utilisateurs avec leurs listes |
| `view/` | Les fenêtres Swing, conçues avec NetBeans |
| `controller/` | Un contrôleur par fenêtre |
| `service/` | La connexion à Digi-API, avec [Gson](https://github.com/google/gson) |

Le [rapport d'origine du projet](docs/memoria.md) (en espagnol) explique chaque fenêtre et la répartition du travail.

## Auteurs

- **Adán Otero López** ([@Anonymous180937642012](https://github.com/Anonymous180937642012)) : la liste personnelle, et la
  création, la modification et la suppression de Digimon.
- **Jesús Santos Baquero** ([@jesussb-dev](https://github.com/jesussb-dev)) : l'accès à l'API, la recherche, la fiche et
  les évolutions.
- **Jose Carlos Domínguez Figueiras** ([@a24josedf](https://github.com/a24josedf)) : les comptes et la connexion.

C'est un projet de cours sans but commercial. Digimon et ses images appartiennent à leurs propriétaires ; les données
viennent de [Digi-API](https://digi-api.com).
