# Urban Grocers: Testes de API

Projeto de testes de API do **Urban Grocers**, aplicativo de compras de mercado, desenvolvido durante o bootcamp de QA da TripleTen. O foco foi validar duas funcionalidades novas do backend: montagem de kits de produtos e cálculo do custo de entrega.

## Objetivo

Projetar checklists de testes a partir dos requisitos e da documentação da API, executá-los e registrar os bugs encontrados.

## Escopo

- `POST /api/v1/kits/{id}/products`: adicionar produtos a um kit (limite de 30 itens na lista de produtos)
- `POST /order-and-go/v1/delivery`: verificar a disponibilidade e o custo da entrega pelo serviço Order and Go (tempo de entrega, quantidade e peso dos produtos)

## Resultados

| Endpoint | Casos de teste | Aprovados | Reprovados |
|---|---|---|---|
| Kits | 26 | 7 | 19 |
| Entrega | 43 | 18 | 25 |
| **Total** | **69** | **25** | **44** |

Os bugs foram registrados no Jira (IDs P4-1 a P4-44).

### Exemplos de bugs encontrados

**Kits**
- Valores inválidos em `id` e `quantity` (nulo, vazio, texto, caracteres especiais, número muito longo) retornam `500 Internal Server Error` em vez de `400 Bad Request`
- A API aceita (`200`) requisições sem o parâmetro `id`, sem body, com lista de produtos vazia e com valores negativos

**Entrega**
- Tempo de entrega 7 retorna entrega possível, e o valor 23 é aceito (limites incorretos)
- Peso 3,1 retorna custo de entrega menor que o esperado, e o peso 6,1 não cobra o valor adicional do cliente
- Quantidade de produtos 0 ou negativa, peso 0 ou negativo e parâmetros nulos, vazios, ausentes ou com texto são aceitos com `200`

## Técnicas e Ferramentas

- **Técnicas de design de teste:** classes de equivalência, análise de valores-limite, testes positivos e negativos
- **Testes de API:** Postman
- **Gestão de bugs:** Jira
- **Documentação:** Google Sheets
- **Referências:** requisitos de backend e documentação da API (apiDoc)

## Conteúdo do Repositório

- `Urban_Grocers_Casos_de_Teste_API.xlsx`: casos de teste com dados enviados, resultado esperado, resultado real e status (abas Kits e Entrega)

## O que aprendi

- Aplicar classes de equivalência e valores-limite em parâmetros de API
- Validar códigos de resposta HTTP e o corpo das respostas
- Testar regras de negócio de cálculo (faixas de peso, quantidade e tempo)
- Escrever casos de teste com dados específicos (valores exatos no corpo da requisição)
- Registrar bugs de API de forma clara, com método, endpoint e dados enviados

## Melhorias Possíveis

- Automatizar os testes de API (por exemplo, com Python e Requests)
- Criar coleções do Postman com variáveis e testes automáticos
- Incluir testes de autorização e de desempenho

