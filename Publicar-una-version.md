# Publicar una versión

Dos comandos:

```bash
git tag v1.1.0
git push origin v1.1.0
```

Ese segundo push es el que dispara todo. Un push a `master` **no** publica nada.

## Qué ocurre entonces

```
tag v1.1.0
    │
    ├── 1. valida el formato del tag
    ├── 2. escribe 1.1.0.0 en AssemblyInfo.cs
    ├── 3. nuget restore + msbuild /p:Configuration=Release
    ├── 4. empaqueta en .zip, sin los .pdb
    └── 5. crea la Release con el .zip y el changelog
```

En dos o tres minutos aparece en la sección Releases del repositorio, lista para
descargar sin entrar en Actions ni tener cuenta de GitHub.

## El número de versión sale del tag

Antes, `AssemblyInfo.cs` tenía la versión escrita a mano:

```csharp
[assembly: AssemblyVersion("1.0.0.0")]
```

Nadie la actualizaba nunca. El resultado era que la Release se llamaba `v1.0.1`
pero las propiedades del `.exe` seguían diciendo `1.0.0.0`. Dos fuentes de
verdad, y ninguna de fiar.

Ahora el pipeline deriva la versión del tag antes de compilar: `v1.2.3` se
convierte en `1.2.3.0` y se escribe en `AssemblyInfo.cs`. **El fichero del
repositorio no cambia** — la modificación ocurre solo en el disco del runner,
que se destruye al terminar. El fichero versionado es una plantilla; quien manda
es el tag.

Se comprueba con clic derecho en el `.exe` → Propiedades → Detalles.

## Valida el tag antes de trabajar

El primer paso rechaza cualquier tag que no siga `vMAJOR.MINOR.PATCH`:

```powershell
if ($tag -notmatch '^v(\d+)\.(\d+)\.(\d+)$') {
    throw "El tag '$tag' no tiene el formato vMAJOR.MINOR.PATCH"
}
```

Si empujas `version-2` o `v1.0`, el job muere en el primer paso con un mensaje
claro, en vez de compilar tres minutos y publicar un ejecutable mal etiquetado.

Es un principio que se repite en cualquier pipeline: **validar antes de
trabajar**. Fallar pronto y barato es mejor que fallar tarde y con un artefacto
equivocado ya publicado.

## El changelog se genera solo

`gh release create --generate-notes` hace que GitHub redacte las notas listando
los commits desde el tag anterior.

Esto tiene una consecuencia práctica: **los mensajes de commit se convierten en
documentación pública**. Un historial de "cambios varios" y "arreglos" produce
un changelog inútil. Es la mejor razón para escribir mensajes descriptivos que
he encontrado, porque el beneficio es visible.

## Si te equivocas con un tag

```bash
git tag -d v1.1.0                 # borrarlo en local
git push origin --delete v1.1.0   # borrarlo en GitHub
```

Y si la Release ya se creó, hay que borrarla también desde la web. Los tags son
baratos de crear e incómodos de deshacer una vez publicados: conviene pensarlos
un segundo antes.

## Publicar desde la web no funciona

GitHub permite crear un tag desde el formulario de *Draft a new release*, pero
ese formulario **crea el tag y la Release a la vez**. Entonces el workflow se
dispara, intenta crear una Release que ya existe y falla.

El resultado sería lo peor de ambos mundos: una Release publicada sin el `.zip`
y un workflow en rojo. Por eso los tags se crean desde la terminal.
