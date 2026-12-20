# XENOSAGA V1.1 — código-fonte

Fonte completo da versão V1.1 (versionCode 167), incluindo todas as
modificações feitas sobre a base 5.3:

- Anti-engasgo no motor (compilação assíncrona, bind paralelo de pipelines)
- Naruto: The Broken Bond (55530825): pacote por título (quirks)
- Percentual de velocidade 1%–300% ao vivo (motor + menu na gameplay)
- Perfis de renderização Performance / Performance+ / Precisão
- Escala de resolução 0.5x por eixo (shading rate)
- Resoluções reduzidas 320x240 / 480x360 / 640x360 / 720x405
- Configuração padrão do usuário aplicada na primeira abertura (V1.1)
- Sobre sem card de créditos/licenças; versão exibida nas informações

## Estrutura
- `app/` — frontend Android (Kotlin/Compose)
- `emulator-core/` — motor nativo (C++/Vulkan, base Xendroid+/Xenia)
- `patches/`, `tools/`, `docs/` — patches e ferramentas do projeto

## Observações
- A interface compilada no APK V1.1 foi ajustada via smali a partir desta
  fonte (build Gradle completo exige rede para baixar o AGP); as mudanças
  de interface estão sincronizadas nos arquivos Kotlin correspondentes.
- Licenças originais preservadas (LICENSE, THIRD-PARTY-NOTICES.md).
