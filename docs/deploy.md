# Deploy — backend no Cloud Run, frontend na Vercel

Desenho e justificativas em
`docs/superpowers/specs/2026-07-27-deploy-cloud-run-vercel-design.md`.
Aqui ficam só os comandos, na ordem em que funcionam.

**Serviço no ar:** `https://kardec-api-391789792183.us-central1.run.app`
(projeto `dialogando-doutrina`, região `us-central1`).

## Duas armadilhas que já custaram um deploy cada

**1. `.gcloudignore` é obrigatório.** Sem ele o gcloud usa o `.gitignore` como
substituto — e `data/embeddings/` é gitignorado por ser regenerável. O build
falha em `COPY data/embeddings/`. Pior: ao criar o arquivo, tudo que o
`.gitignore` protegia precisa ser reexcluído à mão, **incluindo o `.env`**, que
senão sobe para o bucket de fontes do Cloud Build.

**2. Os padrões de modelo do provider não são os que você usa.** A primeira
revisão subiu sem `CHAT_MODEL` e todo `/chat` respondeu `generation_failed`
com 503 da Together, porque o padrão apontava para um modelo que a conta não
serve — enquanto local funcionava, já que o `.env` sobrescrevia. O padrão foi
corrigido em `config.py`, mas a lição fica: **o que o `.env` esconde, o deploy
revela.**

## 0. Antes de tudo: o índice

O container leva `data/embeddings/` assado dentro dele, então o índice precisa
existir e estar limpo **antes** do build.

```bash
# Reingerir com o modelo local: de graça, e a paridade medida em 2026-07-27
# (cosseno 0.999994) garante que consultas hospedadas batem neste índice.
# O EMBEDDING_PROVIDER vazio é obrigatório — sem ele a ingestão vai pela rede.
EMBEDDING_PROVIDER= uv run python -m src.ingestion.pipeline

# Confira que só a coleção de produção existe:
uv run python -c "
import chromadb
for c in chromadb.PersistentClient(path='data/embeddings/').list_collections():
    print(c.name, c.count())
"
# Esperado: kardec_docs 7339 — e mais nada.
# (era 7327 até 2026-07-29, quando `_build_id` passou a incluir `part`: sem ele
#  os dois "CAPÍTULO I" de Céu e o Inferno colidiam e 20 trechos se sobrescreviam;
#  e 7347 até 2026-08-02, quando `_closes_a_sentence` parou de cortar frase em
#  abreviatura e o item 18 do cap. XIII de A Gênese ganhou um subchunk; e 7348
#  até 2026-12-24, quando as notas da editora (FEB) saíram do corpus.)
```

Se aparecerem `kardec_docs_e5` ou `kardec_docs_gemini_*`, são lixo de avaliação
e não podem ir para a imagem:

```bash
uv run python -m scripts.build_production_index --out data/embeddings-prod
# depois aponte o Dockerfile/COPY para data/embeddings-prod, ou renomeie
```

## 1. gcloud: projeto e APIs

```bash
# Instale o SDK: https://cloud.google.com/sdk/docs/install
gcloud auth login
gcloud config set project SEU_PROJECT_ID      # o do número 391789792183
gcloud config set run/region us-central1

gcloud services enable \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  secretmanager.googleapis.com
```

## 2. Segredos

Chave em `--set-env-vars` fica no histórico do shell e na descrição do serviço.
Vai para o Secret Manager.

```bash
printf '%s' 'SUA_TOGETHER_KEY'   | gcloud secrets create together-api-key   --data-file=-
printf '%s' 'SUA_OPENROUTER_KEY' | gcloud secrets create openrouter-api-key --data-file=-

# A conta de serviço padrão do Cloud Run precisa ler os segredos:
PROJECT_NUMBER=$(gcloud projects describe $(gcloud config get-value project) --format='value(projectNumber)')
for S in together-api-key openrouter-api-key; do
  gcloud secrets add-iam-policy-binding $S \
    --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
    --role=roles/secretmanager.secretAccessor
done
```

## 3. Backend

`--source .` faz o Cloud Build construir o `Dockerfile` do repositório — não
precisa de docker instalado na sua máquina.

