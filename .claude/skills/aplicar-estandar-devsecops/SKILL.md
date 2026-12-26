---
name: aplicar-estandar-devsecops
description: "Aplica el estándar DevSecOps v2 a un repositorio (nuevo o desactualizado): ejecuta bootstrap-repo.sh, verifica el stack real, adapta el workflow y el manifiesto .devsecops.yml, valida con actionlint y entrega la lista de secretos y variables pendientes. Usar cuando se cree un repositorio, se migre uno desde la política v1 (CI_CD_POLICIES.md, deploy.sh v1, AGENTS.md) o se pida \"aplicar/actualizar el estándar\"."
---

# Aplicar el estándar DevSecOps a un repositorio

Procedimiento para Claude Code. Trabaje en una rama `chore/estandar-devsecops`; no toque `main` directamente. Al terminar, presente el PR al titular con un botón (`AskUserQuestion`) y, solo con su autorización por PR, apruebe con la segunda cuenta (`GH_CONFIG_DIR` del proyecto, nunca `gh auth switch`) y fusione según el §4 de `~/.claude/rules/security-rules.md` (reglas de seguridad del titular; si el archivo no existe en esta máquina, aplique igual estas condiciones): CI requerido en verde, sin `--admin` y con constancia de quién autorizó. Sin ese botón no fusiona. Todo en español formal, sin voseo.

## 0. Contexto que debe reunir antes de ejecutar nada

1. Ruta local del estándar: `/home/andres-alberdi/SeguridadGeneral` (confírmela con `ls /home/andres-alberdi/SeguridadGeneral/03-scripts/bootstrap-repo.sh`; si no existe, búsquela en la máquina y, solo si no aparece, pregúntela con botones (`AskUserQuestion`)).
2. Lea `/home/andres-alberdi/SeguridadGeneral/00-gobernanza/01-politica-cicd-devsecops.md` (secciones 4 y 12: fases y mapeo v1 → v2) y `/home/andres-alberdi/SeguridadGeneral/02-pipelines/README.md`.
3. Determine el **stack real** inspeccionando el repositorio, no preguntando:
   - `package.json` + `firebase.json` → `node-firebase`
   - `requirements.txt`/`pyproject.toml` + `Dockerfile` (+ referencias a Cloud Run) → `python-cloudrun`
   - `package.json` + `Dockerfile` (+ referencias a Cloud Run) → `node-cloudrun` (usa `ci-multicloud.yml`; el manifiesto sale con `acceso: iam`, cámbielo a `publico` si la API es pública con autenticación de aplicación). El estándar no tiene `ci-node-cloudrun.yml`: si el repositorio trae uno propio (una adaptación de `ci-python-cloudrun.yml` anterior a este stack), no lo reemplace sin preguntar con botón; el workflow que manda es el de `vars.WORKFLOW_PRODUCCION`
   - `Dockerfile` + task definition / referencias a ECS/ECR → `aws-ecs`
   - `*.tf` con provider `oci` o referencias a Resource Manager → `oci-terraform`
   - Varios de los anteriores en subdirectorios → `multicloud`
   - Nada que desplegar (solo documentación, scripts o herramientas de consulta, sin `Dockerfile`, `firebase.json` ni `*.tf`) → `solo-ci`: calidad y seguridad sin despliegue, sin identidad federada ni variables de nube. No fuerce uno de los stacks que despliegan.
4. Determine el **modo**: `gh repo view --json visibility,owner` → público = A; privado en organización con GHAS (`vars.GHAS_ENABLED` o licencia confirmada por el propietario) = B; privado sin licencias = B0. Si no puede confirmar B, use B0 y anótelo como pendiente.
5. Detecte restos de la política v1: `CI_CD_POLICIES.md`, `ci-cd-pipeline.yml`, `deploy.sh` v1 (busque `[1/4]` y `snyk test`), un `AGENTS.md` con reglas de la v1, rama `staging`. Anote qué hay para la migración. Un `AGENTS.md` que genera una herramienta (por ejemplo `next dev`, que lo regenera; su texto lo dice) no es resto de la v1: se conserva.

## 1. Ejecutar el bootstrap

```bash
/home/andres-alberdi/SeguridadGeneral/03-scripts/bootstrap-repo.sh --stack <stack> --modo <A|B|B0> --ruta-estandar /home/andres-alberdi/SeguridadGeneral
```

- Responda las preguntas con datos reales del proyecto (nombre, proyectos de staging/prod, URLs); si no los conoce, use los valores por defecto y márquelos como "a confirmar" en el informe.
- Si el repositorio ya tenía `deploy.sh`, `CLAUDE.md` o `.devsecops.yml`, el script los conserva. Compare con la versión del estándar (`diff`) y resuelva con botón (`AskUserQuestion`) si reemplazar (`--sobrescribir`) o fusionar ambas versiones.
- No ejecute el script con `--sin-gh` salvo que la persona elija, con botón (`AskUserQuestion`), no hacer cambios remotos; si `gh` no está autenticado, indíquelo.

## 2. Revisar y adaptar lo generado

