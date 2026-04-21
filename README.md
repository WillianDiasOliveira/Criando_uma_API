# Criando uma API de Restaurantes

<h2>📖 Descrição </h2>
<p>Bom dia, boa tarde ou boa noite 👋

Este repositório contém um projeto desenvolvido para estudos em Backend, com foco em Python e boas práticas de desenvolvimento.
O objetivo é aprimorar conhecimentos em lógica, estruturação de código e organização de aplicações.

Fique à vontade para explorar, clonar e contribuir.
Sugestões e melhorias são sempre bem-vindas!</p>

<h2>📖 Descrição do código </h2>
<br>O projeto é dividido em duas partes principais:</br>
Script de organização de dados (app.py)
Este arquivo é responsável por:

Consumir uma API externa contendo dados de restaurantes
Agrupar os dados por nome do restaurante
Criar arquivos .json individuais para cada restaurante

💡 Aqui você trabalha com:

<br>Requisições HTTP (requests)
<br>Manipulação de JSON
<br>Estruturas de dicionário
<br>Escrita de arquivos

🔹 2. API com FastAPI (main.py)

Aqui você cria uma API REST com dois endpoints:

<br>✅ /api/hello</br>
Endpoint de teste
Retorna uma mensagem simples para validar se a API está funcionando</br>
<br>✅ /api/restaurantes/</br>
Retorna todos os restaurantes (sem filtro)
Ou filtra por nome usando query param

Exemplo:
/api/restaurantes/?restaurante=McDonald's</br>
<br>Funcionalidades desse endpoint:</br>
<br>Consome API externa em tempo real
<br>Filtra dados por restaurante
<br>Retorna apenas:
<br>Item.
<br>Preço.
<br>Descrição.

<h2>⬇️ Print do Resultado</h2>
<img width="1115" height="122" alt="image" src="https://github.com/user-attachments/assets/d853600f-9917-443d-b6da-742d68169637" />
<img width="1117" height="386" alt="image" src="https://github.com/user-attachments/assets/bf933730-19cb-4534-8f41-2d4f788bad58" />
<img width="1125" height="385" alt="image" src="https://github.com/user-attachments/assets/06b8582c-b911-43c9-bde2-8f12486ec82e" />


<h2>⚙️ Funcionalidades</h2>
📡 Consumo de API externa
<br>🔍 Filtro de restaurantes por nome
<br>📂 Geração de arquivos JSON separados
<br>🚀 Criação de API REST com FastAPI
<br>🧾 Retorno de dados estruturados

<h2>🖥️ Como Executar</h2>

1️⃣ Instalar dependências
<br>pip install -r requirements.txt</br>

2️⃣ Rodar o script de geração dos JSONs
<br>python app.py</br>

3️⃣ Subir a API
<br>uvicorn main:app --reload</br>

4️⃣ Acessar no navegador
<br>http://127.0.0.1:8000/docs</br>

<h2>🖥️ Tecnologias</h2>
                   
<div align="left">
<img width="50" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/python.png" alt="Python" title="Python"/>
  <img width="50" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/fastapi.png" alt="FastAPI" title="FastAPI"/>
</div>
