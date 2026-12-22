
# Lab 1 — API REST no Cloud Shell

## Identificação

- **Disciplina:** Computação em Nuvem
- **Atividade:** Módulo 4.2 — API REST no Cloud Shell
- **Identificador:** aluno-7030

## Objetivo

Desenvolver uma API REST utilizando Python e Flask no Google Cloud Shell, aplicando os conceitos de sistemas distribuídos, comunicação HTTP, versionamento de código e observabilidade.

O projeto foi desenvolvido conforme a Prática Guiada 2 (Lab 1), disponibilizada no Módulo 2 da disciplina.

## Tecnologias utilizadas

- Python
- Flask
- Google Cloud Shell
- Git
- GitHub
- curl

## Funcionalidades da API

| Método | Endpoint | Funcionalidade | Retorno HTTP |
|---|---|---|---|
| GET | `/health` | Verificar a disponibilidade da API | 200 OK |
| PUT | `/itens/<item_id>` | Inserir ou substituir um item válido | 200 OK |
| PUT | `/itens/<item_id>` | Rejeitar uma requisição sem o campo obrigatório `nome` | 400 Bad Request |

## Como executar o projeto

### 1. Configurar o ambiente virtual

```bash
python3 -m venv venv
source venv/bin/activate
pip install flask
```

### 2. Executar a aplicação

```bash
python3 app.py &
```

A aplicação estará disponível na porta 8080.

## Validação da API

### Teste 1 — Verificação de disponibilidade

```bash
curl -v http://localhost:8080/health
```

**Retorno HTTP 200 OK:**

```json
{"aluno_id":"aluno-7030","status":"ok"}
```

### Teste 2 — Requisição PUT válida

```bash
curl -v -X PUT http://localhost:8080/itens/1 -H "Content-Type: application/json" -d '{"nome":"Sensor-A"}'
```

**Retorno HTTP 200 OK:**

```json
{"id":"1","nome":"Sensor-A"}
```

### Teste 3 — Requisição PUT inválida

```bash
curl -v -X PUT http://localhost:8080/itens/aluno-7030 -H "Content-Type: application/json" -d '{}'
```

**Retorno HTTP 400 Bad Request:**

```json
{"erro":"campo 'nome' obrigatorio"}
```

## Observabilidade em sistemas distribuídos

Retornar HTTP 400 em vez de HTTP 200 permite distinguir requisições inválidas de operações bem-sucedidas. Essa diferenciação facilita o monitoramento de logs, métricas e taxas de erro, auxiliando na identificação de falhas de integração e de contrato entre serviços.

Retornar HTTP 200 indevidamente mascararia essas falhas e comprometeria a observabilidade do sistema.

## Estrutura do repositório

- `app.py`: código-fonte da API REST.
- `.gitignore`: configuração para evitar o versionamento de arquivos desnecessários ou sensíveis.
- `README.md`: documentação do projeto.

## Considerações

A API não depende de sessões de usuário para processar as requisições. Os itens são armazenados temporariamente em memória, sem persistência em banco de dados.

Todos os testes foram realizados utilizando dados simulados, sem inclusão de chaves, senhas ou tokens no código-fonte.

## Referência

SILVA, Emely. Módulo 2 — Arquiteturas Distribuídas, Versionamento e APIs REST. Disciplina de Computação em Nuvem. Prática Guiada 2 — Lab 1, páginas 2 e 3.
