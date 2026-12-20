<div align="center">

# 🎮 XENOSAGA

### Emulador de Xbox 360 para Android

**Otimizado para GPU Mali · Desempenho real medido em hardware**

[![Release](https://img.shields.io/github/v/release/kinglost588-droid/XENOSAGA?label=Release&color=blue)](https://github.com/kinglost588-droid/XENOSAGA/releases)
[![Downloads](https://img.shields.io/github/downloads/kinglost588-droid/XENOSAGA/total?label=Downloads&color=brightgreen)](https://github.com/kinglost588-droid/XENOSAGA/releases)
![Android](https://img.shields.io/badge/Android-10%2B-green)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey)
![Vulkan](https://img.shields.io/badge/Vulkan-Mali%20%7C%20PanVK-red)
![License](https://img.shields.io/badge/License-AGPL--3.0-blue)

[**⬇️ Baixar o XENOSAGA.apk**](https://github.com/kinglost588-droid/XENOSAGA/releases/latest)

</div>

---

## 📖 Sobre

O **XENOSAGA** é um emulador de Xbox 360 para Android ARM64, desenvolvido e otimizado para **GPU Mali**, com foco em desempenho real, estabilidade de quadros e jogabilidade fluida em hardware móvel.

Ele dá continuidade ao Xendroid+ / XenDroid e se baseia no [Xenia](https://xenia.jp), com interface redesenhada para celulares, ajustes por jogo e otimizações próprias no motor gráfico.

> [!NOTE]
> O XENOSAGA é um projeto experimental. O desempenho varia conforme o jogo, o dispositivo e o driver da GPU. Alguns títulos funcionam muito bem, outros ainda podem apresentar falhas gráficas ou não iniciar.

## 📱 Testado em hardware real

Medido no **POCO X6 Pro 5G** — Dimensity 8300-Ultra · GPU Mali-G615 MC6 · 12 GB de RAM:

| Jogo | FPS em gameplay |
|---|---|
| Gears of War | 38–40 FPS |
| Naruto: The Broken Bond | 42–45 FPS |

Os FPS divulgados foram medidos no aparelho, sem promessas de desempenho para outros dispositivos.

## ⚡ Desempenho e estabilidade

- **Sistema anti-engasgo** — frame pacing refinado contra travadinhas e oscilações de FPS
- **Cache de shaders e pipelines** com compilação assíncrona
- **Frame Stability** integrado ao motor gráfico
- **Pacote de otimização por título** — ajustes específicos por jogo, sem afetar os demais
- **HUD de desempenho** — FPS, tempo de quadro (ms) e gráfico de estabilidade em tempo real

## 🎨 Renderização

Três perfis reais, implementados no motor gráfico:

| Perfil | Objetivo |
|---|---|
| **Performance** | Maior velocidade de execução, priorizando FPS |
| **Performance+** | Alto desempenho preservando a qualidade gráfica original |
| **Precisão** | Máxima fidelidade: efeitos, texturas, iluminação e sombras |

- **Escala de resolução interna** por eixo: 0.5x · 1x · 2x · 3x
- **Resoluções reduzidas**: 320x240 · 480x360 · 640x360 · 720x405
- Filtragem anisotrópica, MSAA, dither, letterbox, widescreen e modo de vídeo configurável

## 🏎️ Velocidade de execução

- **Percentual de velocidade de 1% a 300% ao vivo** — vale na hora, com o jogo rodando, sem reiniciar
- Selo **⚡ Ao vivo** nas configurações
- Ajuste também pelo **menu rápido da gameplay**

## 🕹️ Interface e controles

- Biblioteca de jogos com busca, favoritos e tempo de jogo
- Controles na tela estilo Xbox: analógicos, D-Pad, ABXY, LB/RB, LT/RT, L3/R3 e botão Xbox
- Menu rápido durante a gameplay
- Configurações por categoria, com descrições em português

## ⚙️ Configuração padrão (V1.1)

Escala 1x/1x · vizinho mais próximo · anisotrópica e antisserrilhado desligados · widescreen ligado · modo de vídeo 1280x720 · Frame Stability ligado · trava de 30 FPS e VSync ligados · renderização em **Precisão**.

## 📋 Requisitos

| Item | Mínimo |
|---|---|
| Android | 10 ou superior |
| Processador | ARM64 (arm64-v8a) |
| GPU | Vulkan (otimizado para Mali; Adreno suportado) |
| RAM | 8 GB recomendado |

## 💻 Código-fonte

Os arquivos do código-fonte estão neste repositório. Pastas grandes foram enviadas como ZIP.

## 🙏 Créditos e licença

Baseado no **Xendroid+** (phformer0), continuação do **XenDroid**, sobre o **Xenia**.

Distribuído sob a licença **AGPL-3.0**, com créditos e avisos de terceiros preservados.
