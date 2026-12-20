<div align="center">

# XENOSAGA

**Emulação de Xbox 360 no Android, otimizada para GPU Mali.**

![Release](https://img.shields.io/badge/Release-XENOSAGA--V1.1-blue)
![Android](https://img.shields.io/badge/Android-10%2B-green)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey)
![Vulkan](https://img.shields.io/badge/Vulkan-Mali%20%7C%20PanVK-red)
![License](https://img.shields.io/badge/License-AGPL--3.0-blue)

**Português (Brasil)**

</div>

---

XENOSAGA é um emulador de Xbox 360 para Android, otimizado e testado no **POCO X6 Pro 5G (Mali-G615 MC6)**. Ele dá continuidade ao Xendroid+ / XenDroid e se baseia no [Xenia](https://xenia.jp), com interface redesenhada para celulares, ajustes por jogo e desempenho medido quadro a quadro em hardware real.

> **Observação**
>
> XENOSAGA é experimental. O desempenho de um jogo depende do jogo, do dispositivo e do driver da GPU: alguns títulos funcionam bem, outros ainda apresentam falhas ou não iniciam.

## Destaques

### Interface e controles
- Biblioteca com busca por nome ou ID do título, favoritos, classificação e tempo de jogo
- Controles na tela configuráveis e suporte a gamepad
- Menu rápido durante a gameplay

### Desempenho
- Anti-engasgo: frame pacing, cache de shaders/pipelines e compilação assíncrona
- Pacote de otimização por título, sem afetar outros jogos
- Percentual de velocidade de 1% a 300% ao vivo, também no menu da gameplay
- Perfis reais de renderização: **Performance**, **Performance+** e **Precisão**
- Escala de resolução interna 0.5x / 1x / 2x / 3x por eixo
- Resoluções reduzidas: 320x240, 480x360, 640x360 e 720x405
- Configuração padrão ajustada para GPU Mali

## Versão atual

**XENOSAGA V1.1** — o nome da atualização aparece nas informações do aplicativo (Sobre); o arquivo do APK é sempre `XENOSAGA.apk`.

## Código-fonte

Os arquivos e pastas do código-fonte da V1.1 estão neste repositório (pastas grandes enviadas como ZIP).

## Créditos e licença

Baseado no Xendroid+ (phformer0), continuação do XenDroid, sobre o Xenia. Licença **AGPL-3.0**; créditos e avisos de terceiros preservados nos arquivos do repositório.
