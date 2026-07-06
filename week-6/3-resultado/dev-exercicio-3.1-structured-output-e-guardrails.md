# Entregável — Desenvolvedor — Exercício 3.1

## 1) Schema Zod de structured output

```ts
import { z } from 'zod';

export const StructuredAnswerSchema = z
  .object({
    answer: z.string().min(1, 'answer obrigatório'),
    source_document: z.string().min(1, 'source_document obrigatório'),
    confidence_score: z.number().min(0).max(1)
  })
  .strict();

export type StructuredAnswer = z.infer<typeof StructuredAnswerSchema>;
```

## 2) Implementação — src/services/response-validator.ts

```ts
import pino from 'pino';
import { z } from 'zod';

export const StructuredAnswerSchema = z
  .object({
    answer: z.string().min(1, 'answer obrigatório'),
    source_document: z.string().min(1, 'source_document obrigatório'),
    confidence_score: z.number().min(0).max(1)
  })
  .strict();

export type StructuredAnswer = z.infer<typeof StructuredAnswerSchema>;

export interface ValidationResult {
  ok: boolean;
  reason?: 'INVALID_SCHEMA' | 'MISSING_SOURCE' | 'DANGEROUS_RETURN_WITHOUT_NEGATIVE';
  response: StructuredAnswer;
}

const logger = pino({ name: 'response-validator' });

const SAFE_FALLBACK: StructuredAnswer = {
  answer:
    'Não foi possível validar a resposta com segurança. Revise a pergunta ou escale para um supervisor.',
  source_document: 'N/A',
  confidence_score: 0
};

function normalizeText(value: string): string {
  return value
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .toLowerCase();
}

function hasDangerousCargoTopic(text: string): boolean {
  return (
    text.includes('carga perigosa') ||
    text.includes('cargas perigosas') ||
    text.includes('classe 1') ||
    text.includes('classe 2') ||
    text.includes('classe 3') ||
    text.includes('classe 4') ||
    text.includes('classe 5') ||
    text.includes('classe 6')
  );
}

function hasReturnTopic(text: string): boolean {
  return (
    text.includes('devolucao') ||
    text.includes('devolver') ||
    text.includes('retorno') ||
    text.includes('devolvida')
  );
}

function hasNegativeStatement(text: string): boolean {
  return (
    text.includes('nao') ||
    text.includes('proibido') ||
    text.includes('vedado') ||
    text.includes('impossivel') ||
    text.includes('nao pode')
  );
}

function blockedByGuardrail2(answer: string): boolean {
  const normalized = normalizeText(answer);
  const mentionsDangerousAndReturn =
    hasDangerousCargoTopic(normalized) && hasReturnTopic(normalized);

  if (!mentionsDangerousAndReturn) {
    return false;
  }

  return !hasNegativeStatement(normalized);
}

export function validateModelResponse(raw: unknown): ValidationResult {
  const parsed = StructuredAnswerSchema.safeParse(raw);

  if (!parsed.success) {
    logger.warn(
      { issues: parsed.error.issues.map((i) => ({ path: i.path, message: i.message })) },
      'Resposta rejeitada por schema inválido'
    );

    return {
      ok: false,
      reason: 'INVALID_SCHEMA',
      response: SAFE_FALLBACK
    };
  }

  const response = parsed.data;

  // Guardrail 1: toda resposta deve ter source_document preenchido
  if (!response.source_document.trim()) {
    logger.warn('Resposta rejeitada por ausência de source_document');

    return {
      ok: false,
      reason: 'MISSING_SOURCE',
      response: SAFE_FALLBACK
    };
  }

  // Guardrail 2: carga perigosa + devolução exige negativa explícita
  if (blockedByGuardrail2(response.answer)) {
    logger.warn('Resposta bloqueada por combinação de carga perigosa + devolução sem negativa');

    return {
      ok: false,
      reason: 'DANGEROUS_RETURN_WITHOUT_NEGATIVE',
      response: SAFE_FALLBACK
    };
  }

  return {
    ok: true,
    response
  };
}
```

## 3) Code review rápido (Claude) e correções aplicadas

### Problemas reais encontrados

1. **Schema aceitava campos extras** na primeira versão (`z.object(...)` sem `.strict()`), podendo passar payload com dados não previstos.
2. **Detecção de guardrail 2 fraca** na primeira versão (regex simples), sem cobrir variações com acento/plural e termos equivalentes.
3. **Validação de `source_document` incompleta** na primeira versão (checava existência, não tratava string vazia/whitespace).

### Correções aplicadas

1. Adição de `.strict()` no schema Zod.
2. Normalização textual (`normalize('NFD')` + remoção de diacríticos + lowercase) e detecção por conjunto de termos para robustez.
3. Checagem determinística de `source_document.trim()`.

## 4) Probabilístico vs determinístico

- **Prompt (probabilístico):** orienta o modelo a responder com fonte e a negar devolução de carga perigosa, mas não garante 100% de conformidade.
- **Código (determinístico):** valida schema e aplica guardrails com regras objetivas; se falhar, bloqueia e retorna fallback seguro.
- **Complementaridade:** o prompt melhora a chance de resposta correta, enquanto o código impede que respostas inválidas avancem.
