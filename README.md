
# Screenshot Speech

> **Leitor automático de slides em tempo real com conversão de imagem para áudio.**

O **Screenshot Speech** é uma ferramenta desenvolvida para tornar apresentações de slides mais acessíveis e dinâmicas. O programa funciona em segundo plano durante a sua apresentação e atua como um narrador automático: toda vez que você avança para um novo slide, ele captura a tela, lê o conteúdo escrito e reproduz em áudio instantaneamente.

## Como Funciona

O pipeline do projeto funciona na seguinte ordem:
1. **Captura:** O sistema detecta a mudança de slide e tira um print (screenshot) da tela atual.
2. **Extração de Texto (OCR):** A imagem é processada e todo o texto contido nela é lido e extraído.
3. **Conversão (TTS - Text-to-Speech):** O texto extraído é transformado em áudio.
4. **Reprodução:** O programa reproduz o áudio automaticamente, narrando o slide para o público.

## Roadmap e Futuras Melhorias

A versão inicial já cumpre o objetivo de ler o conteúdo da tela, mas o plano é evoluir o projeto para se comportar como um verdadeiro apresentador humano. As próximas atualizações incluem:

*  **Integração com Linguagem Natural (NLP):** Em vez de ler o texto de forma robótica, a ideia é que o sistema processe o texto e crie uma fala mais fluida e conectada.
*   **Identificação Inteligente de Hierarquia:** Capacidade de distinguir o que é um **Título**, um **Subtítulo** ou o **Corpo do texto** na imagem, aplicando pausas e entonações diferentes para cada um.
*  **Apresentação Humanizada:** Utilizar vozes neurais avançadas para gerar um tom de voz mais natural, simpático e menos mecânico.

## Tecnologias Utilizadas

*   Linguagem: Python
*   Captura de Tela: PyAutoGUI / Pynput
*   Extração de Texto: PyTesseract 
*   Conversão de Áudio: Edge_tts
