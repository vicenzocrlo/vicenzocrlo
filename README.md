# Olá, eu sou o Vicenzo

**Desenvolvedor back-end Python em formação · IA aplicada (RAG e LLMs) · Indaiatuba, SP**

Estudante de Desenvolvimento de Software Multiplataforma na Fatec Indaiatuba e bolsista de Iniciação Científica (PIBICT/Centro Paula Souza). Construo aplicações com IA sobre back-ends testados.

## Construindo com IA

| Projeto | O que faz | IA nele |
|---|---|---|
| [PIBICT_RAG](https://github.com/WellingtonRoque/PIBICT_RAG) | Assistente que responde dúvidas de candidatos ao Vestibular Fatec usando só documentos oficiais e citando a fonte (documento e página). Em desenvolvimento. | Pipeline RAG próprio em Python, sem LangChain; embeddings locais (BGE-M3 × multilingual-E5, comparados por Recall@5 e MRR); busca híbrida com pgvector; geração com a API do Claude |

No projeto, cuido do back-end, da arquitetura e da parte experimental da pesquisa. Já pronto: ingestão de 7 documentos oficiais (95 páginas, 86 trechos) com testes em pytest. Um achado até aqui: com trechos de 400 palavras, o multilingual-E5 corta 93% deles (limite de 512 tokens), enquanto o BGE-M3 lê todos.

## Outros projetos

- **[backendCrudSpring](https://github.com/vicenzocrlo/backendCrudSpring) + [frontendCrudSpring](https://github.com/vicenzocrlo/frontendCrudSpring)**: API REST em Spring Boot + MySQL consumida por React
- **[web_scraping_infosimples](https://github.com/vicenzocrlo/web_scraping_infosimples)**: scraper em Python do desafio técnico da Infosimples
- **[AGIL](https://github.com/AGIL-PI-FATEC)**: gestão de estoque hospitalar (projeto integrador), no back-end e nos testes
- **[banking_system_python](https://github.com/vicenzocrlo/banking_system_python)**: sistema bancário com POO em Python

## Stack

Python · FastAPI · PostgreSQL · pgvector · pytest · Java · Spring Boot · MySQL · JavaScript · React · Git

## Agora

- IC: fechando a comparação dos modelos de embedding; em seguida, busca híbrida e geração com o Claude
- Aberto a estágio em back-end ou IA aplicada

[LinkedIn](https://www.linkedin.com/in/vicenzo-cirilo/)
