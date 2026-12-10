# Plano de implantação — Books Manager

Plano de implantação da versão 1.2.0 do Books Manager, para a biblioteca de uma escola (cliente fictício, o mesmo do [guia de implantação](implantacao.md): `biblioteca.escola.org.br`). O guia diz **como** subir, atualizar, voltar atrás e fazer backup; este plano diz **quando, com quem e com que cuidados** a biblioteca passa a usar o sistema.

> As seções 1 a 6 estão preenchidas. As seções 7 e 8 serão preenchidas em 27/01/2027, depois da validação em um clone novo do repositório.

## 1. Identificação

| | |
|---|---|
| **Sistema** | Books Manager: API REST (Java e Spring Boot) e front-end (React e Tailwind CSS, repositório `booksmanager-web`) |
| **Versão a implantar** | 1.2.0 |
| **Responsável pela implantação** | Vicente Marçal |
| **Empresa (cliente)** | Biblioteca da escola fictícia do guia de implantação (`biblioteca.escola.org.br`): biblioteca escolar pequena, com cerca de 3.000 exemplares e 400 leitores (números do cenário fictício) |
| **Entrada em produção prevista** | 08/02/2027 (segunda-feira, início do ano letivo), em piloto |

## 2. Objetivo e escopo

**Objetivo:** substituir o caderno e a planilha de empréstimos da biblioteca por um sistema que controla o acervo, os empréstimos, as devoluções, as multas e as suspensões, e que não deixa emprestar quando uma regra da biblioteca manda recusar. A implantação deve ser reversível: se o piloto falhar, a biblioteca volta ao caderno sem perder o que já fez.

**Dentro do escopo:**
- Acervo: livros, autores, categorias e exemplares.
- Empréstimo, renovação e devolução, com a política de multa e de suspensão da configuração da biblioteca.
- Reservas e fila de espera.
- Leitores (inclusive menores de idade) e o acesso do leitor para consultar, reservar e renovar.
- Usuários do sistema nos perfis administrador e operador, relatórios e trilha de auditoria.
- A pilha de produção: Nginx com HTTPS, front-end, API e PostgreSQL, com backup diário e teste de restauração mensal.

**Fora do escopo:**
- Aplicativo para celular (o front-end é responsivo e roda no navegador).
- Integração com outros sistemas da escola (matrícula, financeiro) e login único.
- Empréstimo entre bibliotecas e catalogação por padrões bibliográficos além do cadastro de livros.
- Publicação na nuvem e alta disponibilidade (um servidor, um banco).

## 3. Infraestrutura necessária

| Componente | Especificação | Observação |
|---|---|---|
| Servidor | Linux com Docker e o plugin Docker Compose; 2 vCPU, 2 GB de memória, 20 GB de disco | O guia diz que 1 GB basta; 2 GB deixa folga, porque a API ociosa já usa cerca de 950 MiB e a JVM usa até 75% da memória do contêiner (guia, seção 5.1) |
| Aplicação | Contêiner Java 25 (imagem `ghcr.io/riverfount/booksmanager`, versão 1.2.0), perfil `prod`, porta 8080 apenas na rede interna | Em produção só o Nginx publica portas (80 e 443) |
| Banco de dados | PostgreSQL 17 em contêiner, com volume `postgres_data` | O curso usa MySQL; este projeto usa PostgreSQL (extensão `unaccent` para a busca sem acentos). Nunca usar `down -v` |
| Front-end e proxy | Contêiner `web` (imagem `ghcr.io/riverfount/booksmanager-web`) e Nginx 1.28 com TLS, na mesma origem da API | O certificado do Let's Encrypt vale para o servidor real; nos ensaios usa-se um autoassinado |
| Memória e disco | Pilha ociosa: API ~950 MiB, PostgreSQL ~46 MiB, Nginx ~14 MiB, front-end ~10 MiB; imagens somam cerca de 1 GB | Medidas do guia, seção 5.1. Volume do banco: poucos MB com o acervo vazio; acompanhar com `docker system df` e `df -h` |
| Rede e acesso | Domínio `biblioteca.escola.org.br` apontando para o servidor; portas 80 e 443 liberadas; 8080 e 5432 fechadas | O Nginx limita o login a 5 tentativas por minuto por endereço |
| Estações dos usuários | Computadores do balcão e da direção com navegador atual (Chrome, Firefox ou Edge); sem instalação | Os leitores acessam de qualquer navegador, inclusive no celular |
| Cópia de segurança (backup) | `pg_dump` diário às 02:30, retenção de 14 dias no servidor e 90 dias em remoto criptografado (`rclone` com `crypt`); teste de restauração automático no dia 1 de cada mês; aviso de falha por ping | Guia, seção 7. Guardar o `.env.prod` e a senha do `crypt` fora do servidor |

