# Próximos passos — endpoints

## Contexto

Análise dos endpoints atualmente expostos vs. o que o desafio sugere e o que a UX de teste pede. Os endpoints listados em "Concluído" foram os identificados como lacunas durante uso real (impossível popular saldo via API, impossível listar/descobrir IDs sem login). Os blocos MÉDIA / BAIXA / Fora de escopo seguem em aberto.

## Concluído (2026-05-08)

### POST /api/v1/users/{user_id}/deposit ✅
Implementado em `DepositUseCaseImpl`. Body: `{ "value": <BigDecimal positivo> }`. Reusa `userRepository.updateBalanceWithPlusOperation`. Retorna 200 com `user_id`, `new_balance`, `deposited_at`; 400 para validação / UUID inválido; 404 se usuário não existir. **⚠️ Em aberto:** hoje não há restrição por tipo — `MERCHANT` também pode depositar; confirmar regra de negócio.

### GET /api/v1/users (paginado) ✅
Implementado em `ListUsersUseCaseImpl`. Query params: `page` (default 0), `size` (default 20), `sort=campo,asc|desc` (default `fullName,asc`). Resposta `PageResponse<UserSummaryResponse>` com `content/page/size/total_elements/total_pages/last`. Itens só expõem `id`, `full_name`, `type`. Não há filtro por `type` ainda — adicionar se virar necessidade real.

### GET /api/v1/users/{user_id} ✅
Implementado em `GetUserByIdUseCaseImpl`. Resposta `UserResponse` (sem `password`) inclui `balance`. 400 para UUID inválido, 404 se não existir.

## Prioridade MÉDIA

### GET /api/v1/users/{user_id}/transactions (paginado)
Histórico de transações enviadas e recebidas pelo usuário. README marca como fora de escopo, mas é o complemento natural do endpoint de transfer e usaria os índices `idx_transactions_from_user` / `idx_transactions_target_user` que já foram criados em `V3__create_transactions_indexes.sql`.

- Query params: paginação + opcionalmente `direction=SENT|RECEIVED|ALL`.

### GET /api/v1/users/me
Dados do usuário autenticado (lê `sub` do JWT). Alternativa elegante a "preciso descobrir meu próprio ID após login". Depende de `SecurityFilterChain` real estar ativa — hoje todos os endpoints estão abertos, então este endpoint só faz sentido depois que JWT for enforced.

## Prioridade BAIXA

### GET /api/v1/transactions/{transaction_id}
Detalhe de uma transação específica (idempotente, útil para retry de cliente que perdeu a resposta). Comportamento RESTful padrão; baixo ganho imediato.

### PATCH /api/v1/users/{user_id}
Editar dados do usuário (nome, email, senha). Operacional, não didático.

### DELETE /api/v1/users/{user_id}
Excluir conta — provavelmente lógica (soft-delete com flag `deleted_at`), nunca física, por causa das FKs em `transactions`.

### POST /api/v1/auth/refresh
Renovar JWT antes de expirar. Útil em UI real, não no escopo do desafio.

## Fora de escopo

- **Mensageria** — upgrade arquitetural real, não falta de endpoint.
- **Idempotência por header** (`Idempotency-Key` em transfer) — vale ADR separada se for adicionar.
- **Webhook de notificação reverso** — fora do contrato proposto.
