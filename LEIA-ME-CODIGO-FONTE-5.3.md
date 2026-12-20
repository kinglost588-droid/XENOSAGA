# XENOSAGA 5.3 — código-fonte

Correspondente ao APK `XENOSAGA-5.3.apk`
(versionName 5.3, versionCode 140, package `saga.xeno.emulator`,
minSdk 29, target/compileSdk 35, somente arm64-v8a, Vulkan).
SHA-256 do APK de referência:
`67a7dc6ed6799337861f7afefd71b8d66c3efd0b8ae2f18d127423825149b7bd`

## Como foi montado (honestidade técnica)

Não havia snapshot arquivado da árvore no dia da 5.3. Este pacote foi
reconstruído em 2026-12-19 a partir da árvore atual (5.3.1) revertendo,
em ordem, os backups pré-versão guardados antes de cada build:
`backup-pre-v531` → `pre-v59` → `pre-v58` → `pre-v57` → `pre-v56` →
`pre-v55` → `pre-v54`, o que devolve os arquivos alterados em
5.4/5.5/5.6/5.7/5.8/5.9/5.3.1 ao estado anterior a cada uma.
Os assets de imagem da fonte (ícones, controle Nova etc.), apagados na
limpeza de 2026-12-19, foram restaurados da lixeira recuperável dessa
limpeza. Fora do pacote: `.git`, `build/`, `.cxx/`, `.gradle/`,
`local.properties`, APKs e chave de assinatura (nenhuma chave incluída;
build novo assina com a chave da máquina que compilar e pode não
instalar por cima do APK 5.3 original).

Este ZIP não foi recompilado após a reconstrução; a verificação feita
foi integridade do ZIP, contagem de arquivos/patches/imagens e
conferência dos arquivos revertidos contra os backups.

## Compilar

Requisitos (detalhe em `BUILD.md`): JDK 21, Android SDK platform 35,
NDK 29.0.14206865, CMake 3.30.3, Gradle 8.11.1 (wrapper incluído),
Python 3, glslang + SPIRV-Tools no host.

```bash
# criar local.properties com sdk.dir=<seu Android SDK> (modelo: local.properties.example)
./gradlew -PxendroidVersionName=5.3 -PxendroidVersionCode=140 :app:assembleRelease
```

Sem os parâmetros `-P`, o versionName/versionCode saem do padrão do
`app/build.gradle`, não 5.3/140.

## Licença / créditos

Base: Xendroid-Plus (phforner0), AGPL — ver `LICENSE` e
`THIRD-PARTY-NOTICES.md`. Créditos legais mantidos; distribuir o APK
exige publicar esta fonte correspondente.