```bash
gcloud run deploy kardec-api \
  --source . \
  --region us-central1 \
  --allow-unauthenticated \
  --memory 512Mi \
  --cpu 1 \
  --min-instances 0 \
  --max-instances 3 \
  --concurrency 20 \
  --timeout 120 \
  --set-env-vars 'LLM_PROVIDER=openrouter,EMBEDDING_PROVIDER=openrouter,CHAT_MODEL=meta-llama/llama-3.3-70b-instruct,CONDENSER_MODEL=meta-llama/llama-3.3-70b-instruct' \
  --set-secrets 'TOGETHER_API_KEY=together-api-key:latest,OPENROUTER_API_KEY=openrouter-api-key:latest'
```

Por que esses números:

- `--min-instances 0` é a escala a zero que torna a conta ~US$0. O preço é o
  cold start; meça antes de decidir pagar por 1 instância acordada.
- `--max-instances 3` é freio de gasto, não de capacidade. Sem teto, um pico
  (ou um loop) vira fatura.
- `--concurrency 20`, não os 80 do padrão: as rotas são síncronas e esperam em
  LLM, então cada requisição ocupa uma thread do pool. 80 requisições
  simultâneas numa instância enfileiram no threadpool e estouram o timeout.
- `--memory 512Mi` só é possível porque torch saiu da imagem.

Pegue a URL:

```bash
gcloud run services describe kardec-api --region us-central1 --format='value(status.url)'
curl -s "$(gcloud run services describe kardec-api --region us-central1 --format='value(status.url)')/health"
```

## 4. Frontend

```bash
cd frontend
npx vercel --prod        # a primeira vez pergunta o projeto e cria
```

O `cd frontend` acima não é só conveniência: `getStaticPaths()` em
`frontend/src/pages/trilhas/[slug].astro` ancora em `process.cwd()`, e só
resolve porque o build roda com esse cwd. Ver o comentário naquele arquivo
antes de mudar como o build é disparado (por exemplo, de um script na raiz
do monorepo).

Defina `PUBLIC_API_URL` com a URL do Cloud Run nas variáveis de ambiente do
projeto na Vercel (Settings → Environment Variables) e refaça o deploy. O
`frontend/src/services/api.js:3` já lê essa variável. O prefixo é
`PUBLIC_`, não `VITE_` — desde a migração para Astro só variáveis com esse
prefixo chegam ao cliente, e essa troca já custou um `localhost:8000` dentro
do bundle de produção em 2026-08-09; `scripts/check_api_base.mjs` existe por
causa disso.

`frontend/public/` vai junto com o build, sem configuração nenhuma: o
`preview.png`, o `robots.txt`, o `sitemap.xml` e a página estática
`sobre/index.html` chegam ao ar do jeito que estão no repositório — não
precisam de `vercel.json`.

## 5. A segunda ida: CORS

O backend precisa saber a URL da Vercel, que só existe depois do passo 4.

```bash
gcloud run services update kardec-api \
  --region us-central1 \
  --update-env-vars 'CORS_ALLOWED_ORIGINS=https://SEU-APP.vercel.app'
```

## 6. Verificação

```bash
API=$(gcloud run services describe kardec-api --region us-central1 --format='value(status.url)')

curl -s "$API/health"                    # {"status":"ok"}
curl -s "$API/evangelho" | head -c 200   # passagem do dia (prova que o markdown foi copiado)
curl -s "$API/paths" | head -c 200       # trilhas (prova data/paths)
curl -s -X POST "$API/chat" -H 'Content-Type: application/json' \
  -d '{"question":"o que é o perispírito?"}' | head -c 400
```

O `/chat` funcionando é a prova de que a via de embedding hospedada é a única em
produção: não existe torch nessa imagem para a via local usar.

Meça o cold start (primeira requisição depois de ~15 min parado):

```bash
curl -s -o /dev/null -w 'cold start: %{time_total}s\n' "$API/health"
```

Se doer, `--min-instances 1` resolve — mas aí a conta deixa de ser ~US$0, então
é decisão com número na mão, não por precaução.

Depois do deploy do frontend, nesta ordem — cada passo prova algo que o
anterior não prova:

1. `https://dialogandodoutrina.com.br/sobre/` devolve a página estática, não o
   app. É a única das três que o build local não consegue provar — só o
   servidor real resolve (ou não) a barra final.
