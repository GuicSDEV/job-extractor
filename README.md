# Job Extractor

Script em Python que lê anúncios de vagas em texto, usa um LLM (API da Anthropic) para transformar cada um em JSON e mostra quais tecnologias aparecem mais.

Criei o projeto para descobrir o que as vagas de estágio em IA e software realmente pedem.

## Como funciona

1. `chat.py` lê todos os arquivos `.txt` de uma pasta (um por vaga)
2. Envia cada vaga ao modelo, com um prompt que define o formato da resposta
3. Converte as respostas e, se você quiser, salva tudo em `resultado.json`
4. `analise.py` conta as tecnologias e mostra as 10 mais pedidas

## Como rodar

Você precisa de Python 3.10+ e de uma chave da API da Anthropic.

```bash
git clone https://github.com/GuicSDEV/job-extractor.git
cd job-extractor
python3 -m venv .venv
source .venv/bin/activate
pip install anthropic python-dotenv
```

Crie um arquivo `.env` na raiz do projeto:

```
ANTHROPIC_API_KEY=sua_chave
```

Extraia os dados. Quando o script pedir a pasta, digite `vagas`. Para salvar, responda `sim`:

```bash
python chat.py
```

Gere o ranking. Quando o script pedir o arquivo, digite `resultado.json`:

```bash
python analise.py
```

## Exemplo de saída

Uma das vagas em `resultado.json`:

```json
{
  "company": null,
  "role": "Software Intern",
  "remote": false,
  "location": "Mountain View, CA",
  "stack": ["Python", "C++"],
  "salary_min": null,
  "salary_max": null,
  "currency": null,
  "period": null
}
```

Início do ranking com as 3 vagas de exemplo:

```
[('python', 2), ('pytorch', 1), ('vs code', 1), ('langchain', 1), ...]
```

## Decisões do projeto

- **`null` quando a informação não existe:** o prompt proíbe o modelo de adivinhar salário, local ou empresa.
- **Histórico limpo a cada vaga:** a conversa é reiniciada entre os arquivos, para uma vaga não influenciar a outra.
- **Exemplo no prompt:** incluí uma vaga já resolvida para o modelo seguir o formato.

## Limitações

- São só 3 vagas de exemplo, então o ranking ainda não representa o mercado.
- Se o modelo responder algo que não seja JSON válido, o script para com erro.
- Nomes diferentes da mesma tecnologia são contados separadamente.

## Tecnologias

- Python
- API da Anthropic (Claude Haiku)
- python-dotenv
