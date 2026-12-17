<div align="center">

# 📊 Dashboard Integrado de Empresas

**Painel em Streamlit para gerir e analisar dados de empresas, consumindo uma API FastAPI com autenticação JWT.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Altair](https://img.shields.io/badge/Altair-gr%C3%A1ficos-1a1b27?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

</div>

## 📌 Sobre

Front-end da [api-integrada-fastapi](https://github.com/Juauvitorsm/api-integrada-fastapi). Depois do login, o usuário navega por abas para consultar dados, ver indicadores e gráficos de negócio, e cadastrar ou editar registros sem tocar no banco.

## ✨ Funcionalidades

- **Login e cadastro** com tokens JWT (access e refresh)
- **7 abas**: Listar, Faturamento, Produtos vendidos, Detalhes de produtos, Avaliações, Insights e Gerenciar
- **Insights** com métricas (`st.metric`) e gráficos Altair: faturamento anual por empresa, nota média, produtos de maior lucro, melhores e piores diretores
- **Gerenciar**: formulários para criar e atualizar empresas, faturamento, produtos e avaliações
- Pronto para **Dev Containers / Codespaces**

## 🏗️ Como se conecta

```mermaid
flowchart LR
    U[Usuário] --> ST[Streamlit<br/>este repositório]
    ST -->|requests + JWT| API[api-integrada-fastapi]
    API --> DB[(PostgreSQL)]
```

## 🚀 Como rodar

```bash
git clone https://github.com/Juauvitorsm/streamlit_integration.git
cd streamlit_integration
pip install -r requirements.txt

# crie um arquivo .env com:
# API_BASE_URL=http://localhost:8000

streamlit run main.py
```

## 🧰 Stack

Python · Streamlit · Pandas · Altair · Requests · python-dotenv

---

<div align="center">

Feito por **João Vitor Sousa Martins** · [LinkedIn](https://www.linkedin.com/in/joao-vitor-sousa-martins/) · [GitHub](https://github.com/Juauvitorsm)

</div>
