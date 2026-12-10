# LiveFace — Detecção Facial em Tempo Real

Detecção e captura facial em tempo real com **Python**, **OpenCV** e **MediaPipe**. Aponte a câmera, veja os rostos detectados ao vivo e capture fotos limpas — prontas para cadastro ou biometria — com um toque no teclado.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE6?style=for-the-badge&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge)

## Funcionalidades

- **Detecção em tempo real:** identificação rápida de rostos com MediaPipe.
- **Captura limpa (clean frame):** as fotos são salvas sem anotações ou caixas delimitadoras sobrepostas.
- **Recorte facial automático:** salva opcionalmente o recorte (*crop*) do rosto com margem de segurança.
- **Interface e HUD:** contador de rostos detectados, monitor de FPS e alertas visuais de confirmação de captura diretamente no vídeo.
- **Controle flexível via CLI:** seleção de câmera, nível de confiança, alcance do modelo e pastas de saída.
- **Prevenção de colisões:** nomenclatura com milissegundos para evitar sobrescrever imagens.

## Tecnologias

| Tecnologia | Versão / detalhe |
| --- | --- |
| Python | 3.8+ |
| [OpenCV](https://opencv.org/) (`opencv-python`) | >= 4.8.0 |
| [MediaPipe](https://developers.google.com/mediapipe) (`mediapipe`) | == 0.10.21 |
| NumPy | >= 1.23.0 |

## Pré-requisitos

- Python 3.8 ou superior
- Webcam (integrada ou USB)

## Instalação

1. Clone o repositório:

   ```bash
   git clone https://github.com/Benevanio/LiveFace.git
   cd LiveFace
   ```

2. Crie e ative um ambiente virtual (recomendado):

   ```bash
   python -m venv .venv
   # No Windows:
   .venv\Scripts\activate
   # No Linux/macOS:
   source .venv/bin/activate
   ```

3. Instale as dependências:

   ```bash
   python -m pip install -r requirements.txt
   ```

> **Nota:** a versão `mediapipe==0.10.21` mantém total compatibilidade com a API `mp.solutions` utilizada no projeto.

## Como executar

### Execução padrão

```bash
python Face.py
```

### Opções de linha de comando

```bash
# Usar outra câmera conectada (índice 1)
python Face.py --camera 1

# Ajustar a confiança mínima de detecção
python Face.py --confidence 0.75

# Modelo de longo alcance (> 2 metros de distância)
python Face.py --model 1

# Definir outra pasta de destino
python Face.py --output-dir fotos_visitantes

# Desativar o salvamento do recorte do rosto
python Face.py --no-crop
```

Para ver todos os parâmetros disponíveis:

```bash
python Face.py --help
```

## Atalhos do teclado

| Tecla | Ação |
| :--- | :--- |
| **S** ou **s** | Captura e salva a imagem limpa e o recorte facial. |
| **Q**, **q** ou **ESC** | Encerra a aplicação com segurança. |

## Armazenamento das imagens

As imagens capturadas são salvas automaticamente no diretório `capturas_faciais/` (ou no caminho informado via `--output-dir`), seguindo o padrão:

- `captura_YYYYMMDD_HHMMSS_mmm.jpg` — imagem completa original, limpa
- `crop_YYYYMMDD_HHMMSS_mmm.jpg` — recorte facial com margem

## Estrutura do projeto

```text
LiveFace/
├── Face.py            # Aplicação completa: detecção, HUD, captura e CLI
├── requirements.txt   # Dependências (OpenCV, MediaPipe, NumPy)
├── LICENSE            # Apache 2.0
└── README.md
```

## Privacidade

O diretório `capturas_faciais/` é ignorado pelo Git: nenhuma foto capturada vai para o repositório. Use as imagens apenas com o consentimento das pessoas fotografadas e em conformidade com a LGPD.

## Como contribuir

Contribuições são bem-vindas! Abra uma *issue* descrevendo a ideia ou o problema e, se quiser, envie um *pull request* com a mudança. Sugestões de melhoria incluem: novos modos de detecção, suporte a vídeo gravado como entrada e testes automatizados.

## Licença

Distribuído sob a licença [Apache 2.0](https://github.com/Benevanio/LiveFace/blob/main/LICENSE).
