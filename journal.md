# TP 7

## 4.
| Run | Heure | Durée | Lien du run |
| ------- | ----- | ----- | ----------- |
| prévu | 14:30| 2min | — |
| 1er run | 14:31| 25s|https://github.com/MAHEGwendal/TP_CI_CD/actions/runs/48071098474 |
| 2e run | 14:42| 18s | https://github.com/MAHEGwendal/TP_CI_CD/actions/runs/48071098474|

## 5.
```
Cache restored from key: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f
```

```
Cache hit occurred on the primary key setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f, not saving cache.
```

## 6.
```
    strategy:
      matrix: { java: [ '21','25' ] }
      fail-fast: false
```
## 7.
```
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
```
La branche build (25) compile encore quand le réglage est à 25.

## 9.
{"version":"0.1.0-SNAPSHOT"}

## 10.
```Warning: No files were found with the provided path: targot/demo-cicd-*.jar. No artifacts will be uploaded.```
Le job est en orange.


# TP 8

## 1.
| Test | Préparé| Exécuté  | Vérifié|
| ---- | ----------------- | ------------- | ---------------- |
| `parse_reads_the_three_numbers` | La chaîne `"1.4.2"` | `Version.parse("1.4.2")` | `major() == 1`, `minor() == 4`, `patch() == 2` |
| `next_minor_resets_the_patch` | La version `Version.parse("1.4.2")` | `.nextMinor()` | `toString()` vaut `"1.5.0"`  |
| `compare_is_numeric` | Deux versions `1.10.0` et `1.9.0` | `compareTo` entre les deux | Résultat `> 0` : 1.10.0 > 1.9.0 |
| `parse_rejects_garbage` | La chaîne mal formée `"1.4"` | `Version.parse("1.4")` | Une `IllegalArgumentException` est levée |

## 2.

| Moment | Tests | Couverture `Version` | Couverture `App` |
| ------- | ----- | -------------------- | ---------------- |
| étape 2 | 4 | 72 % | 0 % |
| étape 6 | 7 | 77 % | 0 % |
| étape 8 | 10 | 100 % | 0 % |

## 3.

## 4.

## 5.

## 7.
- Prédiction : le build échouera car Version est à 77 % (< 80 %).

```
[INFO] Analyzed bundle 'demo-cicd' with 2 classes
[WARNING] Rule violated for class org.sebsy.cicd.Version: instructions covered ratio is 0.77, but expected minimum is 0.80

[ERROR] Failed to execute goal org.jacoco:jacoco-maven-plugin:0.8.15:check (check) on project demo-cicd: Coverage checks have not been met. See log for details. -> [Help 1]
```

## 8.
- Non couverts : `nextPatch()`, le rejet d'un nombre négatif, le rejet de lettres (`1.x.2`). 3 tests ajoutés.

## 9.
- `mvn -B verify` passe ; le seuil avait déjà refusé à l'étape 7.

## 12.
```
[ERROR] Medium: Comparison of String parameter using == or != in org.sebsy.cicd.App.port(String) [org.sebsy.cicd.App] At App.java:[line 49] ES_COMPARING_PARAMETER_STRING_WITH_EQ
```
- Lien du run : https://github.com/MAHEGwendal/TP_CI_CD/actions/runs/48264403315/job/148166030906?pr=1

## 13.
```
[ERROR] Medium: Comparison of String parameter using == or != in org.sebsy.cicd.App.port(String) [org.sebsy.cicd.App] At App.java:[line 49] ES_COMPARING_PARAMETER_STRING_WITH_EQ
```
L'erreur est bien la même.

## 15.
https://github.com/MAHEGwendal/TP_CI_CD/issues/4

## 18.
La PR va indiquer que le coverage de test ne seras pas atteint et le bouton de fusion seras griser mais disponible.

All checks have failed

No conflict with base branch - Merging can be perfomed automatically

Au final, on peut merge même si les tests ont échoué.


# TP 9

## 1.
```
FROM maven:3.9-eclipse-temurin-25 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B clean package -DskipTests

FROM eclipse-temurin:25-jre-noble
WORKDIR /app
COPY --from=build /app/target/demo-cicd-*.jar app.jar
USER 1000:1000
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## 2.
```
curl.exe -s localhost:8080/health
{"status":"UP"}

