# Plano de sprints para correcao de vulnerabilidades

Data: 2026-01-29

## Sprint 1 — Facil (quick wins)
- Remover `password` das respostas de criacao de usuario (usar `select`).
- Bloquear login para usuarios com `isActive=false`.
- Validar `isActive` e existencia do usuario no `auth.middleware`.
- Definir politica minima de senha (tamanho minimo).
- Padronizar mensagens de erro com handler global simples.

## Sprint 2 — Medio
- Implementar validacao de entrada por rota (Zod/TypeBox/Joi) para body/params/query.
- Adicionar limites de tamanho (payload) e limites por campo (ex.: `notes.content`).
- Revisar CORS: restringir `origin` aos dominios do frontend e avaliar `credentials`.
- Criar logs de seguranca para tentativas de login mal sucedidas.

## Sprint 3 — Dificil
- Implementar rate limiting com politicas por IP/usuario e backoff progressivo.
- Adicionar mecanismos de revogacao de token (ex.: `tokenVersion` no usuario ou blacklist).
- Introduzir verificacoes de sessao/empresa mais rigorosas (ex.: `companyId` ativo e correspondente ao token).
- Rever estrategia de sanitizacao/escape de conteudo para evitar XSS persistente (backend + frontend).

## Criterios de aceite (exemplos)
- Nenhuma resposta de API contem `password`.
- Usuario `isActive=false` nao consegue logar e nao acessa rotas autenticadas.
- Todas as rotas possuem schema validation de entrada.
- CORS bloqueia origens nao autorizadas.
- Rate limit ativo em `/auth/login` e endpoints criticos.
