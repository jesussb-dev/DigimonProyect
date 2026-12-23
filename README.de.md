<h1 align="center"><img src="docs/imagenes/cabecera.svg" alt="DigimonProyect" width="100%"></h1>

<p align="center"><strong>Suche jedes Digimon, folge seinen Entwicklungen und stelle deine eigene Liste zusammen</strong></p>

<p align="center">
  <a href="README.md"><img src="docs/imagenes/idiomas/en.svg" alt="English" height="32"></a>
  <a href="README.es.md"><img src="docs/imagenes/idiomas/es.svg" alt="Español" height="32"></a>
  <a href="README.fr.md"><img src="docs/imagenes/idiomas/fr.svg" alt="Français" height="32"></a>
  <a href="README.de.md"><img src="docs/imagenes/idiomas/de-actual.svg" alt="Deutsch" height="32"></a>
  <a href="README.pt.md"><img src="docs/imagenes/idiomas/pt.svg" alt="Português" height="32"></a>
</p>

Desktop-Anwendung in Java Swing, die Digimon in der [Digi-API](https://digi-api.com) nachschlägt: Bild, Beschreibung,
Fähigkeiten und Entwicklungen. Mit einem Konto führst du außerdem eine persönliche Liste, in der du sie nach Belieben
ändern kannst. Die Oberfläche ist auf Englisch.

![Agumon suchen, seine Karte lesen und zu einer seiner Entwicklungen springen](docs/imagenes/busqueda.webp)

*Von der Suche zur Karte und von der Karte zu einer Entwicklung. Die Wartezeit beim Laden der Entwicklungen ist
herausgeschnitten.*

## Was sie kann

- **Suche.** Gib den Namen eines Digimon ein, und sein Bild und seine Felder (*fields*) erscheinen.
- **Vollständige Karte.** Beschreibung, Fähigkeiten, Attribute, Level, Typen, Erscheinungsjahr und ob es den X-Antikörper
  hat.
- **Entwicklungen.** Die nächsten und die vorherigen, jede mit Bild und Bedingung. Du kannst zu jeder springen und von
  dort aus weitermachen.
- **Konten.** Registrierung mit Benutzername und Passwort. Zum Suchen brauchst du keines.
- **Persönliche Liste.** Füge gefundene Digimon hinzu, klone sie, erstelle neue und ändere jede ihrer Angaben.

### Die persönliche Liste

![Registrieren, Omegamon zur Liste hinzufügen und ihm einen Spitznamen geben](docs/imagenes/lista.webp)

*Registrieren, Omegamon hinzufügen und ihm einen Spitznamen geben. Jede Änderung wird sofort gespeichert.*

„Modify…“ ändert die ausgewählte Zelle. Name, Spitzname und Datum tippst du ein; für Bild, Fähigkeiten oder Entwicklungen
gibst du den Namen eines anderen Digimon ein, von dem sie kopiert werden. So baust du dir deine eigenen.

Die Bilder wurden mit der laufenden Anwendung und der echten API aufgenommen.

## Installation

Du brauchst **JDK 17** oder neuer (getestet mit 25), **Maven** und eine Internetverbindung:

```bash
git clone https://github.com/jesussb-dev/DigimonProyect
cd DigimonProyect
mvn package
java -jar target/DigimonProyect.jar
```

Es gibt nichts zu konfigurieren: keine Datenbank und keinen Schlüssel für die API.

## Erste Schritte

1. **Suche:** „Options“ → „DigimonAPI..“, gib `Agumon` ein und klicke auf „Search“. Ohne Anmeldung bekommst du einen
   Hinweis und kannst weitermachen.
2. **Sieh dir seine Karte an** mit „Show information…“ und seine Entwicklungen mit „Show evolution chain…“. Bei bekannten
   Digimon dauert das einige Sekunden, weil das Bild jeder Entwicklung heruntergeladen wird.
3. **Lege dein Konto an** unter „Options“ → „Session..“: Fülle beide Felder aus, klicke auf „Sign Up“ und melde dich dann
   mit „Log In“ an.
4. **Fülle deine Liste** mit „Add to list“ und öffne sie unter „Options“ → „Personal list..“.

## Deine Daten

Konten und Listen werden in `users.ser` gespeichert, in dem Ordner, aus dem du die Anwendung startest. Die Passwörter
liegen dort **unverschlüsselt**, also nimm keines, das du auch anderswo verwendest. Um neu anzufangen, lösche diese Datei.

## Wie sie gebaut ist

Sie folgt dem MVC-Muster, in `src/main/java/com/mycompany/digimonproyect/`:

| Ordner | Inhalt |
|---|---|
| `model/` | Das Digimon, wie die API es zurückgibt, und die Benutzer mit ihren Listen |
| `view/` | Die Swing-Fenster, mit NetBeans entworfen |
| `controller/` | Ein Controller pro Fenster |
| `service/` | Die Verbindung zur Digi-API, mit [Gson](https://github.com/google/gson) |

Der [ursprüngliche Projektbericht](docs/memoria.md) (auf Spanisch) erklärt jedes Fenster und die Aufteilung der Arbeit.

## Autoren

- **Adán Otero López** ([@Anonymous180937642012](https://github.com/Anonymous180937642012)): die persönliche Liste sowie
  das Erstellen, Ändern und Löschen von Digimon.
- **Jesús Santos Baquero** ([@jesussb-dev](https://github.com/jesussb-dev)): der Zugriff auf die API, die Suche, die Karte
  und die Entwicklungen.
- **Jose Carlos Domínguez Figueiras** ([@a24josedf](https://github.com/a24josedf)): die Konten und die Anmeldung.

Es ist ein Unterrichtsprojekt ohne kommerziellen Zweck. Digimon und seine Bilder gehören ihren Eigentümern; die Daten
stammen aus der [Digi-API](https://digi-api.com).