2. O card de compartilhamento em `developers.facebook.com/tools/debug`, **antes**
   de mandar o link para qualquer pessoa — o WhatsApp cacheia a prévia com
   força, então um erro descoberto depois do primeiro envio é caro de corrigir.
3. Google Search Console: registrar a propriedade e submeter o
   `https://dialogandodoutrina.com.br/sitemap.xml`.

## Redeploy: o comando do passo 3 é para a PRIMEIRA vez

**Todo merge na `main` já publica o backend.** O `.github/workflows/deploy.yml`
reconstrói o índice, sobe o serviço, confere `/health`, `/evangelho` e o CORS,
e move o Job do lembrete para a mesma imagem. Depois de mesclar um PR de
release, não rode `gcloud run deploy` à mão: em 2026-10-11 os dois correram
juntos e subiram duas revisões com um minuto de diferença. Sem estrago, porque
o código era o mesmo, mas o deploy manual fica para quando o código que vai
subir não passou pela `main`.

`--set-env-vars` **substitui o conjunto inteiro**. O serviço no ar hoje tem
`CHAT_MODEL`, `CONDENSER_MODEL` e `CORS_ALLOWED_ORIGINS`, que aquele comando não
lista — rodá-lo cru apaga os três, e perder `CHAT_MODEL` é exatamente a
armadilha nº 2 lá de cima (todo `/chat` em 503).

Num redeploy **manual**, omita os flags de env: o Cloud Run preserva a
configuração existente.

> **Isto já aconteceu, apesar de estar escrito aqui.** Em 2026-08-03 o job de
> deploy (`.github/workflows/deploy.yml`) rodava com
> `--set-env-vars 'LLM_PROVIDER=...,EMBEDDING_PROVIDER=...'` e apagou os três.
> `CHAT_MODEL` sobreviveu por acaso — o padrão do `config.py` já é o mesmo
> valor desde a armadilha nº 2. `CONDENSER_MODEL` caiu para o Qwen 7B sem
> ninguém ver. E `CORS_ALLOWED_ORIGINS` voltou ao padrão
> `http://localhost:5173`, o que **derrubou o site**: toda preflight do
> navegador virou `400 Disallowed CORS origin` e o frontend ficou preso em
> "Carregando trecho do dia…" — enquanto `/health`, `/evangelho`, `/paths` e
> `/chat` respondiam 200 no curl, porque curl não manda `Origin` nem obedece à
> resposta. O deploy foi reportado como verde.
>
> **Na CI a regra é a inversa da manual:** o job declara o conjunto **inteiro**,
> o que torna a substituição correta em vez de destrutiva, e o serviço no ar
> deixa de ser a fonte da verdade. Variável nova no serviço tem de entrar
> naquele arquivo também. Como o valor do CORS tem vírgulas, o separador vira
> `@` pelo prefixo `^@^`. E o job passou a fazer uma preflight de verdade
> depois de subir — o único lugar onde essa falha é observável, já que
> `TestClient` não emite preflight (ver o comentário do middleware em
> `src/api/main.py:13-16`).

```bash
gcloud run deploy kardec-api --source . --region us-central1 \
  --allow-unauthenticated --memory 512Mi --cpu 1 \
  --min-instances 0 --max-instances 3 --concurrency 20 --timeout 120
```

Para mudar **uma** variável sem tocar nas outras, `--update-env-vars`. Quando o
valor contém vírgula (o caso do CORS), o delimitador precisa ser trocado:

```bash
gcloud run services update kardec-api --region us-central1 \
  --update-env-vars '^@^CORS_ALLOWED_ORIGINS=https://kardec-study-assistant.vercel.app,https://dialogandodoutrina.com.br,https://www.dialogandodoutrina.com.br'
```

**Confira o tráfego depois de subir.** Em 2026-07-28 o serviço estava com o
tráfego preso numa revisão antiga e uma tag `probe` órfã: o deploy do dia
anterior tinha subido e nunca entrado no ar, servindo 0% — e a saída do gcloud
reporta a revisão *com tag*, não a que acabou de ser criada, o que faz a
confusão passar despercebida.

```bash
gcloud run services describe kardec-api --region us-central1 \
  --format='yaml(spec.traffic,status.latestReadyRevisionName)'
gcloud run services update-traffic kardec-api --region us-central1 --to-latest
```

