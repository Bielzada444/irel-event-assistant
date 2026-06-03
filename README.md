# IREL Event Assistant: Um Agente Especializado em auxiliar os funcionários da secretária do Instituto de Relações Internacionais da UnB

Este projeto é um agente de inteligência artificial feito para a atividade do Grupo de Estudos de IA do IEEE CS. O IREL Event Assistent funciona como um um agente de comunicação institucional da UnB. Onde sua prioridade é a clareza, a precisão dos dados e o engajamento da comunidade acadêmica.

## Como Rodar o Projeto

1. Instale as bibliotecas que o projeto precisa usando o comando abaixo no terminal:
   pip install google-genai python-dotenv

2. Crie um arquivo chamado .env na pasta principal do projeto e coloque a sua chave da API do Gemini assim:
   GEMINI_API_KEY=sua_chave_aqui

3. Inicie o agente rodando o comando:
   python agent.py