<h1 align="center"><img src="docs/imagenes/cabecera.svg" alt="DigimonProyect" width="100%"></h1>

<p align="center"><strong>Procure qualquer Digimon, siga as suas evoluções e crie a sua própria lista</strong></p>

<p align="center">
  <a href="README.md"><img src="docs/imagenes/idiomas/en.svg" alt="English" height="32"></a>
  <a href="README.es.md"><img src="docs/imagenes/idiomas/es.svg" alt="Español" height="32"></a>
  <a href="README.fr.md"><img src="docs/imagenes/idiomas/fr.svg" alt="Français" height="32"></a>
  <a href="README.de.md"><img src="docs/imagenes/idiomas/de.svg" alt="Deutsch" height="32"></a>
  <a href="README.pt.md"><img src="docs/imagenes/idiomas/pt-actual.svg" alt="Português" height="32"></a>
</p>

Aplicação de ambiente de trabalho em Java Swing que consulta Digimon na [Digi-API](https://digi-api.com): a imagem, a
descrição, as habilidades e as evoluções. Com uma conta tem ainda uma lista pessoal, onde os pode alterar a seu gosto. A
interface está em inglês.

![Procurar o Agumon, ler a sua ficha e saltar para uma das suas evoluções](docs/imagenes/busqueda.webp)

*Da pesquisa à ficha, e da ficha a uma evolução. A espera enquanto as evoluções carregam foi cortada.*

## O que faz

- **Pesquisa.** Escreve o nome de um Digimon e aparecem a imagem e os campos (*fields*).
- **Ficha completa.** Descrição, habilidades, atributos, níveis, tipos, ano de criação e se tem o Anticorpo X.
- **Evoluções.** As seguintes e as anteriores, cada uma com a sua imagem e a sua condição. Pode saltar para qualquer uma e
  continuar a partir dela.
- **Contas.** Regista-se com um utilizador e uma palavra-passe. Para pesquisar não é preciso.
- **Lista pessoal.** Acrescente os Digimon que encontrar, clone-os, crie outros novos e altere qualquer um dos seus dados.

### A lista pessoal

![Registar-se, acrescentar o Omegamon à lista e dar-lhe uma alcunha](docs/imagenes/lista.webp)

*Registar-se, acrescentar o Omegamon e dar-lhe uma alcunha. Tudo fica guardado ao alterar.*

«Modify…» altera a célula selecionada. O nome, a alcunha e a data escrevem-se; para a imagem, as habilidades ou as
evoluções, escreve o nome de outro Digimon e são copiadas dele. É assim que faz os seus.

As imagens foram gravadas com a aplicação a funcionar com a API real.

## Instalação

São precisos o **JDK 17** ou posterior (testado com o 25), o **Maven** e ligação à Internet:

```bash
git clone https://github.com/jesussb-dev/DigimonProyect
cd DigimonProyect
mvn package
java -jar target/DigimonProyect.jar
```

Não há nada para configurar: nem base de dados nem chave para a API.

## Primeiros passos

1. **Pesquise:** «Options» → «DigimonAPI..», escreva `Agumon` e carregue em «Search». Se não iniciou sessão, a aplicação
   avisa e deixa-o continuar.
2. **Veja a ficha** com «Show information…» e as evoluções com «Show evolution chain…». Com os Digimon mais conhecidos
   demora alguns segundos, porque é descarregada a imagem de cada evolução.
3. **Crie a sua conta** em «Options» → «Session..»: preencha os dois campos, carregue em «Sign Up» e depois entre com
   «Log In».
4. **Encha a sua lista** com «Add to list» e abra-a em «Options» → «Personal list..».

## Os seus dados

As contas e as listas ficam em `users.ser`, na pasta a partir da qual arranca a aplicação. As palavras-passe ficam **sem
cifrar**, por isso não use uma que tenha noutro sítio. Para começar do zero, apague esse ficheiro.

## Como está feito

Segue o padrão MVC, em `src/main/java/com/mycompany/digimonproyect/`:

| Pasta | O que tem |
|---|---|
| `model/` | O Digimon tal como a API o devolve, e os utilizadores com as suas listas |
| `view/` | As janelas de Swing, desenhadas com o NetBeans |
| `controller/` | Um controlador por janela |
| `service/` | A ligação à Digi-API, com [Gson](https://github.com/google/gson) |

O [relatório original do projeto](docs/memoria.md) (em espanhol) explica cada janela e como se dividiu o trabalho.

## Autores

- **Adán Otero López** ([@Anonymous180937642012](https://github.com/Anonymous180937642012)): a lista pessoal, e criar,
  alterar e eliminar Digimon.
- **Jesús Santos Baquero** ([@jesussb-dev](https://github.com/jesussb-dev)): o acesso à API, a pesquisa, a ficha e as
  evoluções.
- **Jose Carlos Domínguez Figueiras** ([@a24josedf](https://github.com/a24josedf)): as contas e o início de sessão.

É um projeto de aula sem fins comerciais. Digimon e as suas imagens pertencem aos seus donos; os dados vêm da
[Digi-API](https://digi-api.com).