1. **`.devsecops.yml`**: verifique `ruta` de cada componente, `stack`, `proveedor`, `proyecto`, `url`, `servicio`/`region`/`cluster`/`repositorio` según proveedor. Valide el YAML: `python3 -c "import yaml,sys; yaml.safe_load(open('.devsecops.yml'))"`.
2. **Workflow del stack** (`.github/workflows/ci-<stack>.yml`; el de `vars.WORKFLOW_PRODUCCION`: `ci-<stack>.yml`, salvo node-cloudrun, que usa `ci-multicloud.yml`): ajuste los nombres de scripts (`npm run lint`, `npm test`, `pytest`), las rutas de componentes (monorepo) y las variables (`vars.GCP_PROJECT_ID_STAGING`, etc.). Conserve los nombres de jobs, `permissions`, `concurrency`, `timeout-minutes` y los pines por SHA. No añada `continue-on-error` a controles.
3. **`CLAUDE.md`**: complete la tabla de comandos con los reales; conserve las reglas obligatorias íntegras. Si existía `AGENTS.md`, migre sus reglas específicas del proyecto (por ejemplo, la identidad administradora de Firestore, la ubicación de las pruebas) a la sección "Descripción" o "Convenciones" de `CLAUDE.md` y, si es el de la v1, proponga eliminarlo en el mismo PR. Si lo genera una herramienta o el `CLAUDE.md` del proyecto prohíbe borrarlo, déjelo y no copie su contenido.
4. **Migración v1 → v2** (si aplica): proponga eliminar `ci-cd-pipeline.yml` y `CI_CD_POLICIES.md` (reemplazados), sustituir `deploy.sh` v1 por el v2, y documentar en el PR que la rama `staging` queda deprecada (el merge a `main` despliega staging). No borre la rama remota: eso lo decide la persona con botón (`AskUserQuestion`).
5. **`.gitignore`**: confirme `.deploy-log/`, `.security-reports/`, `.env`, `.env.*`, claves y `tfplan*`.
6. **Permisos de Claude Code**: si no existe `.claude/settings.json`, proponga uno con `permissions.deny` para `Read(./.env)`, `Read(./.env.*)`, `Bash(./deploy.sh prod*)`, `Bash(git push --force*)`.

## 3. Verificar

```bash
actionlint .github/workflows/*.yml
shellcheck -S warning deploy.sh security-local.sh
bash -n deploy.sh security-local.sh
./security-local.sh            # informe en .security-reports/ultimo/resumen.md
./deploy.sh staging --dry-run  # debe llegar a la fase 7 sin errores de manifiesto
```

Si `actionlint` no está instalado, indíquelo y muestre qué hace la instalación: Claude la ejecuta con el botón de Andres (`AskUserQuestion`) (en Linux, `apt install actionlint` si la distribución lo empaqueta, o el binario oficial de GitHub; en macOS, `brew install actionlint`); no entregue sin validar o sin dejar constancia de que no se validó. Corrija todo lo que reporte `actionlint`; los hallazgos de `security-local.sh` se listan en el informe (no bloquean la aplicación del estándar, pero sí el primer despliegue).

## 4. Preparar el PR

- Commit(s) Conventional: `ci: aplicar estándar DevSecOps v2 (<stack>, modo <X>)`, `docs: CLAUDE.md del estándar`, `chore: retirar política v1`.
- Abra el PR con `gh pr create` usando `.github/PULL_REQUEST_TEMPLATE.md`. En el cuerpo incluya el informe de la sección 5.
- No fusione sin el botón de autorización del titular para ese PR (ver arriba); no cree tags; no cambie la visibilidad del repositorio.

## 5. Informe final (obligatorio, en la respuesta y en el PR)

```
# Aplicación del estándar DevSecOps — <repositorio> — <fecha>
Stack: <stack> | Modo: <A|B|B0> (confirmado / supuesto) | Rama: chore/estandar-devsecops | PR: <enlace>

## Archivos creados / modificados / conservados
...

## Verificación
actionlint: <ok | n errores corregidos> · shellcheck: <ok> · security-local.sh: <CRITICAL=n HIGH=n> · deploy.sh --dry-run: <ok>

## Secretos pendientes (por nombre; la sesión principal ejecuta setup-oidc-*.sh con un botón propio de IAM, o un script revisado que toma el valor del gestor por stdin, nunca en argv ni en el chat, con el botón de Andres; si el valor lo escribe Andres, lo carga él en la interfaz de GitHub)
- GCP_WIF_PROVIDER, GCP_SA_DEPLOY_STAGING, GCP_SA_DEPLOY_PROD   (o AWS_ROLE_ARN_*, o OCI_*)

## Variables configuradas / pendientes
...

## Configuración remota
Ruleset main: <creado | ya existía | pendiente (motivo)> · Environments: <pendiente: staging, production con revisores>

## Pendientes y decisiones para el propietario
(se presentan con botón (`AskUserQuestion`))
1. Confirmar modo y visibilidad.
2. Aprobar la eliminación de la política v1 / rama staging.
3. ...
```