### O Job do lembrete não se atualiza sozinho

`gcloud run jobs create` fixa a imagem no momento em que o Job é criado. Um
redeploy da API publica uma imagem nova e **não** mexe no Job: ele continua
rodando o código antigo, indefinidamente, sem erro nenhum. Foi o que aconteceu:
o Job rodou uma imagem de 2026-08-28 até 2026-10-11, atravessando todos os
deploys do meio.

**No merge na `main` isto é automático:** o último passo do
`.github/workflows/deploy.yml` move o Job para a imagem do serviço, só depois
de o serviço passar no `/health` e na preflight de CORS, e falha se as duas não
baterem. **Num deploy manual continua sendo com você**, depois de cada redeploy:

```bash
IMAGEM=$(gcloud run services describe kardec-api --region us-central1 \
  --format='value(spec.template.spec.containers[0].image)')
gcloud run jobs update kardec-push --region us-central1 --image "$IMAGEM"
```

## 7. Log de conversas: o sink para BigQuery

O stdout do container já vai para o Cloud Logging. O sink dá durabilidade além
dos 30 dias e uma linguagem de consulta melhor que o Logs Explorer. Nada no app
muda. Desenho em
`docs/superpowers/specs/2026-07-28-log-de-sessao-e-feedback-design.md`.

Faça **depois** de o backend novo estar no ar: um sink criado antes de as linhas
existirem produz uma tabela vazia e a impressão de que não funcionou.

```bash
PROJECT=dialogando-doutrina

# 31536000s = 12 meses, a retenção declarada na spec. Retenção exercida por
# configuração, não por inércia.
bq --location=us-central1 mk --dataset --default_table_expiration 31536000 \
  "${PROJECT}:kardec_logs"

gcloud logging sinks create kardec-conversas \
  "bigquery.googleapis.com/projects/${PROJECT}/datasets/kardec_logs" \
  --log-filter='resource.type="cloud_run_revision"
    AND resource.labels.service_name="kardec-api"
    AND (jsonPayload.event="chat_turn" OR jsonPayload.event="feedback")' \
  --use-partitioned-tables
```

**A armadilha:** o sink escreve com uma conta de serviço própria, criada junto
com ele, que **não nasce com permissão**. Sem o passo abaixo o sink existe,
aparenta estar certo e não escreve nada.

```bash
SINK_SA=$(gcloud logging sinks describe kardec-conversas --format='value(writerIdentity)')
gcloud projects add-iam-policy-binding "$PROJECT" \
  --member="$SINK_SA" --role=roles/bigquery.dataEditor
```

Verificação (o sink não é instantâneo; espere de 2 a 5 minutos):

```bash
API=$(gcloud run services describe kardec-api --region us-central1 --format='value(status.url)')
curl -s -X POST "$API/chat" -H 'Content-Type: application/json' \
  -H 'X-Session-Id: teste-do-sink' \
  -d '{"question":"o que é o perispírito?"}' > /dev/null

bq ls kardec_logs   # o nome da tabela varia com o tipo de log
bq query --use_legacy_sql=false \
  'SELECT jsonPayload.session_id, jsonPayload.mode, jsonPayload.question
   FROM `dialogando-doutrina.kardec_logs.run_googleapis_com_stdout`
   WHERE jsonPayload.session_id = "teste-do-sink"'
```

## Lembrete por push

Uma vez só, no projeto GCP que já roda a API.

