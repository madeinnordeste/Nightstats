# Plano de Melhorias — Nightstats

## Visão Geral

Análise do codebase `madeinnordeste/nightstats` identificou melhorias em arquitetura, performance, corretude e qualidade de código. Este documento organiza as melhorias em tarefas priorizadas.

---

## Tarefas

### 🔴 Tarefa 1 — Injeção de Dependência do Client HTTP

**Problema**: O `GuzzleHttp\Client` é instanciado internamente com `new Client()` no construtor. Isso impede injeção de dependência e obriga os testes a usarem `ReflectionClass` para injetar mocks.

**Ações**:
- Adicionar parâmetro opcional `?Client $httpClient` no construtor
- Se `null`, criar instância padrão `new Client()`
- Atualizar testes para injetar o mock via construtor, removendo `ReflectionClass` para o client

**Arquivos**: `src/Nightstats.php`, `tests/NightstatsTest.php`

---

### 🔴 Tarefa 2 — Eliminar Chamadas Redundantes de `getDateRange`

**Problema**: `getDateRange($days)` é chamado até 3 vezes por execução de `getStats()`: uma vez em `getStats()`, outra em `fetchGlucoseData()`, e outra em `fetchTreatmentsData()`.

**Ações**:
- Calcular o range uma vez em `getStats()`
- Passar `$start` e `$end` como parâmetros para `fetchGlucoseData()` e `fetchTreatmentsData()`
- Remover chamadas internas de `getDateRange()` dessas funções

**Arquivos**: `src/Nightstats.php`

---

### 🔴 Tarefa 3 — Validar Parâmetro `$days` em `getStats`

**Problema**: `getStats(int $days)` não valida `$days`. Se `$days <= 0`, o cálculo `$count = $days * 300` produz resultados inesperados na API.

**Ações**:
- Adicionar validação: `$days` deve ser >= 1
- Lançar `InvalidArgumentException` se inválido

**Arquivos**: `src/Nightstats.php`

---

### 🔴 Tarefa 4 — Corrigir Ordem de Verificação em `fetchData`

**Problema**: `fetchData()` lê o corpo da resposta **antes** de verificar o status code. Isso desperdiça processamento em respostas de erro (500, 404, etc.).

**Ações**:
- Verificar `getStatusCode()` antes de chamar `getBody()->getContents()`
- Manter `GuzzleException` catch apenas para erros de conexão

**Arquivos**: `src/Nightstats.php`

---

### 🔴 Tarefa 5 — Otimizar `calculateStatistics` para Passo Único

**Problema**: `calculateStatistics()` itera sobre `$values` três vezes com `array_filter` (para TIR, TBR, TAR).

**Ações**:
- Substituir os 3 `array_filter` por um único `foreach` que contabiliza TIR/TBR/TAR simultaneamente

**Arquivos**: `src/Nightstats.php`

---

### 🟡 Tarefa 6 — Substituir `strtotime` por `DateTimeImmutable`

**Problema**: `strtotime()` é chamado duas vezes por item em `extractGlucoseData` e `extractTreatmentsData` para extrair data e hora. `DateTimeImmutable::createFromFormat` é mais confiável e performático.

**Ações**:
- Criar helper privado que parseia `dateString`/`sysTime` uma vez
- Retornar `DateTimeImmutable` para reutilização

**Arquivos**: `src/Nightstats.php`

---

### 🟡 Tarefa 7 — Adicionar PHPDoc em Todo o Código

**Problema**: Nenhuma documentação PHPDoc existe em métodos, propriedades ou parâmetros.

**Ações**:
- Adicionar PHPDoc em todas as propriedades, construtor e métodos
- Documentar tipos de retorno, parâmetros e exceções lançadas

**Arquivos**: `src/Nightstats.php`

---

### 🟡 Tarefa 8 — Adicionar Testes de Edge Case e Simplificar Testes Existentes

**Problema**: Faltam testes para `$days <= 0`, dados vazios, e URLs com `count`. Testes usam `ReflectionClass` desnecessariamente.

**Ações**:
- Adicionar testes para `$days = 0`, `$days = -1`
- Adicionar teste para dados de glicose vazios (todas entradas inválidas)
- Adicionar teste verificando parâmetro `count` na URL
- Simplificar testes que usam `ReflectionClass` após Tarefa 1

**Arquivos**: `tests/NightstatsTest.php`

---

### 🟢 Tarefa 9 — Corrigir Formatação do README e Documentar Números Mágicos

**Problema**: README tem linhas em branco extras. O número `300` (entradas por dia) não é documentado.

**Ações**:
- Remover linhas em branco extras
- Documentar `$count = $days * 300` no código e no README

**Arquivos**: `README.md`, `src/Nightstats.php`

---

### 🟢 Tarefa 10 — Adicionar `CHANGELOG.md` e `LICENSE`

**Problema**: O projeto não possui `CHANGELOG.md` nem `LICENSE` na raiz.

**Ações**:
- Criar `CHANGELOG.md` com versão inicial
- Adicionar `LICENSE` (MIT recomendado)

**Arquivos**: Novos arquivos na raiz

---

## Critérios de Aceite Gerais

- Todos os 38 testes existentes devem continuar passando
- Testes novos devem passar
- PHPStan/Psalm compatível com tipagem estrita (quando aplicável)
- Nenhuma quebra de API pública (assinatura de métodos compatível)
