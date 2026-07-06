# Entregável — Desenvolvedor — Exercício 3.2

## 1) Revisão própria (ANTES do Claude)

### Código analisado (gerado por IA)

```ts
import { app, HttpRequest, HttpResponseInit } from '@azure/functions';

export async function feedbackHandler(
  request: HttpRequest
): Promise<HttpResponseInit> {
  const body = await request.json() as any;

  const feedback = {
    queryId: body.queryId,
    rating: body.rating,
    comment: body.comment,
    attendantEmail: body.attendantEmail,
    timestamp: new Date().toISOString()
  };

  console.log('Feedback recebido:', JSON.stringify(feedback));

  const { CosmosClient } = require('@azure/cosmos');
  const client = new CosmosClient(process.env.COSMOS_CONNECTION_STRING);
  const database = client.database('novatech');
  const container = database.container('feedbacks');

  await container.items.create(feedback);

  return { status: 200, body: 'OK' };
}

app.http('feedback', {
  methods: ['POST'],
  handler: feedbackHandler
});
```

### Problemas identificados e classificação

1. Uso de `as any` em `request.json()` sem validação.
Tipo: Violação do AGENTS.md + bug potencial.

2. Uso de `console.log` em vez de `pino`.
Tipo: Violação do AGENTS.md.

3. Uso de `require` dinâmico para `@azure/cosmos`.
Tipo: Violação do AGENTS.md.

4. `attendantEmail` (dado pessoal) sendo logado no `console.log`.
Tipo: Problema de segurança (exposição de PII).

5. Falta de tratamento explícito para erro de parsing/validação do body.
Tipo: Bug potencial.

6. Falta de validação de variável de ambiente `COSMOS_CONNECTION_STRING`.
Tipo: Bug potencial / confiabilidade operacional.

7. Resposta fixa `200 OK` sem distinção clara entre erro de input e erro interno.
Tipo: Bug potencial / contrato de API fraco.

## 2) Segunda revisão com Claude e comparação

### Pontos que o Claude também apontou

1. `as any` sem Zod.
2. `console.log` em lugar de logger estruturado.
3. `require` dinâmico.
4. Vazamento de dado pessoal via log.
5. Ausência de validação de entrada e de tratamento de erro consistente.

### Pontos adicionais trazidos pelo Claude

1. Recomendação de schema `.strict()` para bloquear campos inesperados.
2. Recomendação de minimizar dados persistidos (evitar salvar e-mail se não for requisito obrigatório).
3. Recomendação de responder com payload JSON padronizado para sucesso/erro.

### Comparação honesta (humano vs Claude)

- Convergência forte nos 4 problemas obrigatórios da rubrica.
- Eu já havia listado também riscos operacionais (env var, status codes), e o Claude reforçou com foco adicional em contrato da API.
- O Claude agregou duas melhorias de governança que eu não tinha detalhado inicialmente: `.strict()` e minimização de dados persistidos.

## 3) Código reescrito (seguindo AGENTS.md)

### Arquivo alvo

`src/functions/feedback/handler.ts`

```ts
import { app, HttpRequest, HttpResponseInit } from '@azure/functions';
import { CosmosClient } from '@azure/cosmos';
import pino from 'pino';
import { z } from 'zod';

const logger = pino({ name: 'feedback-handler' });

const FeedbackInputSchema = z
  .object({
    queryId: z.string().min(1),
    rating: z.number().int().min(1).max(5),
    comment: z.string().trim().min(1).max(2000),
    attendantEmail: z.string().email().optional()
  })
  .strict();

type FeedbackInput = z.infer<typeof FeedbackInputSchema>;

interface FeedbackRecord {
  queryId: string;
  rating: number;
  comment: string;
  timestamp: string;
}

function buildFeedbackRecord(input: FeedbackInput): FeedbackRecord {
  // Política de minimização: não persistir dado pessoal sem necessidade explícita.
  return {
    queryId: input.queryId,
    rating: input.rating,
    comment: input.comment,
    timestamp: new Date().toISOString()
  };
}

function getCosmosClient(): CosmosClient {
  const connectionString = process.env.COSMOS_CONNECTION_STRING;

  if (!connectionString) {
    throw new Error('COSMOS_CONNECTION_STRING não configurada');
  }

  return new CosmosClient(connectionString);
}

export async function feedbackHandler(
  request: HttpRequest
): Promise<HttpResponseInit> {
  try {
    const rawBody: unknown = await request.json();
    const parsed = FeedbackInputSchema.safeParse(rawBody);

    if (!parsed.success) {
      logger.warn(
        { issues: parsed.error.issues.map((i) => ({ path: i.path, message: i.message })) },
        'Payload inválido para feedback'
      );

      return {
        status: 400,
        jsonBody: {
          error: 'Invalid payload'
        }
      };
    }

    const feedback = buildFeedbackRecord(parsed.data);

    const client = getCosmosClient();
    const database = client.database('novatech');
    const container = database.container('feedbacks');

    await container.items.create(feedback);

    logger.info({ queryId: feedback.queryId, rating: feedback.rating }, 'Feedback persistido');

    return {
      status: 201,
      jsonBody: {
        status: 'ok'
      }
    };
  } catch (error) {
    logger.error({ err: error }, 'Falha ao processar feedback');

    return {
      status: 500,
      jsonBody: {
        error: 'Internal server error'
      }
    };
  }
}

app.http('feedback', {
  methods: ['POST'],
  handler: feedbackHandler
});
```