```bash
# 1. Firestore em modo nativo, na mesma região do Cloud Run.
gcloud services enable firestore.googleapis.com
gcloud firestore databases create --location=us-central1 --type=firestore-native

# São **duas** coleções, e a separação é a salvaguarda: `push_subscriptions`
# guarda um registro por aparelho e não cruza com nada; `daily_reflection`
# guarda a mesma explicação para todo mundo e não guarda nada de ninguém.
# Nenhuma das duas ganha campo da outra.

# 2. Chaves VAPID. A pública vai para o build do frontend; a privada, para o
#    Secret Manager, pelo mesmo caminho das chaves de LLM.
#
# O formato importa e não é o mesmo dos dois lados: o navegador quer o ponto
# público não comprimido (65 bytes) em base64url, e o pywebpush quer o escalar
# privado (32 bytes) em base64url. As duas linhas abaixo produzem exatamente
# isso — foram executadas antes de entrarem aqui.
uv run python - <<'PY'
import base64
from py_vapid import Vapid01
from cryptography.hazmat.primitives import serialization

v = Vapid01()
v.generate_keys()

publica = base64.urlsafe_b64encode(
    v.public_key.public_bytes(
        serialization.Encoding.X962,
        serialization.PublicFormat.UncompressedPoint,
    )
).decode().rstrip("=")

privada = base64.urlsafe_b64encode(
    v.private_key.private_numbers().private_value.to_bytes(32, "big")
).decode().rstrip("=")

print("PUBLIC  (PUBLIC_VAPID_KEY, na Vercel):", publica)
print("PRIVATE (vapid-private-key, no Secret Manager):", privada)
PY

printf '%s' 'A_CHAVE_PRIVADA' | gcloud secrets create vapid-private-key --data-file=-
gcloud secrets add-iam-policy-binding vapid-private-key \
  --member="serviceAccount:$(gcloud projects describe $(gcloud config get-value project) \
    --format='value(projectNumber)')-compute@developer.gserviceaccount.com" \
  --role=roles/secretmanager.secretAccessor

# 3. O Job: MESMA imagem da API, outro comando. Nenhuma superfície pública.
#
# A imagem é lida do serviço que está no ar em vez de escrita à mão: a API sobe
# com `--source .`, então quem escolhe o nome do repositório é o Cloud Build, e
# um caminho chutado aqui falha na hora de criar o Job.
IMAGEM=$(gcloud run services describe kardec-api --region us-central1 \
  --format='value(spec.template.spec.containers[0].image)')

# --max-retries 0: uma execução repetida manda o lembrete de novo. O dispatch
# não tem idempotência (isso exigiria um sexto campo no registro, recusado), e
# pular um tique horário custa menos que uma notificação duplicada.
#
# O `=` em --command e --args é obrigatório: sem ele o gcloud lê o `-m` como
# uma flag dele mesmo e recusa o comando com "argument --args: expected one
# argument". (Este comentário ficava NO MEIO do comando abaixo até 2026-10-11:
# um `#` depois de uma linha terminada em `\` encerra o comando ali, e o resto
# virava lixo.)
#
# As chaves de LLM e embeddings não são opcionais: o Job aquece a reflexão do
# dia rodando o Explicador inteiro antes de enviar. Ele foi criado só com as
# VAPID, então todo aquecimento falhava e o cache nunca estava pronto às 08:00.
# E as duas metades valem juntas: só com TOGETHER_API_KEY a busca dos itens
# relacionados falha calada, o aquecimento "dá certo" e uma reflexão SEM itens
# relacionados fica em cache para todo mundo o dia inteiro. O conjunto é o
# mesmo do serviço — `APP_ENV`/`APP_SECRETS` no `.github/workflows/deploy.yml`.
gcloud run jobs create kardec-push \
  --image "$IMAGEM" \
  --region us-central1 \
  --command=/app/.venv/bin/python \
  --args=-m,src.push.dispatch \
  --max-retries 0 \
  --set-secrets 'VAPID_PRIVATE_KEY=vapid-private-key:latest,TOGETHER_API_KEY=together-api-key:latest,OPENROUTER_API_KEY=openrouter-api-key:latest' \
  --set-env-vars '^@^VAPID_PUBLIC_KEY=A_CHAVE_PUBLICA@LLM_PROVIDER=openrouter@EMBEDDING_PROVIDER=openrouter@CHAT_MODEL=meta-llama/llama-3.3-70b-instruct@CONDENSER_MODEL=meta-llama/llama-3.3-70b-instruct'

# Sem esta permissão o Scheduler recebe 403 a cada hora, em silêncio, e
# nenhum lembrete chega — com todo o resto aparentemente configurado.
CONTA="$(gcloud projects describe $(gcloud config get-value project) \
  --format='value(projectNumber)')-compute@developer.gserviceaccount.com"

gcloud run jobs add-iam-policy-binding kardec-push \
  --region us-central1 \
  --member="serviceAccount:${CONTA}" \
  --role=roles/run.invoker

