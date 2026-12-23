# Anatomia em Pixels

Estúdio de pixel art para vídeos educativos. Explore cinco cenas, ajuste os rótulos e acompanhe a animação quadro a quadro.

## Versão para celular

Baixe [Anatomia-em-Pixels-Mobile.zip](./Anatomia-em-Pixels-Mobile.zip) e extraia os arquivos. Na página do arquivo, use o botão de download.

1. Anexe [Anatomia-em-Pixels-ChatGPT.txt](./Anatomia-em-Pixels-ChatGPT.txt) à conversa.
2. Peça, por exemplo, “Crie um projeto sobre corte de papel. Troque o sexto rótulo por CROSTA e retorne apenas o JSON.”
3. Abra Anatomia-em-Pixels-Mobile.html em um navegador que execute arquivos HTML locais. Cole a resposta em **Importar do ChatGPT** e toque em **Abrir na prévia**.
4. Toque no horário de um rótulo para editar o texto. Salve um quadro em PNG ou exporte o projeto em JSON.

A prévia no celular é silenciosa. O roteiro é uma nota de produção. Para alterar os desenhos e os movimentos, edite o código da cena no computador.

## Versão para computador

Baixe [Anatomia-em-Pixels-PC.zip](./Anatomia-em-Pixels-PC.zip) e extraia o pacote com o código-fonte das duas versões. Abra Studio.html para editar. No Windows, Instalar.cmd pode copiar os arquivos para a pasta Anatomia em Pixels em Documentos.

Para gerar um MP4 com áudio, instale Python 3.10 ou superior, Node.js 22.19 ou superior e FFmpeg com ffprobe. Verifique se os comandos estão disponíveis no PATH. Salve o projeto como pedido.json na pasta de reel.py e execute os comandos nessa pasta.

```sh
python -m pip install -r requirements.txt
python reel.py pedido.json episodio --previa --render local
```

O resultado inclui episodio/episodio.mp4, uma prévia em PNG, os rótulos em SRT e os arquivos editáveis. Para processar vários pedidos, coloque os arquivos JSON na pasta pedidos e execute o comando abaixo.

```sh
python reel.py pedidos episodios --lote --previa --render local
```

Use uma pasta de destino nova. Cada pedido gera uma subpasta. Se um pedido falhar, os outros continuam. Para usar HyperFrames, substitua local por hyperframes. Essa opção pode exigir conexão com a internet.

## Cenas disponíveis

Corte de papel, picada de abelha, queimadura de panela, ralado no joelho e topada no dedinho. As animações simplificam os processos biológicos para fins educativos.

## Desenvolvimento

Execute python testes.py e node teste-studio.cjs para verificar o motor. Depois de alterar uma cena, execute python contexto.py, python studio.py e python mobile.py nessa ordem. O gerador móvel cria a pasta publicacao ao lado da pasta do código.

O projeto inclui código sob [licença MIT](LICENSE). Preserve o aviso de licença ao redistribuir o código.
