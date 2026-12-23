<h1 align="center"><img src="docs/imagenes/cabecera.svg" alt="DigimonProyect" width="100%"></h1>

<p align="center"><strong>Busca cualquier Digimon, sigue sus evoluciones y crea tu propia lista</strong></p>

<p align="center">
  <a href="README.md"><img src="docs/imagenes/idiomas/en.svg" alt="English" height="32"></a>
  <a href="README.es.md"><img src="docs/imagenes/idiomas/es-actual.svg" alt="Español" height="32"></a>
  <a href="README.fr.md"><img src="docs/imagenes/idiomas/fr.svg" alt="Français" height="32"></a>
  <a href="README.de.md"><img src="docs/imagenes/idiomas/de.svg" alt="Deutsch" height="32"></a>
  <a href="README.pt.md"><img src="docs/imagenes/idiomas/pt.svg" alt="Português" height="32"></a>
</p>

Aplicación de escritorio en Java Swing que consulta Digimon en [Digi-API](https://digi-api.com): su imagen, descripción,
habilidades y evoluciones. Con una cuenta tienes además una lista personal, donde puedes modificarlos a tu gusto. La
interfaz está en inglés.

![Buscar a Agumon, leer su ficha y saltar a una de sus evoluciones](docs/imagenes/busqueda.webp)

*De la búsqueda a la ficha, y de la ficha a una evolución. Se ha recortado la espera mientras cargan las evoluciones.*

## Qué hace

- **Búsqueda.** Escribes el nombre de un Digimon y salen su imagen y sus campos (*fields*).
- **Ficha completa.** Descripción, habilidades, atributos, niveles, tipos, año de creación y si tiene el Anticuerpo X.
- **Evoluciones.** Las siguientes y las anteriores, cada una con su imagen y su condición. Puedes saltar a cualquiera y
  seguir desde ella.
- **Cuentas.** Te registras con un usuario y una contraseña. Para buscar no hace falta.
- **Lista personal.** Añade los Digimon que encuentres, clónalos, crea otros nuevos y cambia cualquiera de sus datos.

### La lista personal

![Registrarse, añadir a Omegamon a la lista y ponerle un apodo](docs/imagenes/lista.webp)

*Registrarse, añadir a Omegamon y ponerle un apodo. Todo se guarda al cambiarlo.*

«Modify…» cambia la celda seleccionada. El nombre, el apodo y la fecha se escriben; para la imagen, las habilidades o las
evoluciones, escribes el nombre de otro Digimon y se copian de él. Así te haces los tuyos.

Las imágenes están grabadas con la aplicación en marcha contra la API real.

## Instalación

Hacen falta **JDK 17** o posterior (probado con el 25), **Maven** y conexión a Internet:

```bash
git clone https://github.com/jesussb-dev/DigimonProyect
cd DigimonProyect
mvn package
java -jar target/DigimonProyect.jar
```

No hay nada que configurar: ni base de datos ni clave para la API.

## Primeros pasos

1. **Busca:** «Options» → «DigimonAPI..», escribe `Agumon` y pulsa «Search». Si no has iniciado sesión, te avisa y te deja
   seguir.
2. **Mira su ficha** con «Show information…» y sus evoluciones con «Show evolution chain…». Con los Digimon más conocidos
   tarda unos segundos, porque se descarga la imagen de cada evolución.
3. **Crea tu cuenta** en «Options» → «Session..»: rellena los dos campos, pulsa «Sign Up» y después entra con «Log In».
4. **Llena tu lista** con «Add to list» y ábrela en «Options» → «Personal list..».

## Tus datos

Las cuentas y las listas se guardan en `users.ser`, en la carpeta desde la que arrancas la aplicación. Las contraseñas van
**sin cifrar**, así que no uses una que tengas en otro sitio. Para empezar de cero, borra ese fichero.

## Cómo está hecho

Sigue el patrón MVC, en `src/main/java/com/mycompany/digimonproyect/`:

| Carpeta | Qué hay |
|---|---|
| `model/` | El Digimon tal como lo devuelve la API, y los usuarios con sus listas |
| `view/` | Las ventanas de Swing, diseñadas con NetBeans |
| `controller/` | Un controlador por ventana |
| `service/` | La conexión con Digi-API, con [Gson](https://github.com/google/gson) |

La [memoria original del proyecto](docs/memoria.md) explica cada ventana y cómo se repartió el trabajo.

## Autores

- **Adán Otero López** ([@Anonymous180937642012](https://github.com/Anonymous180937642012)): la lista personal, y crear,
  modificar y eliminar Digimon.
- **Jesús Santos Baquero** ([@jesussb-dev](https://github.com/jesussb-dev)): el acceso a la API, la búsqueda, la ficha y
  las evoluciones.
- **Jose Carlos Domínguez Figueiras** ([@a24josedf](https://github.com/a24josedf)): las cuentas y el inicio de sesión.

Es un proyecto de clase sin fines comerciales. Digimon y sus imágenes son de sus dueños; los datos vienen de
[Digi-API](https://digi-api.com).
