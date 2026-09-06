# BlocNotasWF

Clon del Bloc de notas de Windows, hecho con Windows Forms sobre .NET
Framework 4.7.2.

El programa en sí es sencillo a propósito. Lo que hace interesante a este
repositorio es lo que hay alrededor: **entrega continua para una aplicación de
escritorio**, que es un problema distinto —y menos documentado— que el de una
API web.

## Por qué el escritorio es otro problema

Una API web se despliega: subes una imagen a un servidor y ya está sirviendo. Una
aplicación de escritorio hay que **hacerla llegar al ordenador de cada persona**.
El pipeline no termina en un `docker push`, sino en un fichero que alguien
descarga.

Eso cambia casi todo: el runner tiene que ser Windows, las herramientas son
MSBuild y NuGet en vez de la CLI de .NET, el artefacto es un ejecutable en vez de
un contenedor, y aparecen problemas que en la web no existen, como que Windows
avise de que tu programa no es de fiar.

## Páginas

| Página | De qué trata |
|---|---|
| [Pipeline CI/CD](Pipeline-CI-CD) | Los dos workflows y por qué son dos |
| [Publicar una versión](Publicar-una-version) | Cómo se publica una release y qué pasa por dentro |
| [Decisiones técnicas](Decisiones-tecnicas) | Las decisiones con su contexto y su precio |

Cómo instalarlo y qué hace la aplicación está en el
[README](https://github.com/antonicr1986/BlocDeNotas). Esta wiki no lo repite.

## Estado

- Compilación automática en cada push, sobre runner de Windows
- Publicación automática de Releases al etiquetar una versión
- El número de versión del ejecutable sale del tag, no está escrito a mano
- Escaneo de secretos sobre todo el historial

Lo que no tiene: **firma de código**. El instalador no está firmado, así que
Windows SmartScreen avisa al ejecutarlo. Está explicado en
[Decisiones técnicas](Decisiones-tecnicas).
