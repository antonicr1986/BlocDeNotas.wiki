# Decisiones técnicas

Cada decisión con su contexto, lo que se descartó y el precio que se paga.

---

## 1. Dos workflows en lugar de uno

**Contexto.** Compilar en cada push y publicar una versión son cosas distintas,
pero comparten casi todos los pasos.

**Alternativas.** Un solo workflow con condiciones para saber si toca publicar.

**Elección.** `ci.yml` para los push y `release.yml` para los tags.

**Por qué.** Cada fichero responde a una pregunta y se lee entero de un vistazo.
Un workflow con `if` por todas partes obliga a simular mentalmente qué se
ejecuta en cada caso.

**Lo que cuesta.** Los pasos de compilación están duplicados. Si cambia la
versión de MSBuild hay que tocar dos ficheros. Con más workflows valdría la pena
extraerlos a uno reutilizable; con dos, la duplicación sale más barata que la
indirección.

---

## 2. La versión sale del tag, no de un fichero

**Contexto.** `AssemblyInfo.cs` tenía la versión escrita a mano y nadie la
actualizaba. La Release decía `v1.0.1` y el ejecutable decía `1.0.0.0`.

**Elección.** El pipeline escribe la versión del tag en `AssemblyInfo.cs` antes
de compilar.

**Por qué.** Una sola fuente de verdad. El tag, la Release y las propiedades del
fichero no pueden discrepar porque todas salen del mismo sitio.

**Lo que cuesta.** El fichero del repositorio queda permanentemente
desactualizado a `1.0.0.0`. Quien compile en local obtiene esa versión. Es
correcto —un build local no es una versión publicada— pero desconcierta la
primera vez.

Detalles en [Publicar una versión](Publicar-una-version).

---

## 3. Sin firma de código

**Contexto.** Un `.exe` descargado de internet y sin firmar hace que Windows
SmartScreen muestre *"Windows protegió su PC"*.

**Alternativas.** Comprar un certificado de firma de código.

**Elección.** No firmar, y documentarlo.

**Por qué.** Un certificado cuesta dinero cada año y, desde hace un par de años,
exige almacenarlo en hardware, lo que complica automatizarlo en un pipeline.
Para un proyecto de portfolio, el gasto no se justifica.

**Lo que cuesta.** Cada persona que lo descargue verá el aviso. El README explica
cómo continuar y por qué aparece.

**Un matiz que descubrimos probándolo.** El aviso no depende de que el fichero
esté sin firmar, sino de una marca invisible llamada *Mark of the Web*, que el
navegador adjunta al descargar. Esa marca se pierde con facilidad: 7-Zip no la
propaga al extraer, y en unidades que no sean NTFS no puede existir siquiera.
Por eso el aviso aparece a unos usuarios y a otros no, con el mismo fichero.

---

## 4. `.gitignore` y limpieza del repositorio

**Contexto.** El repositorio versionaba 83 ficheros generados —binarios, cachés
de `obj/`, paquetes NuGet, los `.suo` de Visual Studio— frente a 44 escritos a
mano.

**Elección.** Un `.gitignore` completo y `git rm --cached` de todo eso.

**Por qué.** Además de la limpieza, tuvo un efecto de fondo: al dejar de
versionar `packages/`, el `nuget restore` del pipeline pasó a comprobar algo de
verdad.

**Detalle importante.** Un `.gitignore` **no descataloga lo que ya estaba
versionado**. Añadir la regla no basta; hay que sacar los ficheros del índice
explícitamente. Es el error más común con este fichero.

---

## 5. `.gitattributes` para los finales de línea

**Contexto.** Sin él, que un fichero se guarde con LF o CRLF depende de la
configuración de git de cada máquina. Trabajando desde dos ordenadores
distintos, ficheros que nadie había tocado aparecían como modificados por
completo.

**Elección.** `* text=auto`, con `eol=crlf` para `.sln`, `.csproj` y `.resx`
—que es lo que Visual Studio espera— y `eol=lf` para workflows y markdown.

**Por qué.** El repositorio guarda una forma canónica y cada máquina recibe en
su disco lo que su sistema espera. Deja de depender de la configuración local.

---

## 6. Borrar el código que no se ejecuta

**Contexto.** El repositorio contenía `MainFormVentanas.cs` y su designer,
que declaraban una segunda mitad parcial de `MainForm` con su propio
`InitializeComponent`, y que **no estaban en el `.csproj`**. Nunca se
compilaban. Añadirlos al proyecto ni siquiera habría compilado, por el método
duplicado.

También había un `FormCustomPrintDialog` que sí se compilaba en cada build pero
que ningún sitio instanciaba.

**Elección.** Borrarlos.

**Por qué.** Documentarlos era una opción, y se consideró. Pero código muerto que
declara la *misma clase* que el formulario real no es una curiosidad: es una
trampa para quien lea el repositorio, que creerá estar leyendo lo que se
ejecuta.

Borrar es mejor que explicar por qué algo sigue ahí sin hacer nada.