curl.exe -s localhost:8080/version
{"version":"0.1.0-SNAPSHOT"}
```

## 3.
| Mesure                                        | Valeur |
| --------------------------------------------- | ------ |
| taille de `demo-cicd:local` (étape 3)         | 443 MB |
| taille de `maven:3.9-eclipse-temurin-25`      | 694 MB |
| contexte avant `.dockerignore` (étape 5)      | 7.398 MB |
| contexte après `.dockerignore`                | 61.44 kB |
| premier build en CI (étape 7)                 | 110 Ko    |
| second build en CI                            | 35.96 Ko     |
| visibilité du paquet à sa création (étape 12) | public |


## 4.

Prédictions :
- modification de `App.java` : première instruction non CACHED = `COPY src ./src` (les couches `COPY pom.xml` et `dependency:go-offline` restent en cache).
- modification de `pom.xml` : première instruction non CACHED = `COPY pom.xml .`, donc `dependency:go-offline` et tout ce qui suit sont rejoués.

Mesure 1 : modification d'une ligne de `App.java`
```
[build 2/6] WORKDIR /app                              CACHED
[build 3/6] COPY pom.xml .                            CACHED
[build 4/6] RUN mvn -B dependency:go-offline          CACHED
[build 5/6] COPY src ./src
[build 6/6] RUN mvn -B clean package -DskipTests
```

Mesure 2 : modification de `pom.xml`
```
[build 2/6] WORKDIR /app                              CACHED
[build 3/6] COPY pom.xml .
[build 4/6] RUN mvn -B dependency:go-offline
[build 5/6] COPY src ./src
[build 6/6] RUN mvn -B clean package -DskipTests
```

## 5.
- avant : 7.398 MB (surtout `target/`, environ 6.8 MB de jars)
- après : 61.44 kB

## 6 & 7.

Test 2ème push.

## 9.
```
curl: (22) The requested URL returned error: 503
Error: /health KO
Error: Process completed with exit code 1.
```

## 10.
https://github.com/MAHEGwendal/TP_CI_CD/pkgs/container/tp_ci_cd


## 11.
Tags présents dans l'onglet Packages :
- `main`

main désignera une autre image après la prochaine fusion sur main : c'est un tag mobile, metadata-action le repose sur chaque nouveau build de la branche. L'image actuelle ne restera joignable que par son digest.

## 12.
Visibilité lue sur la page du paquet : public. Pull sans docker login, puis lancement :
```
docker pull ghcr.io/mahegwendal/tp_ci_cd:main
Digest: sha256:8ea8eb6f68068a20ac0c631173d5962af3502c0f92de2499a5ddbd5d9059c82d
Status: Downloaded newer image for ghcr.io/mahegwendal/tp_ci_cd:main

docker run -d --rm --name tp9-pull -p 8089:8080 ghcr.io/mahegwendal/tp_ci_cd:main
curl localhost:8089/version
{"version":"0.1.0-SNAPSHOT"}
```

# TP 10

## 1.
```
git ls-remote --tags https://github.com/aquasecurity/trivy-action 'v0.36.0*'
a9c7b0f06e461e9d4b4d1711f154ee024b8d7ab8        refs/tags/v0.36.0
ed142fd0673e97e23eac54620cfb913e5ce36c25        refs/tags/v0.36.0^{}
```
La 1ère ligne désigne le commit 

## 2.
| Library | Vulnerability | Severity | Status | Installed Version | Fixed Version | Title |
| ------- | ------------- | -------- | ------ | ----------------- | ------------- | ----- |
| libc-bin | CVE-2026-136270 | HIGH | fixed | 2.39-0ubuntu8.12 | 2.39-0ubuntu8.13 | The OUTPUT_CHARSET environment variable is not sanitized and is passed ... ([avd](https://avd.aquasec.com/nvd/cve-2026-136270)) |
| libc6 | CVE-2026-136270 | HIGH | fixed | 2.39-0ubuntu8.12 | 2.39-0ubuntu8.13 | idem |
| locales | CVE-2026-136270 | HIGH | fixed | 2.39-0ubuntu8.12 | 2.39-0ubuntu8.13 | idem |
  
## 5.
Prédiction : le scan ne repasseras pas en vert 

| Library | Vulnerability | Severity | Status | Installed Version | Fixed Version | Title |
| ------- | ------------- | -------- | ------ | ----------------- | ------------- | ----- |
| libc-bin | CVE-2026-136270 | HIGH | fixed | 2.39-0ubuntu8.12 | 2.39-0ubuntu8.13 | The OUTPUT_CHARSET environment variable is not sanitized and is passed ... ([avd](https://avd.aquasec.com/nvd/cve-2026-136270)) |
| libc6 | CVE-2026-136270 | HIGH | fixed | 2.39-0ubuntu8.12 | 2.39-0ubuntu8.13 | idem |
| locales | CVE-2026-136270 | HIGH | fixed | 2.39-0ubuntu8.12 | 2.39-0ubuntu8.13 | idem |

