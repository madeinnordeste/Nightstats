# Nightstats

PHP library for Nightscout data analysis (continuous glucose monitoring).

[![PHPUnit](https://img.shields.io/badge/tests-43%20passing-brightgreen)](phpunit.xml)
[![PHP](https://img.shields.io/badge/php-%3E%3D8.3-blue)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## Instalação

```bash
composer require madeinnordeste/nightstats
```

## Uso Básico

```php
<?php

require_once 'vendor/autoload.php';

use Nightstats\Nightstats;
use GuzzleHttp\Exception\GuzzleException;

$nightstats = new Nightstats('https://your-nightscout.fly.dev', 70, 180);

try {
    $result = $nightstats->getStats(14, true);
    print_r($result);
} catch (GuzzleException $e) {
    echo "Erro de conexão: " . $e->getMessage() . "\n";
} catch (RuntimeException $e) {
    echo "Erro na API: " . $e->getMessage() . "\n";
} catch (InvalidArgumentException $e) {
    echo "Erro de dados: " . $e->getMessage() . "\n";
}
```

## Construtor

```php
new Nightstats(string $domain, int $minGlucose = 70, int $maxGlucose = 180, ?Client $httpClient = null)
```

| Parâmetro | Tipo | Padrão | Descrição |
|-----------|------|--------|-----------|
| `$domain` | `string` | — | URL base do Nightscout (ex: `https://my-nightscout.fly.dev`) |
| `$minGlucose` | `int` | `70` | Limite inferior para TIR (mg/dL) |
| `$maxGlucose` | `int` | `180` | Limite superior para TIR (mg/dL) |
| `$httpClient` | `?Client` | `null` | Client HTTP injetável (opcional) |

## Métodos

### `getStats()`

```php
getStats(int $days = 14, bool $includeTreatments = false): array
```

Retorna estatísticas de glicose para o número de dias especificado.

| Parâmetro | Tipo | Padrão | Descrição |
|-----------|------|--------|-----------|
| `$days` | `int` | `14` | Número de dias (deve ser >= 1) |
| `$includeTreatments` | `bool` | `false` | Inclui dados de insulina |

## Estrutura do Retorno

```php
[
    'start' => '2026-03-11',
    'end' => '2026-03-25',
    'days' => 14,
    'glucose' => [
        'values' => [231, 217, 235, ...],
        'stats' => [
            'count' => 317,
            'mean' => 168.66,
            'sd' => 72.71,
            'cv' => 43.11,
            'tir_percent' => 62.46,
            'tbr_percent' => 1.58,
            'tar_percent' => 35.96,
        ],
        'agp' => [
            0 => ['mean' => 88.3, 'p25' => 81.75, 'p50' => 87.5, 'p75' => 91, 'values' => [...]],
            // ... (por hora)
        ],
    ],
    'treatments' => [
        'values' => [6, 16, 12, ...],
        'byDate' => ['2026-03-23' => [7], ...],
        'byHour' => [1 => [6], ...],
    ],
]
```

## Tratamento de Erros

| Exceção | Causa |
|---------|-------|
| `InvalidArgumentException` | Parâmetros inválidos no construtor, dias < 1, ou dados insuficientes |
| `RuntimeException` | Erro HTTP ou API sem dados |
| `GuzzleException` | Erro de conexão |

### Validações

**Construtor:**
- Domain deve ser URL válida
- `minGlucose` > 0 e `maxGlucose` > 0
- `minGlucose` < `maxGlucose`
- `maxGlucose` <= 600 mg/dL

**`getStats()`:**
- `$days` deve ser >= 1

## Estrutura dos Resultados

- **`glucose.values`** — Array de leituras brutas de glicose
- **`glucose.stats`** — Estatísticas gerais (média, desvio padrão, CV, TIR, TBR, TAR)
- **`glucose.agp`** — Perfil Ambulatorial da Glicose por hora (média, P25, P50, P75, valores)
- **`treatments`** — Dados de insulina agrupados por data e hora

## Notas

- O parâmetro `$count` nas requisições API é calculado como `$days * 300` (300 leituras/dia é o padrão do Nightscout)
- O HTTP client pode ser injetado para testing ou configuração customizada

## Testes

```bash
php vendor/phpunit/phpunit/phpunit --configuration phpunit.xml
```

43 testes com 98 assertions.

## Licença

MIT — ver [LICENSE](LICENSE).