## 4. Método de implantação

**Método escolhido:** piloto.

**Justificativa:** uma biblioteca escolar pequena aguenta duas semanas de trabalho em dobro, e o risco do primeiro dia é baixo, mas uma falha no balcão no meio do período de empréstimos seria visível para os alunos. No piloto, só o balcão passa a usar o sistema, com um grupo pequeno de leitores, e o caderno continua valendo como cópia. A implantação direta arriscaria o acervo todo no primeiro dia, e a paralela de toda a escola exigiria registrar tudo duas vezes sem nenhuma vantagem para uma biblioteca deste tamanho.

**Como será feito:**
1. Subir a pilha de produção no servidor, conferir a saúde e fazer o primeiro backup à mão (D-10 a D-3).
2. Cadastrar o acervo e os leitores do piloto antes da data de entrada, e treinar a bibliotecária e a direção (D-7 a D-3).
3. Na segunda-feira D (08/02/2027), a bibliotecária registra todos os empréstimos e devoluções no sistema e **também no caderno**, durante a primeira semana, com um grupo de 2 turmas.
4. Ao fim da primeira semana, comparar o caderno com o sistema; se não houver divergência, abrir para todos os leitores na segunda semana e parar de usar o caderno.
5. Se algo grave acontecer, voltar ao caderno (nenhum dado do caderno ficou fora do sistema ou vice-versa) e restaurar o último backup, como descrito no guia de implantação (seção 7.4).

## 5. Migração de dados e treinamento

**Há dados a migrar?** Sim: o acervo (título, autor, ISBN, exemplares com o código de patrimônio), a lista de leitores e os empréstimos em aberto no caderno, que vêm da planilha da biblioteca.

**Como serão migrados:** pelo próprio sistema, sem script SQL no banco de produção. O acervo e os leitores são cadastrados pelas telas (o ISBN preenche os dados do livro quando o serviço externo responde, e o código de patrimônio pode usar a sugestão do sistema, `PAT-00001`). Os empréstimos em aberto são registrados na data da implantação, com o prazo contado a partir dela. O histórico antigo do caderno fica arquivado em papel e não é migrado.

**Treinamento:**
- **Quem:** a bibliotecária (operadora) e a pessoa da direção (administradora); os leitores aprendem com um aviso no balcão.
- **Quanto tempo:** uma sessão de 2 horas no D-3 com a bibliotecária (cadastro, empréstimo, devolução, renovação, multa e reserva) e outra de 1 hora com a direção (usuários, configuração da biblioteca, relatórios e trilha de auditoria).
- **Forma e material:** na própria instalação, com dados de teste, usando as histórias de usuário do projeto ([`use-case.md`](use-case.md)) como roteiro e um aviso impresso no balcão para os leitores. A bibliotecária faz as operações; o responsável pela implantação só observa.

## 6. Cronograma

*D = dia da entrada em produção (08/02/2027). D-7 = sete dias antes (01/02/2027).*

