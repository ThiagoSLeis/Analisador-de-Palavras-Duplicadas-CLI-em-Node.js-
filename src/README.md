📊 Analisador de Palavras Duplicadas (CLI em Node.js)

Projeto em Node.js que analisa um arquivo .txt, identifica palavras duplicadas em cada parágrafo e gera um arquivo de resultado com o resumo das ocorrências.

O projeto foi desenvolvido com foco em lógica de programação, manipulação de arquivos, JavaScript moderno (ES Modules) e criação de uma CLI utilizando a biblioteca commander.

🚀 Funcionalidades

📄 Leitura de arquivos .txt

✂️ Separação do texto por parágrafos

🔍 Normalização das palavras (lowercase e remoção de pontuação)

📊 Contagem de palavras repetidas por parágrafo

📝 Geração automática de arquivo de resultado

⚠️ Tratamento de erros (arquivo inexistente, caminho inválido, etc.)

💻 Interface de linha de comando (CLI)

📥 Instalação
1 - Clone o Repositório : git clone https://github.com/seu-usuario/seu-repositorio.git
2 - Entre na pasta do projeto: cd libJS
3 - npm install
4 - Execute o programa: node src/cli.js -t <caminho-do-texto> -d <caminho-da-pasta-destino>
5 - Exemplo: node src/cli.js -t arquivos/texto-kanban.txt -d resultados 