# Pipeline CI/CD

Hay **dos workflows**, y la separación es deliberada:

| | [`ci.yml`](https://github.com/antonicr1986/BlocDeNotas/blob/master/.github/workflows/ci.yml) | [`release.yml`](https://github.com/antonicr1986/BlocDeNotas/blob/master/.github/workflows/release.yml) |
|---|---|---|
| Se dispara con | push a `master` | tag `v*` |
| Pregunta que responde | ¿esto sigue compilando? | ¿esta es la versión 1.2.0? |
| Produce | artefacto temporal (caduca) | Release permanente |
| Frecuencia | constante, automática | deliberada, cuando tú decides |

Esa es, en una tabla, la diferencia entre **integración** continua y **entrega**
continua. Compilar en cada push es una comprobación. Publicar una versión es un
acto con consecuencias: alguien la va a descargar.

Por eso `release.yml` no escucha los push a `master`. No quieres una versión
pública cada vez que corriges una errata.

## `ci.yml`

```
push a master
     │
     ├── secrets   escanea el historial completo   (ubuntu-latest)
     │
     └── build     restaura, compila y sube el .exe (windows-latest)
```

**El job `secrets` corre en Linux aunque el build necesite Windows.** Los
runners de Windows tardan bastante más en arrancar; si hay una credencial
filtrada, quieres saberlo en veinte segundos, no en dos minutos. Y para leer
texto no hace falta Windows.

Los dos jobs son independientes: una fuga importa aunque el código compile.

## Por qué el build necesita Windows

Windows Forms sobre .NET Framework **solo compila en Windows**. No es una
preferencia: las bibliotecas de `System.Windows.Forms` de .NET Framework son
parte de Windows.

Y hay una segunda consecuencia, menos obvia: **`dotnet build` no vale**. Este es
un proyecto de estilo antiguo, con `packages.config` en lugar de
`PackageReference`. Las herramientas son otras:

```yaml
- uses: microsoft/setup-msbuild@v2   # pone MSBuild en el PATH
- uses: NuGet/setup-nuget@v2

- run: nuget restore BlocNotasWF.sln
- run: msbuild BlocNotasWF.sln /p:Configuration=Release
```

Si vienes de .NET moderno, esta es la parte que sorprende: la CLI de `dotnet`
que usas todos los días no sabe compilar esto.

## El `nuget restore` empezó a significar algo

Al principio la carpeta `packages/` estaba versionada en el repositorio. Eso
hacía que el `nuget restore` del pipeline fuese decorativo: los paquetes ya
estaban ahí, y el paso habría "funcionado" aunque el `packages.config`
estuviera roto.

Al sacar `packages/` del control de versiones, el restore pasó a ser una
comprobación real. Es un patrón que se repite: **un paso del pipeline solo
verifica algo si puede fallar.**

## Los commits de documentación no lanzan el pipeline

```yaml
paths-ignore: ['**.md', 'LICENSE', '.gitignore', 'screenshots/**']
```

Un cambio en el README no necesita arrancar un runner de Windows durante dos
minutos. `workflow_dispatch` permite lanzarlo a mano desde la pestaña Actions
cuando hace falta reconstruir sin tocar código.