| Quando | Atividade | Responsável | Duração |
|---|---|---|---|
| D-10 (29/01) | Preparar o servidor: Docker, domínio apontado, portas 80 e 443 abertas, certificado do Let's Encrypt; subir a pilha com o `.env.prod` e conferir a saúde (guia, seção 5) | Responsável pela implantação | 3 h |
| D-10 (29/01) | Configurar o backup diário e o aviso de falha; fazer o primeiro backup à mão e um teste de restauração | Responsável pela implantação | 2 h |
| D-7 (01/02) | Criar o administrador e o operador; ajustar a configuração da biblioteca (prazo de empréstimo, limites, multa e suspensão) | Direção e responsável pela implantação | 1 h |
| D-7 a D-3 | Cadastrar autores, categorias, livros e exemplares do acervo; cadastrar os leitores do piloto | Bibliotecária | 12 h, em dias alternados |
| D-3 (05/02) | Treinamento da bibliotecária e da direção; ensaio de um empréstimo, uma renovação, uma devolução com atraso e uma reserva | Responsável pela implantação | 3 h |
| D-1 (07/02) | Conferir a pilha, fazer um backup e confirmar que o caderno e o sistema começam iguais; imprimir o aviso do balcão | Responsável pela implantação e bibliotecária | 1 h |
| D (08/02) | Entrada em produção, em piloto: empréstimos e devoluções do dia no sistema e no caderno; responsável disponível durante o expediente | Bibliotecária, com apoio do responsável pela implantação | o expediente |
| D+1 a D+4 | Acompanhar o piloto: conferir o caderno com o sistema no fim de cada dia; anotar dúvidas e erros | Bibliotecária e responsável pela implantação | 15 min por dia |
| D+5 (13/02) | Revisão do piloto: comparar o caderno com o sistema, ver os logs (`docker compose logs app`), conferir o backup e decidir se abre para todos | Direção, bibliotecária e responsável pela implantação | 1 h |
| D+6 a D+14 (14 a 22/02) | Abrir o acesso a todos os leitores e parar de usar o caderno; acompanhar o primeiro teste de restauração mensal e corrigir o que o piloto apontou | Bibliotecária e responsável pela implantação | 15 min por dia |

## 7. Riscos e plano de contingência

*(preenchida em 27/01/2027)*

| Risco | Probabilidade | Impacto | Como prevenir | O que fazer se acontecer |
|---|---|---|---|---|
| | | | | |

## 8. Validação da implantação

*(preenchida em 27/01/2027, em um clone novo do repositório)*

| # | Verificação | Resultado |
|---|---|---|
| 1 | A pilha sobe com `docker compose --env-file .env.prod -f compose.prod.yaml up -d --build` em um clone novo | |
| 2 | Os quatro contêineres (`postgres`, `web`, `app`, `nginx`) aparecem como `running` em `docker compose ps`, com `postgres`, `web` e `app` saudáveis | |
| 3 | As tabelas foram criadas no PostgreSQL (`\dt`) | |
| 4 | Login de administrador e de operador | |
| 5 | Operação principal registrada e regra de negócio bloqueando (empréstimo recusado, 422) | |
| 6 | Os dados continuam depois de `docker compose down` (sem `-v`) e `up -d` | |
| 7 | Nenhuma senha no GitHub (`.env.prod` fora do repositório) | |

## Anexo: arquivos de implantação e o modelo do curso

O modelo do curso pressupõe MySQL e nomes de arquivo próprios. Este projeto usa PostgreSQL, uma pilha de produção com Nginx, e mantém os nomes que já tinha:

| O modelo do curso | Neste projeto |
|---|---|
| `Dockerfile` | `Dockerfile` |
| `.dockerignore` | `.dockerignore` |
| `compose.yaml` (produção) | `compose.prod.yaml` (o `compose.yaml` é o de desenvolvimento) |
| `.env.exemplo` | `.env.prod-sample` (também `.env-sample` e `.env.backup-sample`) |
| `application-prod.yml` | `src/main/resources/application-prod.properties` |
| `.env` fora do GitHub | `.env.prod`, `.env` e `.env.backup`, todos no `.gitignore` |
| `docker compose up -d --build` | `docker compose --env-file .env.prod -f compose.prod.yaml up -d --build` |
| MySQL 8.4 | PostgreSQL 17 |
| Java 21 | Java 25 |
| `SHOW TABLES;` | `\dt` no `psql` |
| Ambiente de validação: Codespace novo | Clone novo do repositório, em uma máquina local |
