# PixelDentro

**Estúdio de pixel art educativa · Edição de Kami**

Cria pequenos vídeos verticais sobre o corpo humano. Explora cinco cenas, acompanha a animação fotograma a fotograma e adapta os rótulos no telemóvel ou no computador.

| Edição | Ficheiros | O que podes fazer |
| --- | --- | --- |
| Telemóvel | [Descarregar Mobile](https://github.com/KkamiKkami/PixelDentro/raw/refs/heads/main/PixelDentro-Mobile.zip) | Preparar o projeto com o ChatGPT, editar, pré-visualizar e guardar imagens |
| Computador | [Descarregar PC e código-fonte](https://github.com/KkamiKkami/PixelDentro/raw/refs/heads/main/PixelDentro-PC.zip) | Editar cenas, gerar legendas SRT, processar lotes e renderizar MP4 com áudio |

## Começar no ChatGPT móvel

1. Extrai o ZIP Mobile. Anexa [PixelDentro-ChatGPT.txt](https://github.com/KkamiKkami/PixelDentro/raw/refs/heads/main/PixelDentro-ChatGPT.txt) à conversa.
2. Experimenta pedir «Cria um projeto PixelDentro sobre um corte de papel. Muda o sexto rótulo para CROSTA. Devolve apenas o JSON.»
3. Copia a resposta. Abre o ficheiro PixelDentro-Mobile.html num navegador que execute HTML local. Cola o texto em **Importar do ChatGPT** e toca em **Abrir na prévia**.
4. Toca num tempo para editar o rótulo correspondente. Guarda uma imagem ou exporta o JSON para continuares no PC.

O ChatGPT prepara o pedido. O navegador reproduz a prévia sem som. O texto do roteiro serve como nota de produção. Para alterar a geometria ou o movimento da animação, edita a cena no PC. O projeto não requer uma chave de API.

## Produzir o vídeo no computador

Extrai PixelDentro-PC.zip e abre Studio.html para editar. Para renderizar, instala Python 3.10+, Node 22.19+ e FFmpeg com ffprobe. Guarda o JSON como pedido.json na pasta que contém reel.py e executa nessa pasta

```sh
python -m pip install -r requirements.txt
python reel.py pedido.json episodio --previa --render local
```

O resultado inclui episodio/episodio.mp4, uma prévia em PNG, rótulos em SRT e os ficheiros editáveis. Usa uma pasta nova para cada exportação. O README incluído no ZIP explica o modo de lote e a alternativa HyperFrames.

## Cenas

Corte de papel, picada de abelha, queimadura de panela, escoriação no joelho e pancada no dedo do pé. As animações comprimem o tempo e simplificam os processos biológicos para fins educativos.

## Desenvolvimento

O ZIP PC contém o código-fonte completo das duas edições. Executa python testes.py e node teste-studio.cjs para verificar o motor. Para recompilar os editores, executa python studio.py e depois python mobile.py. A pasta publicacao é criada ao lado da pasta do código.

Edição derivada de código sob [licença MIT](LICENSE). Mantém o aviso de licença ao redistribuir.
