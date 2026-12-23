<h1 align="center"><img src="docs/imagenes/cabecera.svg" alt="DigimonProyect" width="100%"></h1>

<p align="center"><strong>Search any Digimon, follow its evolutions and build your own list</strong></p>

<p align="center">
  <a href="README.md"><img src="docs/imagenes/idiomas/en-actual.svg" alt="English" height="32"></a>
  <a href="README.es.md"><img src="docs/imagenes/idiomas/es.svg" alt="Español" height="32"></a>
  <a href="README.fr.md"><img src="docs/imagenes/idiomas/fr.svg" alt="Français" height="32"></a>
  <a href="README.de.md"><img src="docs/imagenes/idiomas/de.svg" alt="Deutsch" height="32"></a>
  <a href="README.pt.md"><img src="docs/imagenes/idiomas/pt.svg" alt="Português" height="32"></a>
</p>

Desktop application in Java Swing that looks up Digimon in [Digi-API](https://digi-api.com): their image, description,
skills and evolutions. With an account you also keep a personal list, where you can edit them however you like. The
interface is in English.

![Searching for Agumon, reading its card and jumping to one of its evolutions](docs/imagenes/busqueda.webp)

*From the search to the card, and from the card to an evolution. The wait while the evolutions load has been cut.*

## What it does

- **Search.** Type a Digimon's name and its image and fields appear.
- **Full card.** Description, skills, attributes, levels, types, year of release and whether it has the X-Antibody.
- **Evolutions.** The next and the prior ones, each with its image and condition. You can jump to any of them and carry
  on from there.
- **Accounts.** Sign up with a username and password. Searching does not need one.
- **Personal list.** Add the Digimon you find, clone them, create new ones and change any of their details.

### The personal list

![Signing up, adding Omegamon to the list and giving it a nickname](docs/imagenes/lista.webp)

*Signing up, adding Omegamon and giving it a nickname. Everything is saved when you change it.*

“Modify…” changes the selected cell. Name, nickname and date are typed in; for the image, the skills or the evolutions,
you type another Digimon's name and they are copied from it. That is how you make your own.

The images were recorded with the application running against the real API.

## Installation

You need **JDK 17** or later (tested with 25), **Maven** and an Internet connection:

```bash
git clone https://github.com/jesussb-dev/DigimonProyect
cd DigimonProyect
mvn package
java -jar target/DigimonProyect.jar
```

There is nothing to configure: no database and no key for the API.

## Getting started

1. **Search:** “Options” → “DigimonAPI..”, type `Agumon` and press “Search”. If you have not logged in, it warns you and
   lets you carry on.
2. **See its card** with “Show information…” and its evolutions with “Show evolution chain…”. Popular Digimon take a few
   seconds, because the image of each evolution is downloaded.
3. **Create your account** in “Options” → “Session..”: fill in both fields, press “Sign Up” and then log in with “Log In”.
4. **Fill your list** with “Add to list” and open it in “Options” → “Personal list..”.

## Your data

The accounts and lists are saved in `users.ser`, in the folder you start the application from. The passwords are kept
**unencrypted**, so do not use one you have anywhere else. To start from scratch, delete that file.

## How it is made

It follows the MVC pattern, in `src/main/java/com/mycompany/digimonproyect/`:

| Folder | What is in it |
|---|---|
| `model/` | The Digimon as the API returns it, and the users with their lists |
| `view/` | The Swing windows, designed with NetBeans |
| `controller/` | One controller per window |
| `service/` | The connection to Digi-API, with [Gson](https://github.com/google/gson) |

The [original project report](docs/memoria.md) (in Spanish) explains each window and how the work was shared out.

## Authors

- **Adán Otero López** ([@Anonymous180937642012](https://github.com/Anonymous180937642012)): the personal list, and
  creating, editing and deleting Digimon.
- **Jesús Santos Baquero** ([@jesussb-dev](https://github.com/jesussb-dev)): the access to the API, the search, the card
  and the evolutions.
- **Jose Carlos Domínguez Figueiras** ([@a24josedf](https://github.com/a24josedf)): the accounts and logging in.

It is a class project with no commercial purpose. Digimon and its images belong to their owners; the data comes from
[Digi-API](https://digi-api.com).
