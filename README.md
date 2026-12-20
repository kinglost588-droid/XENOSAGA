# XENOSAGA

Emulador de Xbox 360 para Android ARM64, otimizado para GPU Mali (testado no POCO X6 Pro 5G, Mali-G615 MC6).

## Versão atual: V1.1

- Anti-engasgo: frame pacing, cache de shaders/pipelines e compilação assíncrona
- Pacote por título (ex.: Naruto: The Broken Bond) sem afetar outros jogos
- Percentual de velocidade 1%–300% ao vivo, também no menu da gameplay
- Perfis reais de renderização: Performance, Performance+ e Precisão
- Escala de resolução interna 0.5x/1x/2x/3x por eixo
- Resoluções reduzidas: 320x240, 480x360, 640x360 e 720x405
- Configuração padrão ajustada para Mali

## Código-fonte completo

O código-fonte completo da V1.1 (frontend Kotlin/Compose + motor nativo C++/Vulkan, ~648 MB, mais de 70 mil arquivos) excede o limite de envio por snapshot desta integração (2.000 arquivos / 16 MiB de texto por envio, sem binários). Ele é distribuído como pacote ZIP pelo autor; este repositório guarda a documentação e as notas de versão.

## Licença

Baseado em projeto de código aberto; licenças originais preservadas no pacote de código-fonte. Este repositório usa GPL-3.0.
