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

