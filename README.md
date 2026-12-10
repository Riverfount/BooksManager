# Books Manager

| | |
|---|---|
| **Aluno(a)** | Vicente Eduardo Ribeiro Marçal |
| **Turma** | TEC-N-001788/2026 |
| **Opção escolhida** | Proposta própria: controle de acervo e empréstimos de uma biblioteca |
| **Versão atual** | 1.1.0 |

---

## 1. Sobre o projeto

O Books Manager é uma **API REST** para organizar o acervo e os empréstimos de uma biblioteca escolar ou comunitária de pequeno porte. Este repositório contém o back-end (Java + Spring Boot). O front-end é um projeto separado, em React + Tailwind CSS ([`booksmanager-web`](https://github.com/Riverfount/booksmanager-web)), que consome essa API só por HTTP/JSON; as telas da seção 9 são dele.

### 1.1 Problema
Bibliotecas desse porte costumam controlar livros e empréstimos em cadernos, planilhas ou mensagens de WhatsApp. Com isso, é difícil saber quais livros estão disponíveis, quem está com cada exemplar e quais devoluções estão atrasadas. As multas são calculadas à mão e não há histórico confiável do que foi emprestado.

### 1.2 Objetivo
Oferecer ao bibliotecário uma forma simples de cadastrar o acervo, registrar empréstimos e devoluções, acompanhar atrasos e calcular multas automaticamente.

### 1.3 Para quem
Bibliotecários, que operam o sistema no dia a dia, e o administrador, que gerencia usuários e parâmetros. O leitor tem um acesso limitado, por convite (Fase 6, concluída na API): a API concede e revoga esse acesso e deixa o leitor entrar e recuperar a senha, e as rotas do leitor ficam todas sob `/api/v1/me`, só para o perfil `READER`, que não alcança nenhuma rota administrativa: consultar o acervo, reservar e cancelar a própria reserva, ver e renovar os próprios empréstimos e ver a própria situação (multas, suspensão e se pode emprestar), sempre só com o que é dele.

### 1.4 O que o sistema faz
- Cadastrar livros, autores, categorias, exemplares e leitores (o que tem histórico é inativado, nunca excluído)
- Registrar empréstimos, devoluções (com a condição do exemplar) e renovações
- Calcular multas e suspensões por atraso, conforme a política configurável da biblioteca
- Reservar livros sem exemplar disponível, com fila de espera e expiração automática
- Pesquisar o acervo e mostrar a disponibilidade
- Mostrar um painel e relatórios (atrasos, livros mais emprestados e situação do acervo, com exportação em PDF e CSV)
- Gerir os usuários do sistema (administrador e operador) e guardar uma trilha de auditoria
- Dar ao leitor um acesso por convite, só para consultar o acervo, reservar e renovar o que é dele
- Avisar o leitor por e-mail (vencimento e exemplar reservado disponível)

### 1.5 Estado atual
A API cobre todos os requisitos de prioridade M e S, inclusive o acesso do leitor (Fase 6), com a revisão de segurança feita. O front-end (repositório `booksmanager-web`) tem as telas da operação, da administração e da área do leitor, e os dois rodam juntos pela pilha de produção, na mesma origem. O build (`./mvnw verify`) roda os testes, o ArchUnit, o contrato OpenAPI e exige 95% de cobertura. O plano completo e a situação de cada fase estão em [`docs/projeto.md`](docs/projeto.md), seção "Plano de desenvolvimento".

### 1.6 Histórico de versões

| Versão | Data | O que mudou |
|---|---|---|
| 1.1.0 | 20/11/2026 | Manutenção, com chamados no GitHub. **Corretiva:** #366 (renovar empréstimo encerrado mostrava o motivo errado) e #368 (nome vazio mostrava uma mensagem enganosa). **Perfectiva:** #367 (reativar leitor inativado, `POST /api/v1/readers/{id}/reactivate`) e #369 (limite da data de nascimento e mensagens 400 que dizem o que se espera). **Preventiva:** #370 (script de dados de demonstração versionado), #371 (este histórico) e #375 (ShellCheck no script de demonstração). Em aberto: #346 (siglas de editoras: `EDUFSCAR`, `EDUERJ`, `IPEA`, `SEBRAE` e `MT` já entraram; o chamado segue para as demais). |
| 1.0.0 | 07/11/2026 | Primeira versão: acervo, empréstimos, multas, suspensões, reservas, relatórios, auditoria, perfis `ADMIN`, `OPERATOR` e `READER` (área do leitor) e implantação com contêiner. |

Cada versão tem uma release no GitHub, com as notas completas.

---

## 2. Documentação

| Documento | Conteúdo |
|---|---|
| [`docs/projeto.md`](docs/projeto.md) | Visão geral, atores, arquitetura, stack tecnológica, modelo de domínio, banco de dados, estratégia de testes, plano de desenvolvimento, rastreamento com o GitHub e decisões tomadas. |
| [`docs/requisitos.md`](docs/requisitos.md) | Requisitos funcionais (RF), regras de negócio (RN) e requisitos não funcionais (RNF), com prioridade MoSCoW. |
| [`docs/diagramas.md`](docs/diagramas.md) | Diagrama de classes das entidades e seus relacionamentos, com as enumerações e o estado de implementação de cada uma. |
| [`docs/use-case.md`](docs/use-case.md) | Histórias de usuário com critérios de aceite, organizadas por módulo. |
| [`docs/implantacao.md`](docs/implantacao.md) | Guia de implantação: a pilha de produção (Nginx com HTTPS, o front-end, a API e o PostgreSQL), o certificado, a atualização e a volta atrás, e o backup automático do banco (`pg_dump`, cópia criptografada para fora do servidor com `rclone`, aviso de falha) com o teste de restauração mensal. |
| [`docs/plano-implantacao.md`](docs/plano-implantacao.md) | Plano de implantação da versão 1.2.0 para uma biblioteca escolar fictícia: objetivo e escopo, infraestrutura, método (piloto), migração de dados e treinamento, cronograma de D-10 a D+14, riscos e a validação da implantação. |

---

## 3. Arquitetura

O projeto segue a **arquitetura hexagonal** (portas e adaptadores), organizado como um monólito modular dividido nos módulos `catalog`, `loan`, `user`, `security` e `shared`. Os cinco estão implementados (o `loan` reúne os empréstimos, as multas, as suspensões e as reservas). Os módulos só conversam por portas públicas e a dependência é de uma via: o `loan` usa as portas do `catalog` e do `user`, e o `catalog` pergunta ao `loan` por uma porta de saída própria, implementada por um adaptador do `loan`. As regras de negócio ficam em um domínio escrito em Java puro, sem dependência de Spring ou JPA. Banco de dados, adaptador web (API REST) e serviços externos se conectam ao domínio por meio de portas, implementadas por adaptadores. O `ArchitectureTest` (ArchUnit) já verifica essa separação a cada build: o domínio não pode depender de Spring, JPA/Hibernate, da aplicação nem dos adaptadores, e a aplicação não pode depender dos adaptadores. Outras regras do mesmo teste: o `catalog` e o `user` não dependem do `loan`, e todo controller declara quem pode chamá-lo.

O front-end (React + Tailwind CSS) é um projeto separado ([`booksmanager-web`](https://github.com/Riverfount/booksmanager-web)) que consome esta API apenas por HTTP/JSON; nenhuma regra de negócio vive nele. Em produção ele roda nesta mesma pilha, como uma imagem própria, **na mesma origem da API** (veja `docs/implantacao.md`).

---

## 4. Usuários de teste

Para ter os três perfis no ambiente de desenvolvimento, copie o `.env-sample` para `.env` e preencha com estes valores (descartáveis, só para teste local; todos cumprem a política de senha, então a aplicação sobe com eles):

| Perfil | Login | Senha | O que alcança |
|---|---|---|---|
| `ADMIN` | `admin` | `Adm1n#Teste123` | Tudo: catálogo, leitores, empréstimos, relatórios, usuários, configuração da biblioteca e auditoria |
| `OPERATOR` | `operador` | `0per@dor#Teste1` | O dia a dia: catálogo, leitores, empréstimos, multas, reservas e relatórios (inclusive o painel); não alcança usuários, configuração nem auditoria (403) |
| `READER` | `leitor` | `Le1tor#Teste9` | Só a própria área, em `/api/v1/me` (empréstimos, reservas e situação); nenhuma rota administrativa (403) |

```
APP_ADMIN_LOGIN=admin
APP_ADMIN_PASSWORD=Adm1n#Teste123
APP_OPERATOR_LOGIN=operador
APP_OPERATOR_PASSWORD=0per@dor#Teste1
APP_READER_LOGIN=leitor
APP_READER_PASSWORD=Le1tor#Teste9
APP_READER_NAME=Lucas Leitor
APP_READER_DOCUMENT=390.533.447-05
APP_READER_EMAIL=lucas.leitor@example.com
APP_READER_BIRTH_DATE=1995-04-12
```

Para entrar, faça `POST /api/v1/auth/login` com `{"login": "operador", "password": "0per@dor#Teste1"}` (por exemplo, no Swagger) e use o `accessToken` da resposta no botão **Authorize**; sem token, as rotas internas respondem 401. **Nunca use estas senhas em produção**: lá, escolha senhas próprias ou deixe as variáveis do operador e do leitor vazias.

No front-end, entre pela tela de login (`http://localhost:5173/login`) com os mesmos login e senha: o administrador e o operador vão para o painel, e o leitor para a área do leitor.

---

## 5. Como executar

### Requisitos
- JDK 25
- Docker em execução (usado para subir o PostgreSQL e para os testes com Testcontainers)
- Uma IDE (IntelliJ IDEA ou VS Code com o *Extension Pack for Java*)

### O sistema completo (back-end e front-end)
1. **API.** Preencha o `.env` com os usuários de teste da seção 4 e rode `./mvnw spring-boot:run` (o Docker sobe o PostgreSQL). A API fica em `http://localhost:8080`.
2. **Front-end.** Em outra pasta, clone [`booksmanager-web`](https://github.com/Riverfount/booksmanager-web), rode `npm install` e `npm run dev`, e abra `http://localhost:5173`. O Vite repassa `/api` para a API, então não é preciso configurar CORS nem endereço.
3. Entre com um dos usuários da seção 4. Em produção, o Nginx serve o front e a API na mesma origem ([`docs/implantacao.md`](docs/implantacao.md)).

### No GitHub Codespaces

> **Observação:** o projeto inteiro foi desenvolvido no IntelliJ IDEA e no WebStorm. O GitHub Codespaces não foi usado nem testado; os passos abaixo vêm do modelo do curso e não foram verificados neste projeto. O caminho testado é o da seção seguinte, "No computador".

1. No repositório, clique em **Code → Codespaces → Create codespace on main** (ou abra o Codespace existente).
2. Aguarde a preparação do ambiente.
3. Crie o arquivo **.env** a partir do **.env-sample** e preencha ao menos o **APP_JWT_SECRET** (veja a seção "Configuração e segredos"). No terminal, execute o comando **./mvnw spring-boot:run**. O Spring Boot sobe o container do PostgreSQL automaticamente a partir do arquivo **compose.yaml**.
4. Quando aparecer o aviso da porta **8080**, clique em **Abrir no navegador**. Isso abre a raiz da API (sem nada para visualizar); para a documentação, acesse **/swagger-ui.html** (veja a seção "Documentação da API" abaixo).

### No computador (ferramentas instaladas)
Abra o projeto na IDE e execute a classe principal **BooksManagerApplication**, ou use o comando **./mvnw spring-boot:run** na raiz do projeto. Antes, crie o arquivo **.env** a partir do **.env-sample** e preencha ao menos o **APP_JWT_SECRET** (veja a seção "Configuração e segredos"); sem ele a aplicação não sobe. Com o Docker em execução, o banco sobe sozinho. A API fica disponível em http://localhost:8080.

### Atalhos com Makefile
Os comandos mais usados do dia a dia também estão disponíveis como alvos do `make` (`make` ou `make help` lista todos):

| Alvo | Equivalente |
|---|---|
| `make run` | `./mvnw spring-boot:run` |
| `make test` | `./mvnw test` |
| `make verify` | `./mvnw verify` |
| `make image` | `docker build --tag booksmanager .` |
| `make up` | `docker compose up -d` |
| `make down` | `docker compose down` |
| `make clean` | `./mvnw clean` |
| `make release VERSION=v1.0.0 NOTES=notas.md` | `gh release create` com as conferências antes (veja abaixo e a seção 6.1 do [guia de implantação](docs/implantacao.md)) |

**`make release`** cria a release no GitHub, o ato que publica a imagem. `VERSION` e `NOTES` (o arquivo Markdown das notas) são obrigatórios; `TITLE` é opcional (padrão: `Books Manager 1.0.0`) e `PRERELEASE=1` marca uma pré-versão: é **obrigatório** numa versão com sufixo (`v1.0.0-rc.1`) e **recusado** numa versão final (`v1.0.0`), para não publicar uma versão final como pré-versão nem o contrário. Antes de criar, confere que o `gh` está instalado, que a versão tem o formato aceito pelo workflow, que o arquivo existe, que você está na `main`, sem alterações e igual à `origin/main`, e que a tag e a release ainda não existem. Mostra o que vai publicar e pergunta antes (`YES=1` pula a pergunta; `DRY_RUN=1` só mostra o comando).

### Executar em contêiner
A API também vira uma imagem de contêiner (`Dockerfile`, em duas etapas: a construção usa o Temurin 25 JDK e a imagem final só a JRE 25 e o jar). A imagem **não tem segredos**: toda a configuração entra por variáveis de ambiente, e o contêiner roda como o usuário `app` (uid 10001), sem privilégios de administrador. Ela precisa de um PostgreSQL à parte.

```
make image                # ou: docker build --tag booksmanager .

docker network create biblioteca
docker run -d --name biblioteca-db --network biblioteca \
  -e POSTGRES_DB=biblioteca -e POSTGRES_USER=biblioteca -e POSTGRES_PASSWORD=<senha-do-banco> postgres:17

docker run -d --name biblioteca-api --network biblioteca -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://biblioteca-db:5432/biblioteca \
  -e SPRING_DATASOURCE_USERNAME=biblioteca -e SPRING_DATASOURCE_PASSWORD=<senha-do-banco> \
  -e APP_JWT_SECRET=<segredo com ao menos 32 bytes> \
  -e APP_CORS_ALLOWED_ORIGINS=http://localhost:5173 \
  -e APP_ADMIN_LOGIN=admin -e APP_ADMIN_PASSWORD=<senha-do-administrador> \
  booksmanager
```

| Variável | Para quê |
|---|---|
| `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` e `SPRING_DATASOURCE_PASSWORD` | **Obrigatórias.** Onde está o PostgreSQL. As migrações do Flyway rodam sozinhas na subida. |
| `APP_JWT_SECRET` | **Obrigatória.** Veja "Configuração e segredos". |
| `APP_CORS_ALLOWED_ORIGINS`, `APP_ADMIN_LOGIN` e `APP_ADMIN_PASSWORD` | Como na seção "Configuração e segredos". |
| `JAVA_OPTS` | Opcional. Opções da JVM; o padrão é `-XX:MaxRAMPercentage=75` (a JVM usa até 75% da memória do contêiner). |

A imagem já roda o **perfil de produção** (`SPRING_PROFILES_ACTIVE=prod`, arquivo `application-prod.properties`): confia nos cabeçalhos `X-Forwarded-*` de um proxy reverso com TLS (só de um endereço interno, como a rede do Docker Compose; por isso só o proxy deve alcançar a porta da aplicação), então o `Location` dos `201` sai `https` com o host público; expõe só o `/actuator/health`, sem detalhes; esconde rastros de pilha dos erros; e liga a rotina que expira as reservas. O Swagger continua público. O `.env` não é lido nesse perfil. O Spring Boot Docker Compose (que sobe o PostgreSQL no desenvolvimento) já vem desligado na imagem (`SPRING_DOCKER_COMPOSE_ENABLED=false`). A imagem tem um `HEALTHCHECK` no `/actuator/health`: o contêiner fica `healthy` quando a aplicação e o banco respondem (`docker ps` mostra o estado) e `unhealthy` se o banco cair. O CI constrói a imagem a cada push e pull request, sem publicá-la, e valida o `compose.prod.yaml` e a configuração do Nginx (`nginx -t`); ela é publicada em `ghcr.io/riverfount/booksmanager` só quando uma release é publicada no GitHub (veja o guia). O backup diário do banco e o teste de restauração mensal são scripts em `deploy/backup/` (guia de implantação, seção 7); o CI os confere com o ShellCheck. O Nginx limita o login a 5 tentativas por minuto por endereço (429 acima disso), para que a trilha de auditoria não seja enchida por quem não está autenticado. Para colocar a API em produção, atrás de um Nginx com HTTPS e com o PostgreSQL, use o `compose.prod.yaml` e siga o [guia de implantação](docs/implantacao.md) (primeira implantação, certificado, atualização, backup e restauração).

### Configuração e segredos
As variáveis de ambiente da aplicação estão no **.env-sample**. Copie-o para **.env** (que o Git ignora) e preencha: ao rodar localmente, a aplicação lê o **.env** da raiz do projeto sozinha (perfil `local`, o padrão), e uma variável exportada no ambiente tem prioridade sobre o arquivo. Os testes não leem o **.env**. Em produção, defina `SPRING_PROFILES_ACTIVE` com outro perfil (por exemplo, `prod`) e passe as variáveis pelo ambiente.

| Variável | Para quê |
|---|---|
| `APP_JWT_SECRET` | **Obrigatória.** Segredo que assina e valida os tokens JWT (HS256), com ao menos 32 bytes; a aplicação não sobe sem ele. Gere um com `openssl rand -base64 48`. |
| `APP_CORS_ALLOWED_ORIGINS` | Origem do front-end liberada no CORS, que permite credenciais (o cookie do refresh token); por isso aceita só origens exatas, nunca `*`. No `compose.prod.yaml`, o front-end é servido na mesma origem da API e o padrão, se ficar vazia, é `https://<DOMAIN>`. |
| `APP_ADMIN_LOGIN` e `APP_ADMIN_PASSWORD` | Administrador inicial (veja abaixo). |
| `APP_ADMIN_RESET_PASSWORD` | Opcional, **só para recuperação**: a nova senha do administrador cujo login está em `APP_ADMIN_LOGIN`, aplicada na subida. Deixe vazia e **remova** depois de usar (veja "Esqueci a senha do administrador"). |
| `APP_MAIL_ENABLED`, `APP_MAIL_HOST`, `APP_MAIL_PORT`, `APP_MAIL_USERNAME`, `APP_MAIL_PASSWORD`, `APP_MAIL_FROM` e `APP_MAIL_STARTTLS` | Opcionais. O envio de e-mail (RF28) fica **desligado por padrão**: sem `APP_MAIL_ENABLED=true` nada é enviado, só se registra o assunto em log. Ligado, exige o servidor SMTP (`APP_MAIL_HOST`) e o remetente (`APP_MAIL_FROM`); a porta é 587 e o STARTTLS fica ligado, se não for dito o contrário; usuário e senha só entram se o servidor pedir. Os tempos de conexão e de envio são curtos (3 s e 5 s). O e-mail é enviado só depois do commit e uma falha dele é registrada em log, sem desfazer a operação (RNF19). Com o e-mail ligado, o leitor também é avisado quando um exemplar reservado fica guardado para ele, com o último dia para retirar. |
| `APP_READER_ACCESS_INVITATION_URL` e `APP_READER_ACCESS_PASSWORD_RESET_URL` | Opcionais em desenvolvimento. No `compose.prod.yaml` são montadas a partir de `DOMAIN` por padrão (`https://<DOMAIN>/convite?token={token}` e `https://<DOMAIN>/redefinir-senha?token={token}`), então só se configuram para apontar para outro lugar; fora do compose, em produção, são **necessárias**. Os endereços das telas do front-end que o e-mail do convite e o da redefinição de senha do leitor abrem, como modelos em que `{token}` é trocado pelo token do link (padrão: `http://localhost:5173/convite?token={token}` e `http://localhost:5173/redefinir-senha?token={token}`). O convite vale 72 horas e o link de redefinição 1 hora (`app.reader-access.*`). O link só existe no e-mail; o log registra apenas o assunto. |
| `APP_ISBN_LOOKUP_ENABLED` e `APP_ISBN_LOOKUP_BASE_URL` | Opcionais. A consulta de dados de livro por ISBN (RF06) na BrasilAPI (`brasilapi.com.br/api/isbn/v1/{isbn}`), que não pede chave: fica **desligada por padrão** e nos testes (nenhuma chamada de rede); com `APP_ISBN_LOOKUP_ENABLED=true` a consulta é feita com tempos curtos (2 s e 3 s) e guardada por 10 minutos. Serviço lento, fora do ar ou com resposta estranha é tratado como "não encontrado" e nunca impede o cadastro manual (RNF19). A rota que usa a consulta vem na #253. |
| `APP_LOAN_NOTICES_ENABLED`, `APP_LOAN_NOTICES_CRON` e `APP_LOAN_NOTICES_ZONE` | Opcionais. A rotina que avisa os leitores por e-mail (RF28) de que o empréstimo está para vencer e de que está em atraso: roda todo dia às 08:00 de `America/Sao_Paulo` (cron `0 0 8 * * *`) e uma vez quando a aplicação sobe, **só se o e-mail estiver ligado** (`APP_MAIL_ENABLED=true`); com o e-mail desligado nada é enviado nem registrado como enviado. Com quantos dias de antecedência o primeiro aviso sai é regra da biblioteca (`dueSoonNoticeDays` na configuração, padrão 2). Desligada nos testes. |
| `APP_RESERVATIONS_EXPIRATION_ENABLED`, `APP_RESERVATIONS_EXPIRATION_CRON` e `APP_RESERVATIONS_EXPIRATION_ZONE` | Opcionais. A rotina que expira as reservas vencidas e passa o exemplar ao próximo da fila: roda todo dia às 03:00 de `America/Sao_Paulo` (cron `0 0 3 * * *`, lido no fuso declarado, não no do servidor) e uma vez quando a aplicação sobe. Desligada nos testes. |

### Autenticação
A API usa tokens JWT no cabeçalho `Authorization: Bearer <token>`; não há sessão no servidor. Todas as rotas exigem um token válido, exceto a documentação (Swagger e OpenAPI), o health check e as rotas `/api/v1/auth/**`. Sem token, com token expirado ou inválido, a resposta é 401 em ProblemDetail. Há três perfis, `ADMIN`, `OPERATOR` e `READER` (o leitor, que não acessa nenhuma rota administrativa e recebe 403 nelas): o catálogo, os leitores e as operações do dia a dia são dos dois; os usuários do sistema (`POST /api/v1/users` cria um usuário, `GET /api/v1/users` (lista os usuários de todos os perfis, os acessos de leitor incluídos; `role` restringe a um perfil) e `GET /api/v1/users/{id}` os consultam, mostrando se estão bloqueados por tentativas de login, `PATCH /api/v1/users/{id}` muda o perfil e o nome de exibição (opcional; sem ele as telas mostram o login) `POST /api/v1/users/{id}/unblock` desbloqueia um usuário e `DELETE /api/v1/users/{id}` o inativa, sem excluí-lo e revogando seus refresh tokens, e `PUT /api/v1/users/{id}/password` redefine a senha, revogando os refresh tokens do usuário) e a configuração da biblioteca (`GET` e `PATCH /api/v1/library-configuration`: política de penalidade, prazos e limites) são só do `ADMIN`. Quem não tem permissão recebe 403 em ProblemDetail, e quem não está autenticado recebe 401 (a matriz completa está em `docs/projeto.md`). Para obter o token, faça `POST /api/v1/auth/login` com `{"login": "...", "password": "..."}`: a resposta traz o `accessToken` (válido por 15 minutos) e define o refresh token em um cookie `httpOnly` (7 dias), que o JavaScript não lê. O front-end deve fazer essa requisição com credenciais (`credentials: 'include'`). Login inexistente, senha errada, usuário inativo e usuário bloqueado recebem a mesma resposta 401. Depois de **3 senhas erradas** seguidas o usuário fica bloqueado por **15 minutos** (configurável em `app.login-lockout.*`) e o bloqueio termina sozinho; o 401 não diz que a conta está bloqueada. No Swagger, use o botão **Authorize** para colar o `accessToken`. Para renovar, `POST /api/v1/auth/refresh` (sem corpo) troca o refresh token do cookie por um novo access token e por um novo refresh token (cada um vale uma vez só); `POST /api/v1/auth/logout` encerra a sessão. As duas exigem o cabeçalho `X-Requested-With: XMLHttpRequest` (proteção contra CSRF) e a requisição com credenciais; um refresh token inválido, expirado ou já usado devolve 401 e limpa o cookie. `GET /api/v1/users/me` devolve o id, o login, o nome de exibição e o perfil de quem está logado, para qualquer perfil (fica fora de `/auth` porque essas rotas ignoram o cabeçalho `Authorization`).

### Documentação da API
A API é um back-end puro, sem páginas HTML; não há nada para visualizar na raiz **http://localhost:8080**. Com a aplicação em execução, a documentação Swagger fica em http://localhost:8080/swagger-ui.html, e as requisições à API usam o prefixo **/api/v1**. O Swagger mostra a versão do projeto (`v1.1.0`, a mesma do `pom.xml`); ela não é a versão da API, que continua sendo o prefixo `/api/v1`.

### Endpoints do catálogo
Todos os recursos do catálogo seguem o mesmo contrato, sob o prefixo **/api/v1**:

| Recurso | Rota base | Observações |
|---|---|---|
| Reativação | `POST /{id}/reactivate` em `/books`, `/authors`, `/categories`, `/copies` e `/users` | **Só `ADMIN`** (o operador recebe 403). Devolve 200 com o registro; é idempotente para o que já está ativo e dá 404 para id inexistente. Em `/users` vale só para administrador e operador: o usuário volta a entrar com a mesma senha (os refresh tokens revogados na inativação continuam revogados), e o acesso de um leitor dá 422, porque é reaberto por um novo convite. O livro só volta se a categoria e todos os autores estão ativos, e o exemplar só se o livro está ativo (422 diz o que falta); reativar o livro não reativa os exemplares. O autor só volta se nenhum outro autor ativo tem o mesmo nome (422 com o `existingAuthorId`); para confirmar um homônimo, envie o corpo opcional `{"allowDuplicate": true}`. |
| Livros | `/books` | O ISBN é imutável depois do cadastro, e o ISBN-10 é guardado como o ISBN-13 do mesmo livro (os dois são o mesmo ISBN). **A editora (até 255 caracteres) e o ano de publicação (de 1450 até o ano atual) são obrigatórios no cadastro**; o `PATCH` troca os dois, mas não os esvazia, e um livro de antes da exigência, sem eles, segue editável e pode ser completado. `GET /books/lookup?isbn=` sugere título, autores (com o id do autor que o acervo já tem), editora e ano a partir do ISBN, para pré-preencher o cadastro: responde sempre 200 (`FOUND`, `NOT_FOUND` ou `ALREADY_REGISTERED`), 400 para ISBN inválido, e só consulta a fonte externa com `APP_ISBN_LOOKUP_ENABLED=true`. A listagem pesquisa por `title`, `author`, `isbn` (por trecho) e `categoryId`; o título e o autor ignoram maiúsculas e acentos ("jose" acha "José"), e cada livro traz `availableCopies`, `totalCopies`, a categoria e os autores com nome. |
| Autores | `/authors` | Filtro por `name`, sem diferenciar maiúsculas nem acentos. Cadastrar ou renomear para o nome (sem diferenciar maiúsculas) de **outro autor ativo** devolve 422 com o `existingAuthorId`; para confirmar um homônimo, envie `allowDuplicate: true`. Autor inativo não conta. |
| Categorias | `/categories` | Filtro por `name`; o nome é único. |
| Exemplares | `/copies` | Filtros por `bookId`, `status` e `assetCode` (o código de patrimônio inteiro, sem diferenciar maiúsculas); a edição altera só o status. |

| Operação | Requisição | Resposta |
|---|---|---|
| Cadastrar | `POST /{recurso}` | 201 |
| Consultar | `GET /{recurso}/{id}` | 200 |
| Listar | `GET /{recurso}?page=&size=&sort=&active=` | 200, página de até 100 itens |
| Editar | `PATCH /{recurso}/{id}` | 200, altera só os campos enviados |
| Inativar | `DELETE /{recurso}/{id}` | 204, nunca exclui fisicamente |

### Endpoints de empréstimos, multas e relatórios
Todos aceitam os perfis `ADMIN` e `OPERATOR` (a configuração da biblioteca, a exportação dos relatórios em CSV e PDF e a trilha de auditoria são só do `ADMIN`; o `OPERATOR` recebe 403) e as listagens são paginadas, com até 100 itens por página (`size` acima disso é 400):

| Operação | Requisição | Resposta |
|---|---|---|
| Pesquisar o acervo (só `READER`) | `GET /api/v1/me/books?title=&author=&isbn=&categoryId=`, `GET /api/v1/me/books/{id}`, `GET /api/v1/me/authors?name=` e `GET /api/v1/me/categories?name=` | 200 paginada (máximo de 100 por página), só ativos, com `availableCopies` por livro e nada dos exemplares em si; livro inativo ou inexistente é 404; `ADMIN` e `OPERATOR` recebem 403 (RF05) |
| Convidar o leitor para acessar o sistema | `POST /api/v1/readers/{id}/access-invitations` (sem corpo) | 202 com `readerId` e `expiresAt` (o link, de uso único, vai para o e-mail do leitor e vale 72 horas); um novo convite substitui o anterior; 404 se o leitor não existe; 422 se está inativo ou já tem acesso (RF30, RN20) |
| Revogar o acesso do leitor | `DELETE /api/v1/readers/{id}/access` | 204, idempotente; inativa o acesso, revoga os refresh tokens e invalida os links pendentes; o leitor pode ser convidado de novo; 404 se o leitor não existe |
| Aceitar o convite (público) | `POST /api/v1/auth/accept-invitation` com `token`, `login` e `password` | 204; link inválido, usado ou expirado recebe sempre o mesmo 422; login já usado ou senha fora da política também dão 422 e o link continua valendo. Depois, o leitor entra por `POST /api/v1/auth/login` (JWT com `role` `READER` e `readerId`) |
| Esqueci a senha (público) | `POST /api/v1/auth/forgot-password` com `email` | Sempre 204, sem dizer se o e-mail existe; se for de um leitor ativo com acesso, o link de redefinição (1 hora, uso único) vai para o e-mail |
| Redefinir a senha (público) | `POST /api/v1/auth/reset-password` com `token` e `password` | 204; revoga os refresh tokens e encerra o bloqueio de login; link inválido, usado ou expirado: 422 |
| Registrar empréstimo | `POST /api/v1/loans` com `copyId` e `readerId` | 201 com `Location`; 422 com todos os motivos da recusa. O exemplar `RESERVED` só sai para o dono da reserva, até o último dia do prazo de retirada (a reserva passa a `FULFILLED`); outro leitor recebe "exemplar reservado para outro leitor" (RN03) |
| Reservas do leitor (só `READER`) | `POST /api/v1/me/reservations` com `bookId`, `GET /api/v1/me/reservations?status=`, `GET /api/v1/me/reservations/{id}` e `POST /api/v1/me/reservations/{id}/cancel` | O leitor é o do token (um `readerId` no corpo ou na consulta é ignorado). 201 com `Location` e `queuePosition`; as mesmas regras e a mesma recusa com todos os motivos (422) do balcão; só as reservas do próprio leitor, sem o exemplar guardado nem dado de outro leitor; reserva de outro leitor é 404 (RF16, RF17) |
| Reservar livro | `POST /api/v1/reservations` com `bookId` e `readerId` | 201 com `Location` e `queuePosition` (lugar na fila); 404 se livro ou leitor não existe; 422 com todos os motivos da recusa (RN05, RN11, RN12) |
| Consultar reserva | `GET /api/v1/reservations/{id}` | 200 com o nome do leitor, o título do livro, a situação, o lugar na fila (se espera exemplar) e o exemplar e o prazo de retirada (se segura um), inclusive para reserva encerrada; 404 se não existe |
| Listar reservas | `GET /api/v1/reservations?readerId=&bookId=&status=` | 200 paginada (`size` até 100, senão 400); `status` é `ACTIVE`, `FULFILLED`, `CANCELLED` ou `EXPIRED`; com `bookId` e `status=ACTIVE` é a fila do livro |
| Cancelar reserva | `POST /api/v1/reservations/{id}/cancel` | 200 com a reserva cancelada e, se ela guardava um exemplar, a reserva `served` que o recebeu (ou o exemplar volta a disponível); sem corpo, por ADMIN e OPERATOR; 404 se não existe; 422 se já encerrada (RF17, RF18) |
| Devolver | `POST /api/v1/loans/{id}/return` | 200 com os dias de atraso, a multa e a suspensão geradas e, quando há fila para o livro, a `reservation` atendida (o exemplar fica guardado para o primeiro da fila, RF18); corpo opcional `{"condition": "GOOD\|DAMAGED\|LOST"}` (RF15) |
| Empréstimos do leitor (só `READER`) | `GET /api/v1/me/loans?status=&overdue=`, `GET /api/v1/me/loans/{id}` e `POST /api/v1/me/loans/{id}/renew` (sem corpo) | O leitor é o do token (um `readerId` na consulta é ignorado). Só os empréstimos do próprio leitor, com o livro, as datas, as renovações, os dias de atraso e a multa e a suspensão geradas, e sem o exemplar (nem o código de patrimônio) nem dado de outro leitor; empréstimo de outro leitor é 404, também o já devolvido. A renovação tem as regras do balcão (422 com o motivo, inclusive leitor bloqueado, suspenso ou com multa pendente, RN21) e nenhuma data é aceita (RF13, RF14) |
| Situação do leitor (só `READER`) | `GET /api/v1/me/standing` | 200 com `canBorrow`, `blocked` (sem o motivo do bloqueio), `reasons` (todos os motivos que impedem o empréstimo, os mesmos do balcão), `pendingFineTotal`, `suspension` (início e `releaseDate`, ou nula), `activeLoans`, `overdueLoans`, `loanLimit`, `activeReservations` e `reservationLimit`. O leitor é o do token; o leitor bloqueado, suspenso ou com multa pendente consulta normalmente (RF31) |
| Troca da própria senha da equipe (só `ADMIN` e `OPERATOR`) | `POST /api/v1/users/me/password` com `currentPassword` e `newPassword` | 204. O usuário é o do token. Exige a senha atual: a errada dá 422 e **conta para o bloqueio de login** (e, bloqueada a conta, nada é conferido). A nova segue a política de senha (422 diz o que falta). Todas as sessões do usuário são encerradas e ele entra de novo; o access token já emitido vale até expirar (no máximo 15 minutos). Usuário inativo dá 422, e o leitor recebe 403 (ele troca a senha em `/api/v1/me/password`). Fica na auditoria como `USER_PASSWORD_CHANGED`, sem senha. |
| Cadastro do leitor (só `READER`) | `GET` e `PATCH /api/v1/me/profile` e `POST /api/v1/me/password` | O leitor é o do token. O `GET` devolve o próprio cadastro (documento mascarado, `minor`). O `PATCH` altera telefone, e-mail e, para o menor de 18 anos, o responsável (campo omitido mantém o valor; trocar o e-mail exige a senha atual); nome, documento e data de nascimento não entram no contrato. A troca de senha pede a senha atual (errada: 422 e conta para o bloqueio da conta), segue a política de senha e encerra todas as sessões; 200 (`GET`, `PATCH`) ou 204 (senha), 400 de validação, 422 de regra (RF32, RN22). |
| Renovar | `POST /api/v1/loans/{id}/renew` | 200 com a nova data prevista; 422 se encerrado, em atraso, no limite, se outro leitor espera o livro na fila (RN07) ou se o leitor está inativo, bloqueado, suspenso ou com multa pendente (RN21, com todos os motivos) |
| Consultar empréstimo | `GET /api/v1/loans/{id}` | 200, inclusive para empréstimo encerrado |
| Listar empréstimos | `GET /api/v1/loans?readerId=&copyId=&status=&overdue=` | 200 com o nome do leitor, o código do exemplar e o título do livro; `status` é `ACTIVE` ou `RETURNED` (o histórico); `overdue=true` traz só os atrasados e traz `daysLate` (400 com `status=RETURNED`) |
| Listar multas | `GET /api/v1/fines?readerId=&status=` | 200; cada multa traz o `pendingAmount` |
| Pagar multa | `POST /api/v1/fines/{id}/pay` | 200; 422 se já resolvida |
| Abonar multa | `POST /api/v1/fines/{id}/waive` com `{"reason": "..."}` | 200; 400 sem justificativa |
| Listar suspensões | `GET /api/v1/suspensions?readerId=&inForce=` | 200; traz o término e o `releaseDate` |
| Encerrar suspensão | `POST /api/v1/suspensions/{id}/end` com `{"reason": "..."}` | 200; 400 sem justificativa; sem efeito se já terminou |
| Relatório de atrasos | `GET /api/v1/reports/overdue-loans` | 200, do maior para o menor atraso |
| Livros mais emprestados | `GET /api/v1/reports/most-borrowed-books?from=&to=` | 200 paginada, do mais para o menos emprestado, com o livro (id e título) e o total; período obrigatório (AAAA-MM-DD, extremos incluídos, até 366 dias), senão 400 (RF24) |
| Situação do acervo | `GET /api/v1/reports/collection-status` | 200 com `totalCopies` (exemplares ativos), `activeByStatus` (`AVAILABLE`, `BORROWED`, `RESERVED`, `DAMAGED` e `LOST`, sempre os cinco, com zero quando vazio) e `inactiveCopies` à parte; a soma por status bate com o total (RF25) |
| Exportar relatórios em CSV (só `ADMIN`) | `GET /api/v1/reports/overdue-loans/csv`, `/most-borrowed-books/csv?from=&to=` e `/collection-status/csv` | 200 com o arquivo (`text/csv`, UTF-8 com BOM, separado por `;`, cabeçalho em português), todas as linhas do relatório na mesma ordem, no máximo 10.000 (acima disso, 422); 400 sem o período dos mais emprestados (RF29) |
| Exportar relatórios em PDF (só `ADMIN`) | `GET /api/v1/reports/overdue-loans/pdf`, `/most-borrowed-books/pdf?from=&to=` e `/collection-status/pdf` | 200 com o arquivo (`application/pdf`, A4 paisagem): título, data e hora da emissão (`America/Sao_Paulo`), filtros usados, tabela com o cabeçalho repetido em cada página e o total no fim; mesmas linhas, ordem e teto de 10.000 do CSV (acima disso, 422); 400 sem o período dos mais emprestados (RF29) |
| Trilha de auditoria (só `ADMIN`) | `GET /api/v1/audit-log?actorId=&action=&targetType=&targetId=&from=&to=` | 200 paginada, do mais recente para o mais antigo, com quem fez (id e login), quando, a ação, o alvo (usuário, leitor, multa, suspensão, configuração, livro, autor, categoria, exemplar ou reserva) e um resumo curto (o título, o nome ou o código de patrimônio, no caso do catálogo); todos os filtros são opcionais; só leitura, nenhuma rota cria, altera ou apaga um registro; nunca traz senha, hash nem token (RF27) |
| Resumo do painel | `GET /api/v1/reports/dashboard` | 200 com `totalCopies`, `activeLoans`, `overdueLoans`, `suspendedReaders` (leitores, não suspensões) e `copiesByCategory` |
| Configuração da biblioteca | `GET` e `PATCH /api/v1/library-configuration` | 200 (só `ADMIN`) |
| Prazo e limites de empréstimo | `GET /api/v1/library-configuration/rules` | 200 com `loanPeriodDays`, `loanLimit`, `renewalLimit` e `reservationPickupDays`; `ADMIN` e `OPERATOR`, só leitura |

O que vale saber:
- A retirada é sempre hoje (no fuso `America/Sao_Paulo`) e a data prevista de devolução soma o prazo da configuração; nenhuma data é aceita no corpo.
- Um empréstimo é recusado por exemplar indisponível, **livro inativo**, limite de empréstimos simultâneos, multa pendente, suspensão em vigor, empréstimo em atraso ou leitor inativo ou bloqueado, e a mensagem traz todos os motivos de uma vez. Um livro inativo também não é reservado, e nem o dono de uma reserva retira o exemplar dele; a renovação de um empréstimo em curso de livro inativo também é recusada, mas a devolução continua funcionando.
- A política de penalidade (multa, suspensão, as duas ou nada) e seus números vêm da configuração. A penalidade é calculada na devolução e guardada: mudar a política depois não recalcula devoluções já registradas.
- Só a multa pendente impede novos empréstimos; paga ou abonada, o leitor volta a poder emprestar. Uma suspensão que já terminou não está em vigor, sem nenhuma rotina para fechá-la.
- Um exemplar com empréstimo ativo não pode ser inativado (`DELETE /api/v1/copies/{id}` devolve 422 até a devolução).
- Dois pedidos simultâneos sobre o mesmo registro deixam só um: o outro recebe 409 (tente novamente) ou 422. O lock vale também para livros e autores (duas edições do mesmo livro ao mesmo tempo não se sobrescrevem em silêncio). A versão não é exposta: o 409 só protege requisições que se cruzam no tempo, não um formulário aberto há minutos.

Os erros seguem o formato ProblemDetail (400, 404, 409 e 422). O **400** de uma requisição inválida (campo ausente, fora do limite, de tipo errado, data malformada, JSON quebrado ou parâmetro de tipo errado) traz `detail: "A requisição tem campos inválidos."` e a lista `errors`, de `{field, message}` com o caminho completo do campo (`guardian.email`, `authorIds[0]`) e a mensagem em português, em ordem de campo; um JSON que não dá para ler, sem campo identificável, devolve só o `detail` ("O corpo da requisição não é um JSON válido." ou "... é obrigatório."). O 422 é só das regras de negócio. Os detalhes do contrato estão em [`docs/projeto.md`](docs/projeto.md), seção "Interface e API", e cada endpoint está descrito no Swagger.

### Testes
- `make test` (ou `./mvnw test`) roda todos os testes; `make verify` (ou `./mvnw verify`) faz o build completo, inclusive com os testes de arquitetura.
- Os testes de persistência usam o PostgreSQL real via Testcontainers, por isso o Docker precisa estar em execução.
- Para rodar uma classe só: `./mvnw test -Dtest=BookTest`.
- **Cobertura mínima de 95%.** O JaCoCo roda com os testes e o `./mvnw verify` falha se a cobertura de instruções ou de linhas ficar abaixo de 95%, no código todo e, à parte, no domínio e na aplicação. O CI executa o mesmo `verify`, então um pull request abaixo do mínimo não passa (e, com o check `verify` obrigatório na `main`, não pode ser mesclado). O relatório fica em `target/site/jacoco/index.html` e, no CI, como o artefato `coverage-report`.

### CORS
O navegador só deixa o front-end chamar a API se a origem dele estiver liberada. Defina a variável de ambiente **APP_CORS_ALLOWED_ORIGINS** com a origem do front-end (várias, separadas por vírgula), por exemplo `http://localhost:5173`. Sem ela, nenhuma origem é aceita (e uma requisição de navegador cuja origem não bate com o endereço que a API enxerga recebe 403 "Invalid CORS request"; em produção, atrás do Nginx e do front-end na mesma origem, veja `docs/implantacao.md`). O `.env-sample` traz o exemplo. São permitidos os métodos `GET`, `POST`, `PATCH`, `DELETE` e `OPTIONS` e os cabeçalhos `Authorization` e `Content-Type`.

### Administrador inicial
Sem nenhum usuário, ninguém consegue entrar para criar os outros. Por isso, na inicialização, a aplicação cria o administrador **se a tabela de usuários estiver vazia** e as duas variáveis de ambiente **APP_ADMIN_LOGIN** e **APP_ADMIN_PASSWORD** estiverem preenchidas (o `.env-sample` traz o exemplo; como no CORS, elas precisam estar no ambiente do processo). A senha precisa ter de 8 a 25 caracteres, com ao menos uma letra maiúscula, uma minúscula, um número e um caractere especial; se não cumprir, a inicialização falha com uma mensagem que diz o que falta (sem repetir a senha). A senha é gravada só como hash BCrypt e não aparece em log, em migração nem em arquivo versionado. Reiniciar a aplicação não cria um segundo administrador nem altera o existente; depois que o primeiro administrador entrar, as variáveis podem ser removidas. Se não houver usuário e as variáveis faltarem, a aplicação sobe normalmente e registra um aviso. O login é guardado em minúsculas.

Para experimentar os outros perfis sem passar pelo convite por e-mail, a subida também cria, **se configurados**, um operador (`APP_OPERATOR_LOGIN` e `APP_OPERATOR_PASSWORD`) e um leitor com acesso (`APP_READER_LOGIN`, `APP_READER_PASSWORD`, `APP_READER_NAME`, `APP_READER_DOCUMENT`, `APP_READER_EMAIL` e `APP_READER_BIRTH_DATE`, no formato `AAAA-MM-DD`). Cada grupo só vale com todas as variáveis preenchidas; é criado apenas se ainda não houver usuário com o login (funciona também num banco que já tem o administrador) e um usuário existente nunca é alterado. A política de senha é a mesma do administrador. Em produção, deixe-as vazias.

#### Esqueci a senha do administrador
Ninguém da equipe tem "esqueci minha senha" por e-mail (o usuário da equipe não tem e-mail; o link de redefinição por e-mail é só do leitor). Por isso:

- **Quem lembra da senha atual** troca a própria por `POST /api/v1/users/me/password` (administrador e operador), sem precisar de ninguém.
- **Operador, ou administrador com outro administrador ativo, que esqueceu a senha:** um administrador redefine a senha na tela **Usuários** (ícone de chave) ou por `PUT /api/v1/users/{id}/password`. As sessões do usuário são encerradas, e o bloqueio por senha errada, se houver, é desbloqueado em `POST /api/v1/users/{id}/unblock`.
- **O único administrador esqueceu a senha:** use a variável de ambiente de recuperação.
  1. No ambiente do processo (o `.env` em desenvolvimento; o arquivo de ambiente do compose de produção), preencha `APP_ADMIN_LOGIN` com o login do administrador e `APP_ADMIN_RESET_PASSWORD` com a nova senha (a mesma política de senha: de 8 a 25 caracteres, com maiúscula, minúscula, número e caractere especial).
  2. Reinicie a aplicação. Na subida, a senha desse administrador é trocada, o bloqueio de login é zerado, os refresh tokens são revogados e a troca é registrada na auditoria, sem autor e sem a senha.
  3. Entre com a nova senha e **remova `APP_ADMIN_RESET_PASSWORD`** do ambiente. Enquanto ela estiver preenchida, cada subida registra um aviso para removê-la, e uma senha que o administrador trocar depois seria substituída de novo na próxima subida.

Só um administrador **ativo** é recuperado assim: se o login for de um operador, de um leitor, não existir ou for de um administrador inativo (outro administrador o reativa antes, na tela **Usuários** ou por `POST /api/v1/users/{id}/reactivate`), nada muda, a aplicação sobe normalmente e o log traz uma mensagem fixa que diz o motivo (sem repetir login nem senha). Uma senha que não cumpre a política também não derruba a subida: o log diz o que falta. Se a senha da variável já for a do administrador, nada é escrito. A variável é uma credencial no ambiente, então use-a só quando precisar. **Mantenha sempre pelo menos dois administradores**, para que um redefina a senha do outro pela tela.

#### Usuários de teste
Os usuários de teste (um por perfil) e as variáveis que os criam estão na seção 4.

#### Dados de demonstração
O script `scripts/demo-seed.sh` popula uma API que acabou de subir com dados fictícios, para demonstrar o sistema e fazer o teste exploratório: 7 leitores (um menor de idade, com responsável), 10 livros com 11 exemplares, 4 empréstimos (dois em atraso), uma devolução atrasada que deixa multa pendente e suspensão (política `BOTH`) e um leitor bloqueado. Quase tudo passa pela API; só as datas de atraso são ajustadas direto no banco, porque a API só empresta com a data de hoje.

**Só para demonstração: nunca rode contra produção nem contra o banco de desenvolvimento do `compose.yaml`.** O script foi feito para um PostgreSQL descartável do Testcontainers, e se protege assim:
- recusa rodar duas vezes (para se o catálogo não estiver vazio);
- exige exatamente um contêiner PostgreSQL do Testcontainers em execução (ou `PG_CONTAINER=<nome ou id>`) e confere que ele guarda o empréstimo que a API acabou de criar antes de alterar qualquer data.

```bash
# 1. API com banco descartável (o SPRING_DOCKER_COMPOSE_ENABLED=false evita tocar no banco do compose.yaml)
SPRING_DOCKER_COMPOSE_ENABLED=false APP_JWT_SECRET=<descartável, 32+ bytes> \
  APP_ADMIN_LOGIN=admin APP_ADMIN_PASSWORD=<descartável> ./mvnw spring-boot:test-run

# 2. Confira no log "Database: jdbc:postgresql://localhost:<porta>/test" e, em outro terminal, popule
ADMIN_PASSWORD=<a mesma APP_ADMIN_PASSWORD> scripts/demo-seed.sh
```

Variáveis opcionais: `API_URL` (padrão `http://localhost:8080`), `ADMIN_LOGIN` (padrão `admin`), `PG_CONTAINER`, e `OPERATOR_PASSWORD` para criar também o operador `operador` (omita se a API já subiu com `APP_OPERATOR_*`). Precisa de Docker, `curl` e `python3`.

### Verificação de saúde
A rota pública **http://localhost:8080/actuator/health** informa se a aplicação e o banco estão no ar (200 com `UP`, ou 503 com `DOWN` se a conexão com o banco falhar). É o único endpoint do Actuator exposto.

### Integração contínua
O workflow `.github/workflows/ci.yml` roda `./mvnw verify` (testes, Testcontainers e ArchUnit) com JDK 25 e em seguida constrói a imagem de contêiner (sem publicá-la; uma imagem que não constrói reprova o check) a cada push na `main` e a cada pull request. Se o build falhar, os relatórios de teste ficam disponíveis como artefato da execução por 7 dias. Nenhum segredo é necessário.

O workflow `.github/workflows/publish-image.yml` publica a imagem em `ghcr.io/riverfount/booksmanager` quando uma release é publicada no GitHub (enviar só a tag não publica): roda o `verify`, confere que a tag da release é uma versão e que o commit está na `main`, varre a imagem com o Trivy (só avisa) e publica com as etiquetas da versão e do commit, sem `latest`. Usa só o `GITHUB_TOKEN`, com permissão de gravar pacotes apenas no job que publica.

### Banco de dados
O PostgreSQL é executado em um container Docker, definido no arquivo **compose.yaml** na raiz do projeto. As tabelas são criadas e atualizadas por scripts do Flyway, na pasta **src/main/resources/db/migration**; as migrações atuais são: a **V1__create_catalog.sql**, que cria as tabelas do catálogo (`category`, `author`, `book`, `book_author`, `copy`), a **V2__create_reader.sql**, que cria a tabela de leitores (`reader`), a **V3__create_app_user.sql**, que cria a tabela dos usuários do sistema (`app_user`), a **V4__create_refresh_token.sql**, que cria a tabela dos refresh tokens (`refresh_token`), a **V5__add_login_lockout_to_app_user.sql**, que acrescenta o bloqueio temporário de login a `app_user`, a **V6__create_library_configuration.sql**, que cria a configuração da biblioteca (`library_configuration`), a **V7__create_loan.sql**, que cria as tabelas de empréstimos, multas e suspensões (`loan`, `fine`, `suspension`), a **V8__add_display_name_to_app_user.sql**, que acrescenta o nome de exibição a `app_user`, a **V9__add_return_condition_to_loan.sql**, que acrescenta a condição do exemplar na devolução a `loan`, a **V10__create_reservation.sql**, que cria a tabela das reservas (`reservation`), a **V11__add_loan_notices.sql**, que acrescenta à configuração da biblioteca os dias de antecedência do aviso de vencimento (`due_soon_notice_days`) e cria `loan_notice`, que registra cada e-mail de aviso já enviado para não repeti-lo, a **V12__create_audit_log.sql**, que cria a trilha de auditoria (`audit_log`), só de acréscimo (um gatilho recusa qualquer `UPDATE`), a **V13__convert_isbn10_to_isbn13.sql**, que converte os ISBN-10 já gravados em ISBN-13 e para a migração, dizendo quais livros colidem, se o mesmo livro estiver gravado nas duas formas, a **V14__add_version_to_book_and_author.sql**, que acrescenta a coluna `version` (lock otimista) a `book` e a `author`, a **V15__enable_unaccent.sql**, que habilita a extensão `unaccent` do PostgreSQL para a busca sem acentos, a **V16__audit_the_catalog.sql**, que amplia as ações e os alvos aceitos pela auditoria para a inativação e a reativação de livros, autores, categorias e exemplares, a **V17__create_reader_access.sql**, que dá ao leitor um acesso (perfil `READER` e `app_user.reader_id`, com um acesso ativo por leitor) e cria os links de convite e de redefinição de senha (`reader_access_token`, só com o hash), e a **V18__audit_reservation_cancellation.sql**, que amplia a auditoria para os eventos de acesso do leitor e para o cancelamento de reservas.

---

## 6. Tecnologias

As versões abaixo refletem o que está declarado no **pom.xml** e no **compose.yaml** nesta versão do projeto.

| Área | Tecnologias |
|---|---|
| Linguagem e framework | Java 25 · Spring Boot 4.1.2 |
| Web | Spring MVC (API REST) |
| Persistência | Spring Data JPA (Hibernate) · PostgreSQL 17 · Flyway |
| Segurança e validação | Spring Security · Bean Validation |
| Documentação da API | SpringDoc OpenAPI 3.1.0 (Swagger UI) |
| Mapeamento | MapStruct 1.6.3 |
| Monitoramento | Spring Boot Actuator |
| Testes | JUnit 5 · Mockito · Spring Boot Test (fatias de web, JPA e segurança) · Testcontainers (PostgreSQL) · ArchUnit 1.4.1 |
| Apoio ao desenvolvimento | Spring Boot DevTools · Spring Boot Docker Compose |
| Ambiente | Docker Compose · Maven 3.9.16 (wrapper) · Git/GitHub · GitHub Actions |

O front-end tem repositório próprio (seção 7).

## 7. Front-end

O front-end fica em [`booksmanager-web`](https://github.com/Riverfount/booksmanager-web): Vite · React 19 · TypeScript · Tailwind CSS 4 · React Router · TanStack Query · openapi-fetch (tipos gerados do OpenAPI desta API) · React Hook Form + Zod · Vitest. Ele não tem regra de negócio: tudo o que decide é a API.

## 8. Uso de inteligência artificial
Utilizei o Claude (Anthropic) como apoio no planejamento inicial do projeto, para discutir a arquitetura, definir a stack tecnológica e organizar as ideias deste documento. As decisões e a implementação são de minha responsabilidade.

## 9. Funcionalidades e telas

### Funcionalidades
- Cadastro de livros, autores, categorias, exemplares e leitores, com validação e inativação no lugar de exclusão.
- Empréstimo, devolução e renovação, com as regras de bloqueio (exemplar indisponível, leitor bloqueado, suspenso ou com multa pendente, limite de empréstimos e de renovações).
- Multas e suspensões por atraso, calculadas na devolução pela política configurável (multa, suspensão, as duas ou nenhuma).
- Reservas com fila de espera, exemplar guardado para quem reservou e expiração automática.
- Painel e relatórios, com exportação em PDF e CSV.
- Três perfis: o administrador faz tudo (inclusive usuários, configuração e auditoria); o operador cuida do dia a dia; o leitor, por convite, vê o acervo e cuida só do que é dele.

### Telas

As capturas são do front-end rodando com a API e dados fictícios.

**Tela de login**

![Tela de login](docs/screenshots/login.png)

**Painel com os indicadores do acervo e dos empréstimos**

![Painel com os indicadores do acervo e dos empréstimos](docs/screenshots/dashboard.png)

**Livros e exemplares, com a disponibilidade de cada título**

![Livros e exemplares, com a disponibilidade de cada título](docs/screenshots/books.png)

**Empréstimos: em aberto, atrasados e devolvidos, e o formulário de novo empréstimo**

![Empréstimos: em aberto, atrasados e devolvidos, e o formulário de novo empréstimo](docs/screenshots/loans.png)

**Regra de negócio: empréstimo recusado, com todos os motivos de uma vez (leitor suspenso e com multa pendente)**

![Regra de negócio: empréstimo recusado, com todos os motivos de uma vez (leitor suspenso e com multa pendente)](docs/screenshots/loan-refused.png)

**Regra de negócio: renovação recusada (leitor bloqueado)**

![Regra de negócio: renovação recusada (leitor bloqueado)](docs/screenshots/renewal-refused.png)

**Reservas: a fila de espera por livro**

![Reservas: a fila de espera por livro](docs/screenshots/reservations.png)

**Multas e suspensões geradas por devolução em atraso**

![Multas e suspensões geradas por devolução em atraso](docs/screenshots/fines.png)

**Relatórios: empréstimos em atraso, mais emprestados e situação do acervo**

![Relatórios: empréstimos em atraso, mais emprestados e situação do acervo](docs/screenshots/reports.png)

**Trilha de auditoria (só administrador)**

![Trilha de auditoria (só administrador)](docs/screenshots/audit.png)

**Área do leitor: a própria situação (limites, multas e se pode emprestar)**

![Área do leitor: a própria situação (limites, multas e se pode emprestar)](docs/screenshots/reader-area.png)

**Área do leitor: as próprias reservas**

![Área do leitor: as próprias reservas](docs/screenshots/reader-reservations.png)

## 10. Checklist do nível essencial

- [x] O sistema sobe sem erros seguindo a seção 5 (Como executar)
- [x] Cadastro completo de livros (cadastrar, listar, editar e inativar), com validação
- [x] Cadastro completo de categorias (cadastrar, listar, editar e inativar), com validação
- [x] Empréstimos ligados a leitores e exemplares (e exemplares ligados a livros e livros a categorias), com busca do leitor e do exemplar no formulário
- [x] Regra de negócio 1: o empréstimo é recusado, com todos os motivos de uma vez, para leitor bloqueado, suspenso ou com multa pendente e para exemplar indisponível.
- [x] Regra de negócio 2: a renovação é recusada quando há reserva esperando na fila do livro (e quando o leitor está bloqueado ou no limite de renovações).
- [x] Login com 3 perfis (administrador, operador e leitor), senhas criptografadas com BCrypt e acesso conforme o perfil
- [x] Painel com os indicadores na página inicial
- [x] Repositório no GitHub com commits frequentes
- [x] README com a visão do projeto, como executar, usuários de teste, funcionalidades e telas
- [x] Quadro Kanban atualizado

Observações sobre a adaptação ao projeto: livros, categorias e leitores com histórico são **inativados e nunca excluídos** (RN14), por isso "inativar" no lugar de "excluir"; o sistema tem um terceiro perfil, o leitor, além do administrador e do operador; e as regras 1 e 2 são as RN03/RN05/RN11 (recusa de empréstimo) e a RN07 (renovação). O front-end, em repositório próprio, e o Swagger da API (`/swagger-ui.html`) são os dois lugares onde cada item pode ser conferido.
