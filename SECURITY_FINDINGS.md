# Relatorio de falhas de seguranca

Data: 2026-01-29
Escopo: codigo em `src/`, `prisma/` e configuracoes do projeto.

## Critico

1) Exposicao de hash de senha na criacao de usuario
- Evidencia: `src/modules/users/user.service.ts` retorna `prisma.user.create(...)` sem `select`. O controller retorna o objeto inteiro em `src/modules/users/user.controller.ts`.
- Impacto: hash de senha pode vazar para o cliente, aumentando risco em caso de reutilizacao de senha.
- Correcoes: sempre usar `select` para omitir `password` e campos sensiveis.

## Alto

2) Autenticacao nao valida `isActive` e usuario desativado segue acessando
- Evidencia: `src/modules/auth/auth.service.ts` valida senha mas nao checa `isActive`. `src/middlewares/auth.middleware.ts` apenas valida JWT e nao verifica o status no banco.
- Impacto: usuario desativado continua logando e usando tokens antigos.
- Correcoes: bloquear login quando `isActive=false` e validar `isActive` no middleware.

3) CORS aberto com credenciais
- Evidencia: `src/app.ts` usa `origin: true` com `credentials: true`.
- Impacto: qualquer origem pode enviar requests autenticados se o frontend usar cookies/credenciais, facilitando CSRF e vazamento de dados via navegadores.
- Correcoes: restringir `origin` a dominios confiaveis e avaliar desabilitar `credentials` se nao for necessario.

4) Ausencia de rate limiting e protecao contra brute force
- Evidencia: nao ha limites de tentativas em `/auth/login` ou limites por IP.
- Impacto: facilita ataque de forca bruta e enumeracao de contas.
- Correcoes: adicionar rate limit (ex.: fastify-rate-limit) e atrasos progressivos.

## Medio

5) Falta de validacao estruturada de entrada (schema validation)
- Evidencia: controllers usam `request.body as any` e checagens pontuais. Nao ha schemas ou validacao consistente.
- Impacto: dados malformados, possiveis falhas logicas e respostas 500; aumenta superficie para ataques (ex.: payloads enormes, campos inesperados).
- Correcoes: adicionar schemas (Zod/Joi/TypeBox) e validacao centralizada por rota.

6) Conteudo livre sem sanitizacao (possivel XSS no frontend)
- Evidencia: `notes.content`, `clients.name`, `leads.title` aceitam texto sem sanitizacao e sao devolvidos pela API.
- Impacto: se o frontend renderizar sem escapar, pode ocorrer XSS persistente.
- Correcoes: sanitizar no backend ou garantir escape no frontend; definir limites de tamanho.

7) Falta de verificacao de existencia/estado do usuario no middleware
- Evidencia: `auth.middleware.ts` nao verifica se usuario existe no banco, apenas usa o token.
- Impacto: tokens validos continuam funcionando mesmo se usuario removido.
- Correcoes: buscar usuario por `sub`, validar `isActive` e, opcionalmente, `companyId`.

## Baixo

8) Padroes de senha nao definidos
- Evidencia: nao ha validacao de tamanho/complexidade em `createUser`/`createEmployee`.
- Impacto: senhas fracas aumentam risco de comprometimento.
- Correcoes: politicas minimas e validacao no backend.

9) Respostas de erro inconsistentes e genericas
- Evidencia: varios `throw new Error(...)` podem virar 500 sem padronizacao de mensagem.
- Impacto: dificulta monitoramento e pode expor detalhes dependendo da configuracao.
- Correcoes: padronizar erros e mensagens; usar handler global.

## Observacoes
- Este relatorio e baseado no codigo atual. Configuracoes de infra (HTTPS, WAF, reverse proxy) nao foram avaliadas.
