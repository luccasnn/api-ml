# ⚡ API de Machine Learning — FastAPI

API REST que serve predições de um modelo de Machine Learning em produção, com validação automática de inputs, documentação interativa e resposta em JSON.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luccasnn/api-ml/blob/main/api_ml.ipynb)

## Como foi feito

Um modelo Random Forest foi treinado no dataset Iris e serializado com pickle. O FastAPI cria os endpoints e valida os inputs automaticamente com Pydantic. O uvicorn sobe o servidor e o ngrok expõe a API publicamente sem precisar de hospedagem.

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/` | Status da API |
| POST | `/prever` | Recebe medidas da flor e retorna a espécie |
| GET | `/info` | Informações sobre o modelo |

## Exemplo de uso

**Request:**
```json
POST /prever
{
  "sepal_length": 5.1,
  "sepal_width": 3.5,
  "petal_length": 1.4,
  "petal_width": 0.2
}
```

**Response:**
```json
{
  "classe": "setosa",
  "confianca": 1.0,
  "probabilidades": {
    "setosa": 1.0,
    "versicolor": 0.0,
    "virginica": 0.0
  }
}
```

## Resultados

| Flor | Espécie prevista | Confiança |
|---|---|---|
| Flor 1 | setosa | 100% |
| Flor 2 | versicolor | 98% |
| Flor 3 | virginica | 80% |

## Tecnologias

- Python 3
- FastAPI — framework da API REST
- uvicorn — servidor ASGI
- Pydantic — validação automática de inputs
- scikit-learn — modelo Random Forest
- pickle — serialização do modelo
- ngrok — exposição pública da API

## Como rodar

1. Clique no badge **Open in Colab** acima
2. Crie uma conta gratuita em [ngrok.com](https://ngrok.com) e copie seu authtoken
3. Substitua `SEU_TOKEN_AQUI` pelo seu token
4. Vá em `Runtime > Run all`
5. O link público da API aparecerá no output
6. Acesse `/docs` para a documentação interativa via Swagger

## Resultado

![API de ML](api_ml.png)
