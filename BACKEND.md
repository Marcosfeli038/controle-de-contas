# Integração com backend (rascunho)

## Schema (PostgreSQL)

```sql
CREATE TABLE usuarios (
  id         BIGSERIAL PRIMARY KEY,
  email      VARCHAR(255) NOT NULL UNIQUE,
  senha_hash VARCHAR(255) NOT NULL
);

-- A conta em si (a "série" que se repete); serieId no front = contas.id
CREATE TABLE contas (
  id         UUID PRIMARY KEY,
  usuario_id BIGINT NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,
  criada_em  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Uma linha por conta e mês. Guarda uma cópia dos dados para que
-- editar um mês não altere o histórico.
CREATE TABLE pagamentos_mensais (
  id             UUID PRIMARY KEY,
  conta_id       UUID NOT NULL REFERENCES contas(id) ON DELETE CASCADE,
  mes_referencia DATE NOT NULL CHECK (EXTRACT(DAY FROM mes_referencia) = 1),
  nome           VARCHAR(80) NOT NULL,
  categoria      VARCHAR(20) NOT NULL CHECK (categoria IN ('Moradia','Serviços','Cartão','Outros')),
  valor_centavos BIGINT   NOT NULL CHECK (valor_centavos > 0),
  dia_vencimento SMALLINT NOT NULL CHECK (dia_vencimento BETWEEN 1 AND 31),
  fixa           BOOLEAN  NOT NULL DEFAULT FALSE,
  pago           BOOLEAN  NOT NULL DEFAULT FALSE,
  pago_em        TIMESTAMPTZ,
  UNIQUE (conta_id, mes_referencia)   -- impede cópia duplicada
);
```

No MySQL: `UUID` → `CHAR(36)`, `BIGSERIAL` → `BIGINT AUTO_INCREMENT`, `TIMESTAMPTZ` → `DATETIME` (em UTC) e chaves estrangeiras com o mesmo tipo da coluna referenciada.

## Endpoints

| storageService | Método e rota | Corpo / resposta |
|---|---|---|
| `listar(mes)` | `GET /api/contas?mes=2026-12` | lista de contas |
| `criar(dados)` | `POST /api/contas` | 201 + conta |
| `atualizar(id, mudancas)` | `PATCH /api/contas/{id}` | conta atualizada |
| `remover(id)` | `DELETE /api/contas/{id}` | 204 (remove só aquele mês) |
| `copiarFixas(de, para)` | `POST /api/contas/copiar-fixas` | `{de, para}` → `{copiadas, ignoradas}` |
| `exportar()` | `GET /api/backup` | JSON completo |
| `importar(backup)` | `PUT /api/backup` | `{total}` |

## Adaptador no front

Substitua `const storageService = localStorageService;` por:

```js
async function api(rota, metodo = 'GET', corpo) {
  const r = await fetch('/api' + rota, {
    method: metodo,
    credentials: 'same-origin',
    headers: corpo ? { 'Content-Type': 'application/json' } : {},
    body: corpo ? JSON.stringify(corpo) : undefined
  });
  if (!r.ok) throw new Error((await r.json().catch(() => ({}))).erro || `Erro ${r.status}`);
  return r.status === 204 ? null : r.json();
}

const storageService = {
  persistente: true,
  CHAVE: null,
  listar: mes => api(`/contas?mes=${encodeURIComponent(mes)}`),
  criar: dados => api('/contas', 'POST', dados),
  atualizar: (id, m) => api(`/contas/${encodeURIComponent(id)}`, 'PATCH', m),
  remover: id => api(`/contas/${encodeURIComponent(id)}`, 'DELETE'),
  copiarFixas: (de, para) => api('/contas/copiar-fixas', 'POST', { de, para }),
  exportar: () => api('/backup'),
  importar: async backup => (await api('/backup', 'PUT', backup)).total
};
```

A API deve responder com os mesmos nomes de campo do front: `id, serieId, mes, nome, valorCentavos, dia, categoria, fixa, pago, pagoEm`.

## No servidor

- Autenticação e filtro por `usuario_id` em todas as consultas, inclusive por `id`.
- Proteção CSRF se usar cookie de sessão.
- Repetir a validação de `Dominio.validar`; definir `pago_em` no servidor.
- Consultas parametrizadas; `copiar-fixas` e `importar` dentro de transação.
- A regra que ignora contas cadastradas à mão (mesmo nome, categoria e dia) precisa ser repetida no servidor; o `UNIQUE` não a cobre.