# Sem esta permissão as três rotas /push/* devolvem 500 (a API não consegue
# ler nem escrever no Firestore) e o Job falha em silêncio a cada hora,
# só um `PermissionDenied` no log — com tudo o mais parecendo configurado
# corretamente. A conta padrão do Cloud Run não tem acesso ao Firestore por
# padrão; sem o Editor legado do projeto, este passo é obrigatório.
gcloud projects add-iam-policy-binding "$(gcloud config get-value project)" \
  --member="serviceAccount:${CONTA}" \
  --role=roles/datastore.user

# 4. O Scheduler, de hora em hora.
#
# A cadência e a janela de envio (push_window_minutes, 60) têm de continuar
# iguais. Se uma mudar sem a outra: cadência menor que a janela manda o
# lembrete duas vezes, cadência maior que a janela faz alguém não receber
# nunca — em silêncio, que é pior.
#
# ⚠️ ORDEM DE OPERAÇÕES NO DEPLOY: o Scheduler tem de passar para hourly
# ANTES do código com a janela ampliada subir. A ordem inversa (código antes,
# Scheduler depois) manda múltiplas notificações por dia enquanto estão fora
# de sincronia. Medido em 2026-08-30:
#
#   scheduler */15  + código 60min  → 4 notificações/pessoa/dia
#   scheduler 0 *   + código 60min  → 1 notificação/pessoa/dia
#   scheduler 0 *   + código 15min  → 1 notificação/pessoa/dia (transitório)
#
# O Scheduler já foi movido para `0 * * * *` em 2026-08-30, então o próximo
# deploy fica seguro independentemente.
#
# ⚠️ MESMA CLASSE DE PROBLEMA, NO PAR FRONTEND/BACKEND: o frontend tem de
# subir antes do backend, ou junto — nunca depois. Se o Cloud Run subir
# primeiro, o bundle antigo ainda oferece "08:07" no seletor enquanto a
# janela de envio já está em 60 minutos no backend; quem assina nesse
# intervalo é entregue às 09:00, uma hora depois do que a tela prometeu — em
# silêncio, a mesma classe de falha do F1 do review, só que limitada à janela
# do deploy.
#
gcloud scheduler jobs create http kardec-push-tick \
  --location us-central1 \
  --schedule '0 * * * *' \
  --uri "https://us-central1-run.googleapis.com/apis/run.googleapis.com/v1/namespaces/$(gcloud config get-value project)/jobs/kardec-push:run" \
  --http-method POST \
  --oauth-service-account-email "${CONTA}"
```

E na Vercel, a variável de ambiente do frontend: **`PUBLIC_VAPID_KEY`** com a
chave pública. O prefixo é `PUBLIC_`, não `VITE_` — o Astro só expõe ao
cliente as variáveis com esse prefixo, e trocar isso foi o que gravou
`localhost:8000` dentro do bundle de produção em 2026-08-09.

Depois de configurar `PUBLIC_VAPID_KEY` na Vercel e rodar o build de produção,
rode `node scripts/check_vapid_key.mjs` (raiz do repo) — ele confirma que a
chave chegou de verdade ao bundle. Enquanto a variável não estiver configurada
ele apenas avisa (`AVISO`, saída 0); só falha se a chave estiver presente e
malformada. Não está na CI de propósito — ver o comentário no topo do arquivo.

**Rotacionar o par VAPID quebra toda inscrição existente, para sempre.**
`pushManager.subscribe` no navegador levanta exceção ao ser chamado contra uma
`applicationServerKey` diferente da que gerou a assinatura original — quem já
tinha o lembrete ligado passa a ver só a falha genérica ("Não deu certo
agora"), sem nenhum jeito de o app corrigir isso sozinho. A única saída é a
pessoa limpar os dados do site e ligar de novo. Rotacionar as chaves, portanto,
significa avisar quem usa o lembrete para reativá-lo — não é uma troca
transparente.

`VAPID_PUBLIC_KEY` é passada ao Job (`--set-env-vars` no passo 3 acima) mas
nenhum código Python lê `settings.vapid_public_key` — só `VAPID_PRIVATE_KEY` é
usada para assinar o envio. Ela fica ali por simetria com a privada (as duas
chaves do par visíveis juntas no comando que cria o Job) e não é exigida pelo
Job; não há necessidade de removê-la.
