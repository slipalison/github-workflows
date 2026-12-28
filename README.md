# github-workflows

Esteira de CI/CD reutilizável. Um repositório de aplicação chama **um** workflow
e recebe lint, testes, cobertura com piso, imagem com portão de vulnerabilidade,
sete varreduras de segurança, Sonar com Quality Gate, a versão semântica
decidida pelos commits, e o commit no GitOps — com tudo o que pode ser paralelo
rodando em paralelo.

```yaml
jobs:
  esteira:
    permissions: { contents: write, packages: write, security-events: write, actions: read }
    uses: slipalison/github-workflows/.github/workflows/pipeline.yml@main
    with:
      componentes: '[{"nome":"app","linguagem":"python","cobertura":80}]'
      imagem: ghcr.io/slipalison/meu-app
      app: meu-app
      sonar_projeto: slipalison_meu-app
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
      GITOPS_SSH_KEY: ${{ secrets.GITOPS_SSH_KEY }}
```

Exemplos completos e comentados em [`exemplos/`](exemplos/): Python simples,
repositório poliglota .NET + dois frontends, monorepo Rust + React numa imagem
só, repositório privado, e app desktop Rust/Tauri testado em Linux e Windows
([`ci-rust-desktop.yml`](exemplos/ci-rust-desktop.yml)).

## O mínimo exigido

Todo repositório de aplicação entra pelo `pipeline.yml`, seja serviço, pacote
ou app desktop. Chamar as peças avulsas também funciona, e é esse o problema:
`versao` + `qualidade` + `lancar` publicam uma release sem varredura de
segurança, sem Sonar e sem portão, e nada no painel diz que faltou alguma
coisa. O `ddc-control` publicou a v0.1.0 assim, e só deixou de publicar em
2026-09-28.

| Etapa | Exigida | O que o `Portao` faz |
|---|---|---|
| `qualidade`: lint, testes e cobertura | sempre | reprova se falhar. O piso é o `cobertura` de cada componente, e `0` desliga o piso daquele componente |
| `seguranca`: Gitleaks, TruffleHog, Semgrep, Trivy (SCA) e SBOM | sempre | reprova se falhar. Só sai pulada num push na branch de produção com `seguranca_na_main: false` |
| `sonar`: análise e Quality Gate | sempre, ou dispensa escrita | reprova se falhar, e **reprova também sem `sonar_projeto` e sem `sonar_dispensa`**. A dispensa aparece no painel e num `::warning::` em todo run |
| `versao`: Conventional Commits | sempre, salvo `versionar: false` | reprova commit fora do padrão |
| CodeQL | em repositório público | não confere: `linguagens_codeql` vazio desliga, porque em privado sem GHAS ele não tem onde publicar ([Sonar para todo mundo](#sonar-para-todo-mundo-público-e-privado)) |
| `imagem` e `publicar` | só em serviço | pulados com `imagem` e `app` vazios |

O `Portao` é um check só, e é ele que vai no ruleset da branch de produção,
como status check obrigatório. O nome é o do job que chama mais `/ Portao`:
`esteira / Portao` nos exemplos. Sem esse check no ruleset, um PR com a
esteira vermelha continua mergeável.

---

## O desenho

```
        ┌─ versao     (próxima versão, pelos commits)
        ├─ qualidade  (N componentes, N jobs paralelos)
push ───┼─ imagem     (build → varre → publica)          ─── portão ─── publicar ─── lancar
        ├─ sonar      (análise + Quality Gate)                          (GitOps)    (alias, tag, release)
        └─ seguranca  (6 varreduras num job)                                 só na main
```

O relógio é o do job mais lento, não a soma.

### A mudança que mais importa

A esteira anterior daqui era `testes → imagem → publicar`. Três etapas em fila,
e a do meio esperava por um motivo que não se sustenta: `docker build` não
depende de `pytest`. O que não pode acontecer é imagem de código reprovado
**chegar ao cluster** — e quem impede isso é o `publicar`, não o `imagem`. Uma
tag `sha-<commit>` no registro de um commit que falhou não machuca ninguém:
ninguém a referencia, e o GitOps nunca a aponta.

Medido no `demo-python` em 2026-09-13, e o resultado não é o que a intuição
sugere:

| | Jobs | Relógio |
|---|---|---|
| Esteira antiga, em fila | 3 | **78s** |
| Esteira nova, em paralelo | 13 | **100s** |

A nova é 22 segundos **mais lenta**, e faz sete varreduras de segurança, Sonar e
piso de cobertura que a antiga não fazia. Somados em fila, esses mesmos jobs
dariam ~5 minutos.

O paralelismo não encurtou o que já existia — ele absorveu o que faltava. Esse
é o ganho real, e vale dizer assim em vez de anunciar um número menor.

O job `imagem` sozinho subiu de 43s para 79s, de propósito: ele agora constrói,
varre e **só então** publica.

### Ambiente de preview: o que a esteira já entrega

Todo app desta esteira pode ter um **ambiente efêmero por pull request**:
label `preview` no PR e ele sobe em `https://pr-<N>-<app>.alisonamorim.com`,
atrás do Cloudflare Access, com banco próprio se o app tiver banco; fechar,
mergear ou tirar a label apaga tudo. O desenho inteiro está em
`distros-setup/proxmox/PLANO-PREVIEW.md`.

**Da esteira, o app não precisa fazer nada**: o job `imagem` já publica a tag
que o preview pede (abaixo). O que falta é do lado do cluster, e são três
passos uma vez por app — a lista está no README do `homelab-gitops`, seção
*Ambientes de preview*, junto do arquivo que liga o preview:

1. `apps/<app>/preview.yaml` no `homelab-gitops`, com `repositorio:`;
2. a label no repositório do app: `gh label create preview -R slipalison/<repo>`;
3. se o app tem login externo, `https://pr-*.alisonamorim.com` cadastrado no
   provedor.

Usar, depois disso: `gh pr create --label preview`, ou
`gh pr edit <N> --add-label preview` num PR aberto. O ambiente nasce quando
este job publica a imagem do PR; cada push novo troca a imagem.

#### A tag de preview: `pr-<número>-<7 do head>`

Num pull request, a imagem sai com **dois nomes para o mesmo digest**:
`sha-<merge commit>` e `pr-<número>-<7 primeiros do SHA do head do PR>`. O
segundo existe para o ambiente de preview do cluster (o ApplicationSet
`previews` do `homelab-gitops`, desenho em
`distros-setup/proxmox/PLANO-PREVIEW.md`): o gerador de pull request do ArgoCD
só conhece o SHA do head, e o `sha-` do PR é o do merge commit que o GitHub
monta. Sem um nome que os dois lados sabem calcular, o preview pediria uma tag
que não existe.

Duas coisas que valem saber:

- **O preview roda o merge commit**, não o head sozinho — é o que entra na
  `main` se o PR for aceito;
- **a frase de cima deixa de valer para esta tag**: o `imagem` corre em
  paralelo com os testes, então um preview pode subir com código que a
  `qualidade` reprovou. É o comportamento desejado num ambiente de validação;
  o que continua barrando é o portão do Trivy, que vem **antes** do push.

#### Site na Cloudflare: o mesmo preview, sem cluster

Site publicado como Worker (`cloudflare: true`) não passa pelo ArgoCD, então
quem cria e quem apaga o preview é a própria esteira, pelo
[`cloudflare-preview.yml`](.github/workflows/cloudflare-preview.yml):

| Evento do PR | O que acontece |
|---|---|
| aberto, push novo, reaberto | depois do **mesmo portão da produção**, um Worker `<repo>-pr-<N>` com a rota `pr-<N>.<domínio>/*`, marcado como "não indexar", e um comentário no PR com o link (um só, atualizado a cada push) |
| fechado, com merge ou sem | apaga a rota e o Worker: o endereço deixa de responder. É o único job que roda no `closed` |

Diferenças para o preview do cluster: vale para todo PR do próprio repositório
(fork e Dependabot ficam de fora, porque não recebem os secrets), sem label;
roda o build que **passou** nos testes; e é público, com `noindex`. Para
fechar atrás de login, um app do Cloudflare Access em `pr-*.<domínio>` cobre
todos, como no cluster.

Quando a zona já tem esse app, passe `atras_do_access: true`. É o caso de
`alisonamorim.com`, que usa o app dos previews do cluster. A conferência passa
a ser pela API, e não por um pedido HTTP: numa zona com Bot Fight Mode, o IP de
datacenter do runner leva desafio (403) antes de chegar ao Access, e no plano
Free nenhuma regra o isenta. A API confirma que um app do Access cobre o host
inteiro, sem política *bypass*, e que a rota `pr-<N>.<domínio>/*` aponta para o
Worker do PR. O pedido HTTP fica só como alarme: 200 sem login reprova. O token
precisa também de **Account › Access: Apps and Policies › Read**. O link no PR
avisa que abre com o login.

Dois repositórios publicando na mesma zona (o site e o blog, ambos em
`alisonamorim.com`) disputariam o mesmo `pr-<N>.<domínio>`: o número do PR é de
cada repositório. Passe `sufixo` num deles: com `sufixo: '-blog'`, o preview
vira `pr-<N>-blog.<domínio>`, o mesmo formato `pr-<N>-<app>` dos previews do
cluster. Fica um nível abaixo da zona (o certificado universal cobre) e casa
`pr-*.<domínio>` (o mesmo app do Access). Sem `sufixo`, nada muda.

Por que **rota** e não *Custom Domain*: o Custom Domain emite um certificado
por endereço e a Cloudflare não o apaga quando o domínio sai, um certificado
esquecido por PR. A rota usa o certificado universal da zona, que já cobre
`*.<domínio>`. E os *preview URLs* nativos dos Workers só existem em
`workers.dev`.

Para ligar, uma vez por site:

1. no DNS da zona, um registro curinga `*` do tipo `AAAA`, conteúdo `100::`,
   **proxiado**. É o que faz `pr-<N>.<domínio>` chegar à Cloudflare; os
   registros do domínio e do `www` continuam valendo acima dele. Com o
   curinga, o token da esteira não precisa de permissão de DNS. Um curinga
   proxiado que já existe, como o de um túnel, serve: a rota do Worker atende
   antes da origem;
2. no `ci.yml` do site, `closed` nos tipos do `pull_request`, o grupo de
   concorrência **por número do PR**, e dois jobs **próprios**, fora da
   chamada ao `pipeline.yml`, que chamam o `cloudflare-preview.yml`:

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, closed]
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
permissions: read-all
jobs:
  esteira:
    uses: slipalison/github-workflows/.github/workflows/pipeline.yml@main
    with:
      cloudflare: true
      # ...
  preview:
    # Depois da esteira inteira verde: o mesmo portão da produção.
    needs: esteira
    if: >-
      github.event_name == 'pull_request'
      && github.event.action != 'closed'
      && github.event.pull_request.head.repo.full_name == github.repository
      && github.event.pull_request.user.login != 'dependabot[bot]'
      && needs.esteira.result == 'success'
    permissions:
      contents: read
      pull-requests: write   # o comentário com o link
    uses: slipalison/github-workflows/.github/workflows/cloudflare-preview.yml@main
    with:
      acao: publicar
      pr: ${{ github.event.pull_request.number }}
      dominio: meusite.com
      zona_id: 0123456789abcdef0123456789abcdef
      assets: .svelte-kit/cloudflare   # o assets.directory do wrangler
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
  preview_remover:
    if: >-
      github.event_name == 'pull_request'
      && github.event.action == 'closed'
      && github.event.pull_request.head.repo.full_name == github.repository
      && github.event.pull_request.user.login != 'dependabot[bot]'
    permissions:
      contents: read
      pull-requests: write
    uses: slipalison/github-workflows/.github/workflows/cloudflare-preview.yml@main
    with:
      acao: remover
      pr: ${{ github.event.pull_request.number }}
      dominio: meusite.com
      zona_id: 0123456789abcdef0123456789abcdef
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

**Por que fora do `pipeline.yml`.** Até o PR #18 o preview era um job da
própria esteira, ligado por `cloudflare_preview: true`. O GitHub confere, na
partida do run, as permissões de **todos** os jobs de um workflow reutilizável
contra o que quem chama concedeu, inclusive os que o `if` vai pular. O job de
preview pedia `pull-requests: write`, e todo chamador que não o concedia (o
basalto, que não tem preview) morria em `startup_failure`, sem job nenhum e
sem log (basalto, PR #70). Com o preview num job do próprio site, só quem tem
preview concede a permissão. As entradas `cloudflare_preview*` do
`pipeline.yml` ainda são aceitas, **sem efeito**, até nenhum chamador as passar.

O grupo por número do PR não é enfeite. No `closed` de um PR **mergeado**, o
GitHub manda `github.ref` = a branch de destino (`refs/heads/main`), e não
`refs/pull/<N>/merge`. Com o grupo padrão (`workflow + ref`), o run que apaga
o preview cai no mesmo grupo do push da `main` e **cancela a publicação da
produção**. Aconteceu no primeiro merge do Seu Governo (run 38158414729:
"Canceling since a higher priority waiting request for CI-refs/heads/main
exists").

---

## O que veio da análise dos dois repositórios

O pedido foi olhar
[`simulator-ccb/.github/workflows/ci.yml`](https://github.com/slipalison/simulator-ccb/blob/master/.github/workflows/ci.yml)
e [`TranslateReader/.github/workflows`](https://github.com/slipalison/TranslateReader/tree/main/.github/workflows).
São dois extremos úteis: um monólito de 1296 linhas e um conjunto de doze
arquivos pequenos.

### `simulator-ccb` — o que estava certo, e o que custava caro

Certo: as varreduras de segurança já rodavam em paralelo, `permissions:
read-all` no topo, e um resumo por job no painel do run — que é uma prática boa
e rara.

O que foi corrigido aqui:

**`needs` que não economiza nada.** `backend-tests` declara `needs:
backend-build`, mas `backend-build` não sobe artefato nenhum. O job de teste
refaz `restore` e `build` do zero. O `needs` ali não reaproveita trabalho: ele
apenas **serializa dois builds idênticos**. São três pares (backend, dois
frontends), seis builds, três esperas — para nada. Aqui build e teste vivem no
mesmo job, e o que corre em paralelo são os componentes, que de fato não
dependem uns dos outros.

**~600 linhas de `echo`.** Cada job de segurança termina montando a mesma tabela
à mão no `$GITHUB_STEP_SUMMARY`, e antes disso chama quatro `python3 -c` de uma
linha para contar achados no mesmo JSON. Dez jobs, dez cópias. Só que todas
aquelas ferramentas falam **SARIF** — então ler, contar e desenhar a tabela é
*um* problema. Virou [`bin/resumo_sarif.py`](bin/resumo_sarif.py), chamado por
uma composite action.

**O portão de cobertura dentro do YAML.** Sessenta linhas de bash chamando um
Python embutido que devolve seis números por posição de linha (`sed -n '1p'`,
`sed -n '2p'`…), depois `bc -l` para comparar. Não roda fora do CI, não se
testa, e a única forma de saber se funciona é quebrar um pull request. Virou
[`bin/cobertura.py`](bin/cobertura.py), que roda no terminal e é exercitado nas
duas cores pelo CI deste repositório.

**Actions por tag móvel** (`@v6`, `@v5`, `@v3`) — ver a seção de segurança
abaixo.

**Sem `concurrency`.** Três pushes seguidos rodavam três esteiras completas em
paralelo.

### `TranslateReader` — o que foi copiado

Este é o repositório maduro dos dois, e três coisas vieram dele quase inteiras:

**O guard contra o pulo silencioso**, e é a melhor peça do conjunto.
`${{ secrets.SONAR_TOKEN }}` vazio **não dá erro**: os passos são pulados, o job
fica verde, e o Quality Gate — que é check obrigatório — passa sem ter analisado
uma linha. O controle desaparece sem deixar rastro. O guard falha alto onde o
token deveria existir e avisa onde a ausência é legítima (fork, Dependabot).
Está generalizado em [`sonar.yml`](.github/workflows/sonar.yml).

É a mesma família de falha que este projeto já pagou duas vezes no cluster: o
webhook do OpenTelemetry com `failurePolicy: Ignore`, e a NetworkPolicy que
cortou o Alloy. Nos três casos o painel ficava verde.

**`sonar.qualitygate.wait=true` na fase `begin`**, e não na `end`: o
SonarScanner for .NET recusa a chave no `end` com *"This setting is not valid in
the end phase in this version of the C# plugin"* e sai 1 sem sequer consultar o
portão — o que parece reprovação e não é.

**`harden-runner`, SHA em todo `uses:`, `persist-credentials: false`.**

O que **não** veio: a duplicação. O mesmo preâmbulo de quatro passos aparece nos
doze arquivos, e a mesma versão do `harden-runner` está fixada em doze lugares —
atualizar é editar doze arquivos e torcer para não esquecer nenhum, e um
esquecido não dá erro, só deixa de ter a proteção. Aqui isso é
[uma composite action](.github/actions/preparar/action.yml) e
[um arquivo de versões](actions.lock.json).

---

## Segurança

| Controle | Onde | Por quê |
|---|---|---|
| Todo `uses:` fixado por **SHA** | [`actions.lock.json`](actions.lock.json) + [`bin/pinar_actions.py`](bin/pinar_actions.py) | Uma tag é ponteiro móvel. `@v4` não diz qual código roda — diz o que o dono daquele repositório está chamando de v4 hoje, e esse código roda com o `GITHUB_TOKEN` do run e vê os secrets do job. Foi assim que o `tj-actions/changed-files` alcançou milhares de pipelines em 2025. |
| `harden-runner` em todo job | [`preparar`](.github/actions/preparar/action.yml) | Registra (ou bloqueia) a saída de rede do runner. No `deploy.yml` é `block` com lista fechada — é o único job que segura credencial de escrita em outro repositório. **O `block` só bloqueia em repositório público.** No privado, sem assinatura da StepSecurity, o agente troca para registro e o job segue; no log aparece `added audit rules` no lugar de `Allowed domains`. |
| `persist-credentials: false` | idem | Por padrão o checkout deixa o token do run gravado em `.git/config`, legível por qualquer passo seguinte, inclusive por script de dependência de terceiro. |
| Valores dinâmicos por `env`, nunca por interpolação dentro de `run:` | [`sonar.yml`](.github/workflows/sonar.yml) | `${{ }}` é substituído no **texto** do script antes de o bash ver a primeira linha. `pull_request.head.ref` é um nome de branch — escolhido por quem abre o PR, inclusive de um fork. Por `env`, o valor é dado; por interpolação, pode virar comando. |
| `permissions` mínimo, por job | todos | Um workflow reutilizável nunca recebe mais permissão do que o chamador concede. |
| Imagem varrida **antes** de publicar | [`build-push.yml`](.github/workflows/build-push.yml) | A versão anterior publicava e só depois varria: uma imagem com CRITICAL ficava no GHCR mesmo com o job vermelho. |
| Segredo varrido no **histórico inteiro** | [`seguranca.yml`](.github/workflows/seguranca.yml) | Um segredo removido do HEAD continua em qualquer clone. Achado ali significa **rotacionar**, não apagar a linha. |
| `concurrency` com `cancel-in-progress` | exemplos | Impede que um run obsoleto ainda escreva no GitOps. |
| Ferramenta que entra no pacote vem com sha256 | [`qualidade.yml`](.github/workflows/qualidade.yml) | O `tauri-cli`, o `cargo-llvm-cov` e o `cargo-audit` chegam como binário de versão fixa, com o sha256 conferido. O AppImage também: o bundler do Tauri baixaria sem hash o `AppRun` (o ponto de entrada do pacote), o `linuxdeploy` e o plugin de saída da release `continuous`, e o `appimagetool` baixaria o runtime da `continuous`. O passo `Ferramentas do AppImage` traz os quatro antes, de releases versionadas, e o job reprova se o bundler ainda baixar algo ou se o AppImage não começar com o runtime conferido ([detalhes](#empacotamento-tauri-e-versão-carimbada)). Nenhuma dessas releases é imutável no GitHub: o dono pode trocar o arquivo sob o mesmo nome, e é o sha256 que faz o job reprovar em vez de empacotar o arquivo trocado. No Windows, o WiX e o NSIS o bundler confere com o hash fixo no código dele, que no NSIS ainda é sha1. |
| Tag e release só com `GITHUB_TOKEN`, no último job | [`lancar.yml`](.github/workflows/lancar.yml) | `contents: write` existe num job só, depois de todos os portões, e nunca em pull request. Nenhum PAT: tudo o que precisa da versão acontece no mesmo run. Assunto de commit e CHANGELOG são texto de terceiro — entram nas notas por arquivo, nunca por linha de comando. Os pacotes anexados levam um `SHA256SUMS`. A saída de rede do job é `block`, com quatro destinos medidos num ensaio: `github.com` (checkout), `api.github.com` (tag e release), `uploads.github.com` (anexos) e `results-receiver.actions.githubusercontent.com` (artefatos). O egresso efetivo é maior que esses quatro: em `block`, o harden-runner libera sozinho os domínios do GitHub que busca em `api.github.com/meta` (`github.com`, `*.github.com`, `*.githubapp.com`, `ghcr.io` e as 20 contas de blob `productionresultssa0..19.blob.core.windows.net`, de onde vem o zip dos artefatos). O que fica bloqueado é o resto da internet. |

O CI deste repositório roda `pinar_actions.py --verificar`, que **falha** se
algum `uses:` escapar por tag ou divergir do lock.

Atualizar as actions:

```bash
python bin/pinar_actions.py --atualizar   # resolve as versões novas e reescreve
git diff                                  # ler ANTES de commitar
```

A leitura do diff não é formalidade: atualizar action é trocar código de
terceiro que roda com os seus secrets.

---

## Sonar para todo mundo, público e privado

O portão é o mesmo nos dois casos; o que muda é onde a análise roda, e a razão é
licença.

| | Público | Privado |
|---|---|---|
| **Sonar** | SonarQube Cloud, gratuito | Cloud é pago → a esteira manda para a instância do homelab sozinha, pela tailnet |
| **SARIF na aba Security** | gratuito | exige GitHub Advanced Security (pago) |
| **CodeQL** | gratuito | idem |

Com `publicar_sarif: auto` (o padrão), o envio do SARIF é detectado e pulado em
repositório privado — o que evita o 403 — **sem desligar controle nenhum**: o
resultado continua no painel de cada job, escrito por `resumo_sarif.py`, e os
portões continuam derrubando o run. Perde-se a aba, não a verificação.

O que **não** se faz é deixar um repositório privado sem análise e fingir que o
portão existe. Para isso há `sonar_exigir_token: false`, que é explícito, aparece
no diff, e emite `::warning::` em todo run.

### A instância do homelab, pela tailnet

Desde 2026-10-20 a instância própria existe: SonarQube Community Build 26.5 com
o plugin de branches, no cluster de casa (`homelab-gitops`,
`platform/sonarqube/`). Lá a análise vale para **branch e PR**, não só para a
main, e não há teto de linhas. O endereço é de rede privada
(`http://10.10.0.13:30900`), então o job do Sonar entra na tailnet do dono.

O repositório não escreve esse endereço. O `pipeline.yml` escolhe o host pela
visibilidade, como o `publicar_sarif: auto`: privado vai para o homelab,
público para a Cloud. `sonar_host` com valor vence a escolha. Ligar o Sonar num
repositório privado é, então, `sonar_projeto` com o que analisar, e passar
`TS_OAUTH_CLIENT_ID` e `TS_OAUTH_SECRET` em `secrets:`. Essas duas linhas não
têm como sair do repositório: um workflow reutilizável só recebe o secret que
quem chama passa por nome (ou todos, com `secrets: inherit`), e conta pessoal
não tem secret de Actions compartilhado (ver `bin/semear_secret.py`).

| Peça | Onde |
|---|---|
| Repositório privado vai para o homelab | `pipeline.yml`, job `sonar` |
| Host de faixa privada liga a tailnet | `sonar.yml`, passo "Cloud ou Server?" |
| Nó efêmero com `tag:ci-sonar` | `tailscale/github-action`, versão e sha256 do binário fixos |
| O que a tag alcança: só `10.10.0.13:30900` | ACL da tailnet, com testes que recusam salvar se ela alcançar mais |
| Credencial | OAuth client do Tailscale: `TS_OAUTH_CLIENT_ID` e `TS_OAUTH_SECRET`, gravados pelo `semear_secret.py` |

**Por que não pelo túnel da Cloudflare**, como os painéis: o Bot Fight Mode
desafia o IP de datacenter do runner antes do Access (o `cloudflare-preview.yml`
ja mediu isso), e o scanner não sabe mandar os cabeçalhos do token de serviço.

**Por que OAuth client, e não federação de identidade**, que dispensaria o
segredo: a federação pede `id-token: write`, e o GitHub confere a permissão de
workflow chamado de forma estática. Todo repositório que chama o `pipeline.yml`
sem conceder `id-token` deixaria de partir, inclusive os públicos, que nem usam
a tailnet.

A entrada na tailnet é o mais tarde possível: depois dos testes no modo
genérico, que é onde o código do PR roda. `host` privado sem os dois secrets
reprova o job na hora, pela mesma regra do `SONAR_TOKEN`: sem isso o erro
apareceria no scanner como `connection timed out`.

### Preparar um repositório do zero, num comando

[`bin/preparar_repositorios.py`](bin/preparar_repositorios.py) faz a sequência
inteira: gera a chave `ed25519`, sobe como **deploy key com escrita** no
repositório de GitOps, grava `GITOPS_SSH_KEY` e `SONAR_TOKEN`, e roda a
conferência no fim.

```bash
python bin/preparar_repositorios.py --tudo                       # gera a chave e grava tudo
python bin/preparar_repositorios.py --secrets --chave ~/.ssh/gitops_ci   # a chave já existe
python bin/preparar_repositorios.py --chave-nova                 # só a deploy key
python bin/preparar_repositorios.py --conferir                   # só o relatório
```

**Ele não reimplementa o semeador** — chama o `semear_secret.py` como
subprocesso. Descoberta, impressão digital, validação na origem e a regra de o
valor ir por stdin continuam morando num lugar só.

Nasceu de dois tropeços reais, os dois na fronteira entre bash e PowerShell:
`chmod`, que não existe no Windows, e `-N ""`, que o PowerShell entrega ao
`ssh-keygen` como uma **passphrase literal de dois caracteres** — o que produz
uma chave que o Actions não consegue usar, falhando lá na frente com um erro que
não diz isso. Aqui os argumentos vão por lista, sem shell no meio, e o problema
deixa de existir nos dois sistemas.

O token continua **nunca vindo por argumento**: variável de ambiente, arquivo,
ou digitado sem eco. `argv` é legível por qualquer processo da máquina. Os
arquivos temporários ficam num diretório que some no `finally`, mesmo quando
algo falha no meio.

### O secret em vários repositórios de uma vez

Não existe secret de Actions global para conta pessoal — o `gh` é explícito:
secret de `user` serve ao Codespaces, não ao Actions. E secret de **organização,
no plano Free, não alcança repositório privado**: a organização não elimina o
problema, divide em dois.

[`bin/semear_secret.py`](bin/semear_secret.py) resolve os dois com um comando:

```bash
# O QUE FALTA, EM QUEM. Não grava nada. Sai 1 se faltar algum — serve de
# tarefa agendada ou de passo de CI.
python bin/semear_secret.py --conferir

python bin/semear_secret.py --listar --secret SONAR_TOKEN   # quem receberia
SONAR_TOKEN=... python bin/semear_secret.py --aplicar --secret SONAR_TOKEN

# Vários numa passada: um arquivo por secret, com o NOME do secret como nome
# do arquivo, num diretório FORA de qualquer repositório.
python bin/semear_secret.py --aplicar     --secret SONAR_TOKEN --secret NPM_TOKEN     --de-diretorio ~/.config/segredos-github

# TODOS os repositórios da conta, e não só os que usam o secret.
python bin/semear_secret.py --listar  --todos --secret NPM_TOKEN   # a lista, sem gravar
NPM_TOKEN=... python bin/semear_secret.py --aplicar --todos --secret NPM_TOKEN
```

**`--todos` grava onde o secret não é usado, e isso é escolha de quem roda.**
O padrão continua sendo a descoberta, porque uma cópia a mais é mais um lugar
de onde o segredo pode vazar e mais um para lembrar de trocar na rotação — com
82 repositórios, são 82 cópias. O modo existe para quem prefere gravar uma vez
em tudo a voltar aqui a cada repositório novo. Ele mostra a conta na tela e
**pede confirmação digitada**; `--listar --todos` mostra a lista antes, e
`--sim` pula a pergunta em script. Com `--todos` o secret também não precisa
estar em `PADROES` — não há o que descobrir.

Os secrets que ele conhece, e como cada um encontra o próprio público:

| Secret | Quem consome | Validado antes de gravar |
|---|---|---|
| `SONAR_TOKEN` | quem chama o `sonar.yml` ou passa `sonar_projeto` | `GET /api/users/current` do SonarCloud |
| `GITOPS_SSH_KEY` | quem chama o `deploy.yml` ou o `pipeline.yml` | — |
| `GITOPS_TOKEN` | idem — **alternativa** à chave SSH, não um segundo requisito | — |
| `CLOUDFLARE_API_TOKEN` | quem passa `cloudflare: true` ao `pipeline.yml`, ou chama o `cloudflare.yml` ou o `cloudflare-preview.yml` | — (token **de conta**, modelo "Edit Cloudflare Workers") |
| `CLOUDFLARE_ACCOUNT_ID` | idem | — |
| `NPM_TOKEN` | quem referencia `secrets.NPM_TOKEN` no próprio workflow | `GET /-/whoami` do registry |
| `GH_PACKAGES_TOKEN` | quem referencia `secrets.GH_PACKAGES_TOKEN` no próprio workflow | `GET /user`, exigindo o escopo `read:packages` |

O `NPM_TOKEN` e o `GH_PACKAGES_TOKEN` são os únicos cujo padrão **não** é o
caminho desta esteira: quem publica no npm tem workflow próprio, e quem lê
pacote privado declara o secret no `ci.yml`. O critério vira a referência ao
próprio secret, que é o mais honesto que existe — se um workflow o lê, aquele
repositório precisa dele.

**Os dois têm nome separado de propósito, e não por gosto.** `NPM_TOKEN`
**publica** no npmjs; `GH_PACKAGES_TOKEN` **lê** do npm do GitHub. Um nome só
para os dois faria a próxima rotação gravar o token de publicação onde se
espera o de leitura — e o estrago apareceria meses depois, num `npm ci` com 401
dentro de um `docker build`, onde a mensagem do npm nem diz qual token faltou.

**Alternativas contam como atendidas.** `GITOPS_SSH_KEY` e `GITOPS_TOKEN` se
substituem: o `deploy.yml` usa o que encontrar. Sem essa tabela o `--conferir`
acusava o `demo-python` de estar sem `GITOPS_TOKEN`, que ele não precisa ter —
e um relatório que aponta problema onde não há é um relatório que se aprende a
ignorar.

Três decisões dentro dele, e as três vieram de erro medido:

**A lista não é mantida à mão.** Ele lê os workflows de cada repositório e
descobre quem consome aquele secret. Uma lista escrita à mão envelhece calada —
alguém adota a esteira, esquece de acrescentar, e na próxima rotação aquele
repositório fica com o token velho.

**Faltar um secret precisa ter como perguntar.** Até 2026-09-16 a única forma
de descobrir era a esteira reprovar — foi o que aconteceu com o `basalto`, que
nasceu sem `SONAR_TOKEN` e sem `GITOPS_SSH_KEY` e só mostrou isso num job
vermelho depois de a esteira inteira rodar. `--conferir` responde antes.

**O critério é o caminho qualificado, não o nome do arquivo.** Procurar
`pipeline.yml` trouxe o `TranslateReader`, que tem um `pipeline.yml` próprio sem
relação nenhuma com isto; procurar `sonar.yml` trouxe o `homelab-gitops`, que só
usa o `helm-lint.yml`. Gravar um segredo onde ele não serve não quebra nada hoje
— cria mais um segredo para vazar e para lembrar de rotacionar.

O valor vai por **stdin**, nunca por argumento: `gh secret set --body "$TOKEN"`
põe o segredo no `argv`, e `argv` é legível por qualquer processo da máquina.

**Ele confere o valor na origem antes de gravar**, e imprime uma impressão
digital (tamanho + sha256 curto) que identifica sem revelar. Isso também nasceu
de erro medido: um token mal lido grava sem reclamar, e o sintoma aparece três
execuções depois num `403` do SonarCloud que manda "conferir o token" — custou
dois diagnósticos errados antes de chegar na causa. Agora:

```
Impressao digital: 27 caracteres, sha256 eb224bfb4350
Conferindo o valor na origem antes de gravar...
::error::HTTP 401 — o SonarCloud recusou este token. NADA foi gravado.
```

Em **Git Bash ou MSYS**, prefira `--arquivo` ou a variável de ambiente: o
`getpass` do Python não lê colagem de forma confiável nesses terminais.

---

## Pacote privado no `npm ci` e no `docker build`

Um frontend que dependa de pacote privado do próprio dono — `@dono/design-system`
no npm do GitHub, por exemplo — precisa de token em **três** pontos, e não em um:
o `npm ci` do job de qualidade, o `comando_testes` do Sonar (que instala de novo,
porque roda os testes numa máquina própria) e o `docker build`. Esquecer qualquer
um dá 401 num lugar diferente, em momentos diferentes.

O `pipeline.yml` recebe **um** secret opcional e o distribui pelos três:

```yaml
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
      GITOPS_SSH_KEY: ${{ secrets.GITOPS_SSH_KEY }}
      GH_PACKAGES_TOKEN: ${{ secrets.GH_PACKAGES_TOKEN }}
```

No repositório, o `.npmrc` **referencia** a variável em vez de trazer o token
escrito — é o que permite versionar o arquivo:

```
@dono:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}
```

Nos jobs de node, o token entra como `NODE_AUTH_TOKEN`. No build da imagem ele
entra como **secret do BuildKit**, com id `npm_token`, e o Dockerfile o consome
assim:

```dockerfile
RUN --mount=type=secret,id=npm_token     NODE_AUTH_TOKEN="$(cat /run/secrets/npm_token)" npm ci --ignore-scripts
```

**Por que não `build-arg`.** `ARG` fica gravado no histórico da imagem e sai
inteiro num `docker history` — quem puxa a imagem do GHCR lê o token. O
`--mount=type=secret` monta o valor em tmpfs só durante aquele `RUN`, e não
entra em camada nenhuma: nem na imagem, nem no cache `type=gha`, que guarda
**camadas intermediárias** e por isso vazaria um `npm config set` feito no
estágio de build.

Repositório que não consome pacote privado não passa o secret, não declara o
`--mount`, e nada muda: secret não consumido pelo BuildKit não emite nem aviso.

### `liberar_pacotes.py` — os quatro pontos num comando

O token faz falta em **quatro** lugares, e não em três: os do CI mais a máquina
de quem escreve, onde o `npm install` também responde 401.

```bash
# o que falta, sem mudar nada. Sai 1 se faltar algo.
python bin/liberar_pacotes.py --conferir --pacote @dono/pacote --repo dono/repo

# conserta: pede o escopo que falta e grava o secret
python bin/liberar_pacotes.py --aplicar  --pacote @dono/pacote --repo dono/repo
```

Ele pede `read:packages` ao `gh` (fluxo interativo, herdando o terminal — sem
isso o código de uso único não apareceria), grava o `GH_PACKAGES_TOKEN` nos
repositórios por **STDIN**, e imprime a linha de `export` da máquina local.
Idempotente: rodar de novo não estraga nada.

**O `--pacote` é o que dá valor à conferência.** Ter `read:packages` escrito na
lista de escopos não é a mesma coisa que o registro aceitar o token — escopo
revogado do lado do dono, token de organização sem acesso concedido ao
repositório, ou nome de pacote errado dão os três a mesma aparência de "está
tudo certo" e o mesmo 401 no `npm ci`. A prova é um GET no registro pedindo o
pacote que o projeto instala de verdade.

Por padrão o token que vai para o CI é o do próprio `gh`, que **morre junto com
a autorização do gh** — `gh auth logout` ou revogar o app derruba o CI sem
ninguém ter mexido nele. Para um token que não depende disso, crie um PAT com
`read:packages` e só isso e passe `--de-arquivo`; é o mesmo formato que o
`semear_secret.py` espera em `--de-diretorio`.

## Versão automática

Ninguém escreve número de versão em lugar nenhum. A esteira lê os commits desde
a última tag `vX.Y.Z` alcançável e decide o salto pela mensagem, no padrão
[Conventional Commits](https://www.conventionalcommits.org/pt-br/):

| Commit | Salto | |
|---|---|---|
| `feat!:` ou rodapé `BREAKING CHANGE:` | major | 1.4.2 → 2.0.0 |
| `feat:` | minor | 1.4.2 → 1.5.0 |
| `fix:` `perf:` `refactor:` `docs:` `test:` `build:` `ci:` `chore:` `style:` `revert:` | patch | 1.4.2 → 1.4.3 |
| qualquer outra coisa | **reprova o run** | |

O maior salto vence. Sem tag nenhuma, a primeira versão é `versao_inicial`
(`1.0.0`), seja qual for o conteúdo. Não há regra especial para `0.x`: uma
quebra em `0.4.2` vira `1.0.0`.

### O que é automático, e o único bit que não é

A esteira calcula o número, cria a tag e a release com as notas dos commits,
aponta `:<versão>` para o **mesmo digest** que `sha-<commit>` e leva a versão ao
GitOps. O que ela **não** consegue é saber se uma mudança quebra contrato:
nenhuma ferramenta descobre isso para qualquer linguagem. Esse bit vem da
mensagem do commit, e de mais nenhum lugar.

Por isso o padrão é estrito. Um commit sem tipo que virasse `patch` em silêncio
seria uma quebra de contrato publicada como correção — e o próximo a descobrir
seria quem atualizou "só o patch". Medido antes de decidir: dos 179 commits nos
cinco repositórios deste homelab, 148 já seguiam o padrão; os 31 restantes eram
frases soltas, todas recentes.

### O que acontece num push na `main`

1. `versao` corre em paralelo com todo o resto — só precisa do git — e produz
   `1.4.0`, `v1.4.0`, o salto e as notas.
2. `publicar` escreve no GitOps `image.tag: sha-…` **e** `versao: 1.4.0`.
3. `lancar`, o último: alias `:1.4.0` para o digest da imagem, `git tag`,
   release. Só depois de todos os portões e depois do GitOps.

Três decisões dentro disso:

**A identidade no cluster continua sendo o sha.** A versão vai para o chart
(`APP_VERSION`, `service.version`, `app.kubernetes.io/version`), não para
`image.tag`. Se fosse a tag deployada, dois commits com a mesma versão seriam
invisíveis para o ArgoCD: mesma tag, nenhum diff, nenhum rollout.

**A tag nasce por último, e o run é idempotente.** `lancar` recalcula a versão e
compara com a que `versao` calculou no início; se entrou tag ou commit no meio,
reprova sem criar nada. Um run cancelado pelo `cancel-in-progress` não deixa tag,
e o próximo chega ao mesmo número sozinho.

**Só `GITHUB_TOKEN`.** Tag criada com ele não dispara `on: push: tags` — e não
precisa: tudo o que depende da versão acontece no mesmo run. A alternativa, um
PAT para "acordar" outro workflow, é uma credencial de conta inteira guardada em
secret. É o que o release-please pede, e o que este desenho evita.

### Reprova o que entrou agora, lista o que já estava

Com commit direto na `main`, o commit ruim já entrou quando o run reprova. Ele
não sai sem reescrever histórico. Então a reprovação vale para os commits
**deste push** (`github.event.before..sha`) ou deste pull request; os
anteriores aparecem nas notas como "Sem tipo" e não contam para o salto. Sem
isso, um único commit errado travaria a esteira até alguém fazer force-push na
`main`.

Em pull request nada é criado: o painel do run mostra o que a mudança vai virar
("1.4.0, minor, 2 feat, 1 fix") e reprova se algum commit do PR estiver fora do
padrão.

**Correção nos templates só chega por run novo, não por `gh run rerun`.**
Medido no primeiro dia: o rerun re-resolve as composite actions `@main` (a
trava nova do `preparar` apareceu na tentativa 2), mas mantém o workflow
reutilizável da resolução original — a tentativa 3 falhou no ponto que já
estava corrigido aqui. Um commit vazio no repositório da aplicação resolve.

**Dois bugs que o primeiro dia mediu, e que ficaram como trava.** O
`historico-completo` do `preparar` nunca funcionou (`&& 0 || 1`, e `0` é falso
na expressão do Actions): o Sonar media "New Code" em clone raso e a varredura
de segredo "no histórico inteiro" via um commit só — os dois verdes. Agora o
`preparar` reprova se pediu histórico e o clone veio raso. E o recálculo dentro
de `lancar` reprovava commits antigos que o `versao` já tinha julgado; hoje ele
recebe a faixa vazia, porque ali nada é novo.

### O hook, para não descobrir no CI

A mesma regra, na máquina, antes de o commit existir:

```bash
git config core.hooksPath /caminho/para/github-workflows/hooks
```

[`hooks/commit-msg`](hooks/commit-msg) chama `bin/versao.py conferir`. Um
segundo ali economiza um run inteiro e um commit que já entrou. `git commit
--no-verify` pula uma vez, de propósito. `core.hooksPath` troca o diretório de
hooks inteiro: se o repositório já usa outros (`.husky`, `pre-commit`), some o
arquivo lá em vez de apontar para cá.

### Inputs

| Input | Padrão | |
|---|---|---|
| `versionar` | `true` | desliga tudo isto |
| `commits_sem_tipo` | `reprovar` | `patch` (vira correção) ou `ignorar` (não conta) |
| `versao_inicial` | `1.0.0` | primeira tag |
| `tag_movel_major` | `false` | também move `v1`, `v2`… — para repositório de templates e actions. Nunca junto com `rascunho` (ver abaixo): reprova. |

Quem chama precisa conceder `contents: write` (tag e release) e `packages: write`
(alias da imagem).

### Pacotes na release

Quem publica instalador, e não imagem (um app desktop), usa o mesmo
`pipeline.yml`, com dois inputs a mais. Os dois são opcionais, e sem eles nada
muda:

| Input do `pipeline.yml` | Vira, no `lancar.yml` | |
|---|---|---|
| `artefatos_release` | `artefatos` | os pacotes deste run que vão anexados |
| `changelog` | `changelog` | a seção do CHANGELOG que abre as notas |

O [`lancar.yml`](.github/workflows/lancar.yml) chamado direto recebe esses
dois e mais o `rascunho`. Isso vale para um repositório que não é aplicação: chamado assim,
ele não passa pela segurança, pelo Sonar nem pelo portão
([O mínimo exigido](#o-mínimo-exigido)).

| Input do `lancar.yml` | Padrão | |
|---|---|---|
| `artefatos` | `""` | padrão de nome dos artefatos **deste run** a anexar, os do [empacotamento Tauri](#empacotamento-tauri-e-versão-carimbada). Use o mais estreito que case só os componentes que empacotam (`pacotes-app-*`, e não `pacotes-*`): um padrão largo anexaria o artefato de qualquer outro job do run, inclusive de um que rode código de terceiro, como um `npm ci`. |
| `changelog` | `""` | caminho de um CHANGELOG no formato Keep a Changelog. A seção `## [<versão>]`, ou a `## [Unreleased]` se ela não existir, abre as notas; as notas dos commits vêm depois. |
| `rascunho` | `false` | cria a release como **rascunho**: sem tag e sem publicar. Nunca junto com `tag_movel_major`: reprova. |

O que o job faz com eles, em ordem:

1. **Confere as entradas** sem rede: `artefatos` só com `[A-Za-z0-9_.*-]`, sem
   `/` nem espaço; `changelog` relativo, sem `/` no começo e sem `..`: a seção
   dele vai para o corpo público da release, e um caminho absoluto publicaria
   um arquivo qualquer do runner. Os dois chegam por `env` e
   passam por `[[ =~ ]]`, que casa a string inteira. `rascunho` com
   `tag_movel_major` reprova: o rascunho não cria nem a tag da versão, mas a
   `vN` é tag de verdade, a que os consumidores usam, e o ensaio a moveria para
   um commit que nunca passou pela `main`. O passo `Mover a tag de major` ainda
   tem `if: inputs.tag_movel_major && !inputs.rascunho`, como segunda trava.
2. **Baixa os pacotes antes da release** (`download-artifact`, `merge-multiple`)
   e escreve um `SHA256SUMS` com só os nomes, feito de dentro da pasta: quem
   baixa confere com `sha256sum -c --ignore-missing SHA256SUMS`. Padrão que não
   casa nada, subdiretório ou nome fora de `[A-Za-z0-9._+-]` reprova.
3. **Monta as notas** por arquivo, nunca por linha de comando.
4. **Apaga um rascunho velho da mesma tag**, pelo id: o que sobra de um ensaio
   ou de um run cancelado. Release publicada nunca é apagada; se já existir
   uma, a checagem da tag reprova antes, como sempre.
5. **Cria a release com os anexos**: o `gh release create` com arquivos cria um
   rascunho, sobe todos e só então publica. Uma release publicada nunca fica
   sem pacote.

O job roda com a saída de rede em `block` (ver [Segurança](#segurança)): no
ensaio que mediu a lista, os sete pacotes do `ddc-control` (~100 MB) foram
baixados, somados e anexados em 20 s.

**O ensaio.** Um rascunho não cria a tag nem aparece para quem não tem escrita
no repositório. Foi assim que o `ddc-control` provou o job inteiro antes da
v0.1.0, chamando o `lancar.yml` direto numa branch `ensaio-release/*`. O
primeiro push de verdade na `main` apaga o rascunho e publica a release no
lugar.

**Pelo `pipeline.yml` não há ensaio.** O rascunho teria de passar pelos
portões, e o SonarQube Cloud Free só analisa a branch principal e os pull
requests. Medido no `ddc-control` (run 36498449337): o relatório da branch de
ensaio sobe, e a consulta do Quality Gate volta *"Not authorized or project not
found"*. Pular o Sonar no ensaio seria abrir a porta que o pipeline fecha. Os
pacotes de todo pull request ficam como artefato do run, para baixar e
instalar.

**Não ensaie perto do merge.** Com anexos, o `gh release create` da `main`
também passa por um rascunho enquanto sobe os arquivos. Um ensaio da mesma
versão rodando nessa hora apagaria esse rascunho em trânsito no passo
`Apagar rascunho velho da mesma tag`, e a release da `main` falharia sem
publicar nada. Não há perda de segurança, mas o push precisa de um run novo.
Deixe o ensaio terminar antes do merge, e não empurre `ensaio-release/*`
enquanto o run da `main` não acabar.

### Por que um script próprio

| | Última release | O que decidiu |
|---|---|---|
| **release-please** | v5.0.0, 2026-04 | Modelo de biblioteca: abre um Release PR, alguém faz merge, aí nasce a tag. Aqui todo push na `main` já vai para o cluster — a versão ficaria atrás do deploy. E o Release PR aberto com `GITHUB_TOKEN` não recebe checks: com o `Portao` obrigatório, ele nunca merge sem PAT. |
| **semantic-release** | 25.0.9, 2026-08 | Funciona sem npm, mas instala meia dúzia de plugins pelo npm a cada run — contra o lock de 22 actions por SHA. |
| **git-cliff** | 2.14.1, 2026-09 | Binário único, mantido, bom. Medido no 2.13.1: commit sem tipo dá `v1.0.0 → v1.0.0` em silêncio, e `no_increment_regex` foi ignorado sem aviso (só existe a partir do 2.14.0; o PyPI ainda está no 2.13.1). É o plano B se a regra crescer. |
| **github-tag-action** | v6.2, 2024-03 | Último push em 2024-08. Morta. |

A regra cabe em [`bin/versao.py`](bin/versao.py), roda no terminal, e
[`bin/versao_teste.py`](bin/versao_teste.py) a prova nas duas cores em vinte
casos — inclusive `v1.10.0` acima de `v1.9.0` (ordenar como texto erra) e a tag
móvel `v1` ignorada.

### Helm é a exceção estrutural

`Chart.yaml` exige `version`. No [`helm-charts`](https://github.com/slipalison/helm-charts)
o campo é `0.0.0` e o CI carimba a versão calculada com `helm package
--version` — o ArgoCD lê o pacote no GHCR, não o arquivo no git. Nenhum número
escrito à mão, e nenhum commit de bot na `main`.

---

## Rodar a esteira na sua máquina antes do PR (`validar-local`)

Num repositório **privado**, todo minuto de runner sai da cota da conta, e o
GitHub cobra cada job em minuto cheio — um job de 5 s custa 1 min. Esta esteira
é pública, mas roda **na conta de quem a chama**. Em setembro de 2026 a cota Free
(2.000 min/mês) acabou no dia 23: cada push num PR aberto do `basalto` custava
~52 min, e 21% do que se gastou foi em runs que falharam — erro que dava para
ver antes do push.

[`bin/validar_local.py`](bin/validar_local.py) roda, na sua máquina, os
workflows que o PR vai rodar — **os próprios**, e não uma cópia dos passos:

```bash
cd meu-repositorio
python3 /caminho/para/github-workflows/bin/validar_local.py            # tudo o que roda em pull_request
python3 /caminho/para/github-workflows/bin/validar_local.py -W e2e.yml # um workflow
python3 /caminho/para/github-workflows/bin/validar_local.py --status   # o HEAD já passou?
```

- **O mesmo YAML.** Ele usa o [`act`](https://github.com/nektos/act) em modo
  host: cada `run:` executa aqui, com expressões, `if:`, matrizes, as actions de
  terceiro e os workflows reutilizáveis desta esteira. A esteira é a `main` de
  `origin` (o `@main` que o CI usa); `--esteira-local` usa a sua cópia, para
  validar uma mudança **aqui** antes do PR dela.
- **Fica de fora só o que é do GitHub**, e cada um vira uma action vazia:
  - `harden-runner` — em modo host ele instalaria um agente de rede na sua máquina;
  - `codeql-action` — manda SARIF para a aba Security;
  - `docker/login-action` — sem `GITHUB_TOKEN` aqui, e o PR não publica imagem;
  - o **Sonar do CI** — a análise do servidor é só do CI; na cópia, o
    `sonar_projeto` vazio vem com `sonar_dispensa` dizendo isso, para o portão
    da esteira não reprovar a rodada local por "Sonar desligado sem motivo". O
    que dá para medir aqui, mede o [Sonar local](#sonar-local);
  - a **publicação da imagem** — o job `imagem` publica `sha-<commit>` no GHCR
    até no PR; na cópia da esteira que ele monta, todo `push: true` vira
    `push: false`. A imagem é construída e varrida pelo Trivy do mesmo jeito.
- **Três diferenças do runner que ele cobre:** o `upload-artifact` depois da v4
  vira a v4.6.2 (a API nova não existe no servidor do `act`); o Python do
  sistema vai para o *tool cache* (o `setup-python` só tem binário para Ubuntu);
  e o servidor de cache escuta na `docker0`, porque o `cache-to: type=gha` do
  build roda dentro do contêiner do BuildKit.
- **O TruffleHog com teto de memória.** É a mesma action, no mesmo SHA, com
  `--memory=2g` no `docker run`: ela varre o histórico inteiro num contêiner, e
  numa máquina de 4 GB derrubava a sessão de quem chamou.
- **Protege a máquina.** Os passos rodam numa cópia do repositório, com HOME
  isolado em `~/.cache/validar-local/home` e sem token com escrita. `git@github.com:`
  vira HTTPS com a credencial do `gh`. Um `validar-local` por vez, porque os
  jobs dividem Docker e portas. No fim, ele confere que a árvore não mudou.
- **Jobs leves juntos, pesado sozinho.** Até `VALIDAR_LOCAL_JOBS` jobs leves
  rodam ao mesmo tempo (padrão 2; `1` é um por vez, como antes). Pesado é o
  passo que compila (`cargo`, `dotnet`, `go`), sobe o E2E (Playwright,
  `docker compose`), constrói imagem, roda o Sonar ou mexe no apt — lido do
  próprio workflow (nome, `run:`, scripts que ele cita e `uses:`), sem lista de
  job. Na cópia de cada workflow, um passo "espera a vez" antes do primeiro e
  antes de cada passo pesado, com o mesmo `if:` dele, faz o job esperar ficar
  sozinho só quando o passo vai rodar. Cada job tem o seu log, além do log do
  workflow. Detalhes e o pico de memória medido, no cabeçalho do script.
- **Segredo nunca por argumento.** Vem do ambiente e dos arquivos
  `~/.config/<repositório>/*.env`. `GH_PACKAGES_TOKEN` é o token do `gh`.
- **`actionlint` só nos workflows que mudaram** em relação à `main`: um aviso
  antigo não trava ninguém, e um novo não passa.
- **Sonar local, antes dos workflows.** O
  [`sonar_local.py`](bin/sonar_local.py) (seção abaixo) leva 1 a 2 min, e o `act`,
  até 40: um "todo" num comentário não espera o fim da rodada. Roda primeiro (com
  `-W` e `-j` também, porque custa pouco). Problema novo para a rodada antes do
  primeiro workflow, com a lista e a dica "rode `sonar_local.py` até sair 0"; não
  conseguir medir também, a não ser com `--sem-sonar-local "<motivo>"` (o motivo
  vai para o resumo e para o registro, e a opção só perdoa o "não mediu", nunca o
  problema novo). Se passar, os workflows rodam e o registro leva o que foi
  medido, sem medir de novo: a árvore é a mesma, e a rodada recusa árvore que
  mudou no meio.
- **Registro.** Tudo verde, com a árvore commitada, grava
  `.git/validar-local/<árvore>`. É o que diz, no PR, que aquela árvore passou.

Precisa de Docker, `gh` com login e Python 3.11+, mais o que o runner do GitHub
traz e os workflows usam sem instalar (`jq`, `zstd`, `unzip`, PyYAML no Python
do sistema) — ele confere antes de rodar e diz o que falta. As versões do
`act`, do `actionlint` e do `yq` estão fixadas no script, com sha256.

**Memória.** Numa máquina de 4 GB, o `cargo`, o Semgrep e o TruffleHog juntos
estouram a memória. Ele deixa o job pesado sozinho, limita o `cargo` a dois processos e
se marca como a primeira vítima do OOM killer (`oom_score_adj=1000`), para que
seja a validação a morrer, e não a sessão de quem a chamou. Um `/tmp` em tmpfs
conta como memória.

### Sonar local

O portão do SonarQube exige **zero problemas novos**, e PR verde no `validar-local`
caía nele (S1135 num comentário com a palavra "todo", S3776, S3358, S2301,
S7721), cada conserto custando outro run do Actions.
[`bin/sonar_local.py`](bin/sonar_local.py) mede o mesmo aqui, pelo servidor MCP
da Sonar que a máquina tem em `127.0.0.1` (`:8091`, o SonarQube do homelab, para
repositório privado; `:8090`, o SonarCloud, para o público). A ferramenta
`analyze_code_snippet` roda o analisador com o **perfil de qualidade do projeto**:
as mesmas regras do portão.

```bash
python3 /caminho/para/github-workflows/bin/sonar_local.py            # o PR inteiro
python3 /caminho/para/github-workflows/bin/sonar_local.py --projeto slipalison_coluna
```

- **Projeto, servidor e arquivos vêm de onde a esteira decide**: `sonar_projeto`,
  `sonar_host` e `sonar_parametros` do workflow que chama o `pipeline.yml` (ou
  `projeto`/`host`/`parametros` do `sonar.yml`), com o `sonar-project.properties`
  como base. Sem `sonar_host`, a visibilidade do repositório decide, como no
  `pipeline.yml`. `sonar.sources`, `sonar.exclusions`, `sonar.tests`,
  `sonar.test.inclusions` e `sonar.test.exclusions` dizem o que entra e se é
  `TEST` ou `MAIN`. Sem `sonar_projeto` (análise automática do SonarCloud, ou sem
  chamador) e com o repositório **público**, usa `<dono>_<repo>` se o MCP do
  SonarCloud confirmar que o projeto existe (`search_my_sonarqube_projects`), e o
  coluna e este repositório se medem sem opção. Sem isso, diz que não há Sonar e
  sai 0; `--projeto CHAVE` força a chave.
- **"Novo" como o Sonar rastreia, e não "linha alterada".** Cada arquivo que o PR
  muda (commitado, na árvore de trabalho ou não rastreado, a partir do
  merge-base com `origin/main`) é analisado na versão da base e na atual, e um
  problema é novo quando (regra, mensagem, texto da linha) não existe na base:
  linha deslocada não vira falso novo, e a complexidade de uma função cujo
  cabeçalho não mudou, mas passou de 15, aparece. Um segundo problema igual a um
  que a base tinha é novo; os números da mensagem não contam (a função que já
  estava acima do limite e cresceu é o mesmo problema).
- **Saída:** `arquivo:linha regra mensagem` por problema e um resumo (`N problemas
  novos em M arquivos`, e quantos só o CI mede, por linguagem). Código **0**
  limpo, **1** com problema novo, **2** quando não deu para medir (MCP fora, sem
  token, projeto ilegível), com o comando para subir o MCP.
- **O que ele não mede, e o CI mede:** linguagem sem analisador no MCP (**Rust**,
  contado em "só o CI mede", nunca em silêncio), a cobertura do código novo, a
  duplicação e os **security hotspots**. O `analyze_code_snippet` só devolve
  issues, e o portão exige todo hotspot novo revisado. Medido no basalto#194, ele
  reprovou por dois S5852 (regex com backtracking) com zero problemas novos e
  este script limpo. O resumo diz isso sempre que analisa um arquivo, e a regra
  `sonarjs/slow-regex` do `eslint-plugin-sonarjs`, que é a mesma implementação do
  SonarJS, reproduziu os dois. A análise é por arquivo: regra que precisa do projeto inteiro
  também fica para o CI. **Em Python, a análise de fluxo de segurança
  (`pythonsecurity:*`, como S6549 e S8707) é só do CI**: medido neste
  repositório, o MCP achou os 10 problemas comuns de um PR e nenhum dos 2 de
  fluxo; o resumo diz isso sempre que há arquivo Python. Custa ~2 s por arquivo no SonarQube do homelab e mais no
  SonarCloud; só os arquivos com problema são analisados duas vezes.
- **Calibragem (`--calibrar`): o que o MCP acusa e o servidor não.** O
  `analyze_code_snippet` analisa o arquivo **sozinho**, sem `tsconfig` nem tipos,
  e as exceções do SonarJS que dependem de tipo deixam de valer: ele acusa
  `void promessa()` (S3735) e `x?: string | undefined` (S4782, que o
  `exactOptionalPropertyTypes` exige) que o servidor não acusa. Ligado assim, o
  portão reprovaria código certo e empurraria o agente a "consertar" soltando a
  promessa. `sonar_local.py --calibrar [--somente src/]` analisa com
  o MCP todo arquivo das `sonar.sources` na `main` (base vazia, e não diff) e
  compara com o que o **próprio servidor** tem aberto nela (`OPEN` e `CONFIRMED`,
  paginado, pelo `search_sonar_issues_in_projects`). Regra que o MCP acusa e o
  servidor não tem em lugar nenhum é `nao_espelhadas` (com a contagem e um
  `arquivo:linha`); a que bate com o servidor, no mesmo arquivo e linha, é
  `confiaveis`; a que o servidor tem, mas noutro lugar, é `divergentes` (só
  informa). O JSON sai no stdout, com a versão da imagem do MCP e a data.
- **A calibragem é central, por chave de projeto:
  [`calibragem/<chave>.json`](calibragem/)** neste repositório (hoje
  `basalto.json` e `slipalison_coluna.json`). Ela depende do perfil do servidor e
  da imagem do MCP, e não do repositório, e assim chega a todo clone sem esperar
  a `main` dele. O `sonar_local.py` lê a da chave do projeto medido; um
  **`.sonar-local.json`** na raiz do repositório medido ainda vale e **soma** à
  central, sem substituí-la. A regra de `nao_espelhadas` não reprova (nem no
  hook, para o agente não reescrever código certo) e sai numa linha `aviso, o CI
  decide: S3735 ×2 (central)`, dizendo de onde veio cada exceção (`central`,
  `.sonar-local.json` ou as duas). Sem calibragem, tudo reprova; arquivo
  ilegível dá código 2, e nunca vira isenção. Se a versão da imagem do MCP
  medida agora for outra que a gravada, o resumo avisa `calibracao de <versão>:
  recalibre`, e só avisa: não reprova.
- **Como recalibrar:** com o repositório na `main` e o MCP no ar, rode
  `sonar_local.py --calibrar > calibragem/<chave>.json` (no basalto, ~2,5 min; no
  coluna, ~18 min, pelo SonarCloud; `--projeto <chave>` quando o workflow dispensa
  o Sonar) e abra o PR aqui. **Quando:** ao trocar a imagem do MCP (o aviso acima)
  ou o perfil de qualidade do projeto no servidor.
- **O que chega de fora fica dentro do repositório.** O `--hook` só lê o
  `file_path` que fica DENTRO do repositório do diretório do hook (`--repo`, o
  atual), por `os.path.realpath` + `os.path.commonpath`: caminho fora dele, ou
  link que aponta para fora, sai 0 em silêncio. `--somente` é relativo e sem `..`,
  `--base` e `--projeto` só aceitam o formato de uma ref e de uma chave, e nenhum
  caminho da linha de comando é aberto para escrita (o JSON da calibragem sai no
  stdout).
- **Segredo.** O token vem do helper de headers da máquina, fica só em memória e
  só vai a `127.0.0.1` (outro destino é recusado, e o redirecionamento não é
  seguido). Nada dele sai em stdout, stderr, argumento ou arquivo, nem num erro
  HTTP.

**No agente: o hook `PostToolUse`.** Para o Claude Code receber o problema na hora
em que edita, e não só no `validar-local`, ponha no `.claude/settings.json` do
repositório (dentro de `hooks.PostToolUse`):

```json
{ "matcher": "Edit|Write|MultiEdit", "hooks": [ { "type": "command", "command": "python3 \"$HOME/projetos/github-workflows/bin/sonar_local.py\" --hook", "timeout": 30 } ] }
```

O hook lê o JSON do evento na stdin (`tool_input.file_path`), analisa só aquele
arquivo (base × atual) e, com problema novo, escreve a lista no stderr e sai com
**2**: o agente a recebe de volta. Arquivo fora do Sonar, sem problema novo ou sem
condição de medir (MCP fora, sem rede) sai 0 em silêncio — editar nunca trava por
causa do MCP. Teto de 25 s.

Os testes ([`sonar_local_teste.py`](bin/sonar_local_teste.py)) usam um servidor
MCP falso em thread e um helper que devolve um token-canário, e cada um tem uma
**isca**: a classe `Iscas` estraga a regra que ele protege e exige que ele reprove.

## O que tem aqui

| Arquivo | O que faz |
|---|---|
| [`pipeline.yml`](.github/workflows/pipeline.yml) | Orquestrador. É o único que a aplicação precisa chamar. |
| [`qualidade.yml`](.github/workflows/qualidade.yml) | Lint, testes e cobertura — um job paralelo por componente. dotnet, python, node, go, rust. |
| [`seguranca.yml`](.github/workflows/seguranca.yml) | Gitleaks, TruffleHog, Semgrep, CodeQL, SCA (Trivy fs), IaC e SBOM, em paralelo. |
| [`sonar.yml`](.github/workflows/sonar.yml) | SonarQube/Cloud com Quality Gate e o guard anti-pulo. |
| [`build-push.yml`](.github/workflows/build-push.yml) | Imagem: constrói, varre, publica. Devolve `tag` e `digest`. |
| [`deploy.yml`](.github/workflows/deploy.yml) | Escreve a tag e a versão no GitOps. Não toca no cluster — quem aplica é o ArgoCD. |
| [`cloudflare.yml`](.github/workflows/cloudflare.yml) | Publica um site como Worker da Cloudflare (`wrangler deploy`), na branch de produção e só se tudo passou. Ligado por `cloudflare: true` no `pipeline.yml`. |
| [`cloudflare-preview.yml`](.github/workflows/cloudflare-preview.yml) | Preview por PR do site na Cloudflare: publica em `pr-<N>.<domínio>` e apaga quando o PR fecha. Chamado por um job próprio do site, depois da esteira (não pelo `pipeline.yml`: ver o preview na seção da Cloudflare). |
| [`versao.yml`](.github/workflows/versao.yml) | Próxima versão pelos commits. Reprova commit fora do Conventional Commits. |
| [`lancar.yml`](.github/workflows/lancar.yml) | Alias `:<versão>` da imagem, tag, release. O último job, só na main. |
| [`helm-lint.yml`](.github/workflows/helm-lint.yml) | Renderiza o chart com os valores reais e recusa `:latest`. |
| [`ci.yml`](.github/workflows/ci.yml) | O CI **deste** repositório — que também se versiona. |

Composite actions: [`preparar`](.github/actions/preparar/action.yml),
[`relatar-sarif`](.github/actions/relatar-sarif/action.yml),
[`relatar-cobertura`](.github/actions/relatar-cobertura/action.yml),
[`versao`](.github/actions/versao/action.yml).

Scripts: [`resumo_sarif.py`](bin/resumo_sarif.py),
[`cobertura.py`](bin/cobertura.py), [`pinar_actions.py`](bin/pinar_actions.py),
[`semear_secret.py`](bin/semear_secret.py), [`versao.py`](bin/versao.py),
[`validar_local.py`](bin/validar_local.py), [`sonar_local.py`](bin/sonar_local.py).

Hook: [`hooks/commit-msg`](hooks/commit-msg), a mesma regra de `versao.py` antes
de o commit existir.

### Por que Python, e não Node ou Go

Já está no runner, roda sem passo de instalação, e o Actions aceita
`shell: python` nativamente. Node também está, mas Go exigiria um passo de build
antes do primeiro uso — custo fixo em todo job, para resolver o mesmo problema.

Os scripts rodam **fora do CI**, no terminal, com os arquivos na mão. Isso
não é conveniência: é o que permite provar que um portão reprova quando deve,
sem abrir um pull request só para ver a cor.

---

## Os componentes

Um componente é uma unidade que compila e testa sozinha. Cada um vira um job
paralelo.

```yaml
componentes: |
  [
    {"nome":"backend","linguagem":"dotnet","versao":"10.0.x",
     "projeto":"Onboarding.slnx","cobertura":80},
    {"nome":"frontend-client","linguagem":"node","versao":"24",
     "projeto":"frontend-client"}
  ]
```

| Campo | |
|---|---|
| `nome` | rótulo do job e do artefato. Sem ele a tela mostra `qualidade (Object)` em todos. |
| `linguagem` | `dotnet` \| `python` \| `node` \| `go` \| `rust` |
| `versao` | opcional |
| `caminho` | diretório de trabalho, padrão `.` |
| `projeto` | dotnet: `.sln`/`.csproj` · node: workspace · go: `./...` · rust: pacote do workspace (`--package`), vazio = `--workspace` |
| `cobertura` | piso em %; `0` (padrão) desliga |
| `scripts_de_instalacao` | node: `true` deixa o `npm ci` rodar `postinstall` e afins. O padrão é `--ignore-scripts`: script de instalação roda antes de qualquer teste, e é o vetor clássico de pacote comprometido. Ligue só para pacote nativo que precise compilar. |
| `so` | runner do componente: `ubuntu-*` (padrão `ubuntu-latest`) ou `windows-*`, este só com `linguagem: rust`, a única medida no Windows. Fora disso, reprova no primeiro passo, `Conferir componente`. |
| `pacotes_sistema` | pacotes apt separados por espaço, instalados antes do build. Só em runner Linux; a lista passa por regex e chega ao `apt-get` por `env`. |
| `auditoria` | rust: `true` roda `cargo audit`. Só em runner Linux. |
| `build_release` | rust: um pacote do workspace; o passo `Build <pacote> (release)` roda `cargo build -p <pacote> --release --locked`. |
| `empacotar_tauri` | rust: `true` empacota o app Tauri de `build_release` com o `cargo tauri build`: deb, rpm e AppImage no Linux; msi e instalador NSIS no Windows. Exige `build_release` e `caminho_tauri`. |
| `caminho_tauri` | diretório do `tauri.conf.json`, relativo à raiz do checkout, sem `/` no começo e sem `..`. Só com `empacotar_tauri`. |
| `binarios_extra` | rust: pacotes do workspace, separados por espaço, publicados como arquivo: `<bin>-<alvo>.tar.gz` no Linux, `<bin>-<alvo>.zip` no Windows, com o binário e o `LICENSE` da raiz. |
| `carimbar_versao` | rust: `true` escreve o input `versao` (a do produto) no `Cargo.toml` antes do build de release e confere o `--version` de cada binário extra. |

Os campos a partir de `so` são opcionais. Sem eles o componente roda os mesmos
passos e comandos de antes, no `ubuntu-latest`, com duas diferenças em todo
componente rust. A chave do cache do `target/` ganhou o runner (ver abaixo), e
o primeiro run depois da mudança compila sem cache. E o passo novo `Alvo do
runner` roda antes do fmt: guarda a tabela SO → alvo, que antes morava no
passo do `cargo-llvm-cov` (mesma URL, mesmo hash), e faz um `cargo metadata
--no-deps`, sem rede.

O `qualidade.yml` também recebe o input `versao`, a versão do **produto**
(`1.4.0`), a que o job `versao` calculou. Não confundir com o campo `versao` de
um componente, que é a versão da linguagem. Só `carimbar_versao` o lê.

`fail-fast: false` de propósito: o padrão mata os outros componentes quando um
falha e mostra só o primeiro erro — com três componentes, isso vira três rodadas
de CI para descobrir três problemas que dava para ver de uma vez.

### Rust

Entrou em 2026-09-15, com o `basalto`. Três decisões que valem registrar:

**Sem action de terceiro.** A imagem do runner já traz o toolchain stable com
`cargo` e `rustup` no PATH. Uma action só para instalar o que já existe seria
mais uma dependência fixada por SHA, com acesso ao token do run, para fazer
nada. `preparar` só acrescenta os componentes (`rustfmt`, `clippy`,
`llvm-tools-preview`) e, quando `versao` vem preenchida, instala e fixa aquele
toolchain.

**`cargo-llvm-cov` por binário pronto, em versão fixa.** Compilar a ferramenta
custa perto de dois minutos e ela não é o que está sendo testado. A versão é
fixa e não `latest/download` — mesmo argumento dos SHAs em `actions.lock.json`:
`latest` é ponteiro móvel, e quem publica decide o que roda aqui dentro.

**`cargo llvm-cov` já roda os testes.** Não há `cargo test` antes dele: seria a
mesma suíte duas vezes. A cobertura sai em LCOV, que é o que o portão desta
esteira lê e o que o Sonar importa.

Dois caches, em lugares diferentes e por um motivo: `~/.cargo/registry` e
`~/.cargo/git` são globais e ficam em `preparar`; o `target/` depende do
`caminho` do componente, e um passo `uses:` ignora
`defaults.run.working-directory` — então ele é cacheado em `qualidade.yml`, onde
o caminho é conhecido.

No Sonar, as propriedades são `sonar.rust.lcov.reportPaths` (ou
`sonar.rust.cobertura.reportPaths`) e `sonar.rust.cargo.manifestPaths`. O
analisador de Rust do SonarQube Cloud não compila e não roda o Clippy: medido
no `ddc-control` (2026-09-28), o sensor `Rust Enterprise` analisou o workspace
em 4,6 s com o perfil *Sonar way comprehensive*, sem uma linha de Clippy no log.
O Clippy com `-D warnings` é portão do job de qualidade. O que compila no job do
Sonar é o `comando_testes`, que mede a cobertura: por isso ele pede o toolchain
(`sonar_versao_linguagem`) e, num app Tauri, as bibliotecas de sistema
(`sonar_pacotes_sistema`).

#### Windows, pacotes do sistema, auditoria e build de release

Entrou em 2026-09-27, com o `ddc-control` — um app de bandeja em Tauri 2 que
precisa compilar e passar nos testes em Linux **e** Windows. O exemplo
[`ci-rust-desktop.yml`](exemplos/ci-rust-desktop.yml) é essa forma.

**`so: windows-latest`.** O componente roda no Windows com os mesmos passos. Os
`run:` do `qualidade.yml` usam `bash` também lá (o Git Bash da imagem), e não o
`pwsh` padrão: os scripts são os mesmos nos dois SOs. O `cargo-llvm-cov` vem no
pacote do SO do runner. O `relatar-cobertura` roda sem mudança: o Python do
`windows-latest` já responde como `python3` no Git Bash (medido em 2026-09-27, o
3.12.10 do tool cache). O piso de cobertura costuma ficar no componente Linux
(`cobertura: 0` no Windows): o painel relata, e o número que vale não depende de
código `cfg(windows)`. Com `so` fora de `ubuntu-*`/`windows-*` o job roda no
`ubuntu-latest` e reprova no primeiro passo. Passado direto, um rótulo que
nenhum runner tem deixaria o job esperando na fila, sem dizer por quê.

**Windows só com `rust`.** É a única linguagem medida lá, com o `shell: bash` e
o `preparar`. dotnet, python, node e go nunca rodaram nessa combinação, e o
`go test -race` ainda pede cgo com um gcc que a imagem não traz. Um componente
`windows-*` de outra linguagem reprova no `Conferir componente`, dizendo isso,
em vez de quebrar no meio do build. Para liberar outra linguagem, é preciso um
run real que a prove, no mesmo PR que a libera.

**`pacotes_sistema`.** O que o crate linka e a imagem do runner não traz: no
Tauri, o WebKitGTK (`libwebkit2gtk-4.1-dev`). A lista é validada por regex no
primeiro passo e entra no `apt-get install` por `env`, nunca interpolada no
script. Só vale em Linux: pedir apt num runner Windows reprova, em vez de ser
ignorado calado.

**`auditoria: true`.** Um passo `cargo audit` no `Cargo.lock` do componente,
antes do clippy: leva segundos, e dependência vulnerável é motivo para parar
antes da compilação longa. As exceções moram no `.cargo/audit.toml` do
repositório que as assume, cada uma com o motivo, e não aqui. Não há
`--ignore`, `|| true` nem `severity_threshold`: vulnerabilidade que o chamador
não ignorou reprova. Só em Linux: o `Cargo.lock` é o mesmo em qualquer SO, e
auditá-lo duas vezes não prova nada novo.

**`build_release`.** O `cargo llvm-cov` compila instrumentado, em perfil de
teste. Só um `cargo build --release --locked` prova que o binário de produção
compila — no Tauri, com `custom-protocol` e os recursos do Windows. O passo
vem depois dos testes e se chama `Build <pacote> (release)`.

**Binário pronto, versão fixa, hash conferido.** O `cargo-llvm-cov` (0.9.1),
o `cargo-audit` (0.22.2) e o `tauri-cli` (2.12.0) chegam como binário publicado
na release de cada projeto, e não por `cargo install`, que levaria minutos
compilando a ferramenta na versão que o crates.io tiver hoje. A versão fixa diz
o que baixar. O sha256, tirado do `digest` que o GitHub mostra em cada arquivo
da release, prova que chegou isso. Arquivo que não bate não é extraído. Para
subir uma delas, troque a versão e o hash juntos, num PR.

#### Empacotamento Tauri e versão carimbada

Entrou em 2026-09-28, também com o `ddc-control`: o CI que só compila e testa
não entrega nada para quem quer instalar. Com os quatro campos novos, o mesmo
job que testou produz os instaladores, e o `lancar.yml` os anexa à release
(ver [Pacotes na release](#pacotes-na-release)).

**A versão é carimbada, não escrita.** O `Cargo.toml` do repositório diz
`0.0.0`, e o passo `Carimbar versao` escreve nele a versão que o job `versao`
calculou, antes do build de release. É a mesma ideia do `helm package
--version` do `helm-charts`: nenhum número escrito à mão e nenhum commit de bot
na `main`. Só o `version` do `[workspace.package]` (ou do `[package]`) muda; o
`Cargo.lock` acompanha com `cargo update --workspace --offline`, e o passo
reprova se o lock mudar em qualquer linha além das `version` dos membros. Em
pull request a versão carimbada é a que o push vai ter, então os artefatos do
PR já são os pacotes da próxima release. `Conferir versao dos binarios` executa
cada binário extra com `--version` (o `.exe` no Windows) e reprova se a versão
não aparecer. O limite do MSI (major e minor até 255, patch até 65535) reprova
no primeiro passo, antes do checkout.

**Os passos, depois dos testes:** `Carimbar versao`, `Build <pacote> (release)`,
`Build binarios extra (release)`, `Conferir versao dos binarios`, `Empacotar
binarios extra`, `Instalar tauri-cli`, `Ferramentas do AppImage` (só no Linux),
`Empacotar <pacote> (Tauri)` e `Guardar pacotes`. Os nomes são contrato: quem
chama pode consultá-los pela API.

**Um arquivo por bundler, com a versão no nome e sem espaço.** O Tauri nomeia
os pacotes pelo `productName` (`DDC Control_0.1.0_amd64.deb`). O passo apaga o
`bundle/` antigo do `target/` (o cache traz pacotes de runs anteriores), exige
exatamente um arquivo por bundler, põe o nome do produto em minúsculas com `-`
no lugar de espaço (`ddc-control_0.1.0_amd64.deb`) e reprova nome sem a versão.
Tudo vai para `dist/`, na raiz do checkout, e dali para o artefato
`pacotes-<nome>`. Os binários extra entram no mesmo artefato, como
`<bin>-<alvo>.tar.gz` ou `.zip` com só o binário e o `LICENSE`. O alvo sai de
uma tabela só, no passo `Alvo do runner`, que o `cargo-llvm-cov` também lê.

**Linux no `ubuntu-22.04`.** Os pacotes ligam dinamicamente na glibc de onde
foram construídos: feitos no `ubuntu-latest` (24.04, glibc 2.39), não rodariam
no Ubuntu 22.04 nem no Debian 12. Por isso o componente Linux que empacota usa
`so: ubuntu-22.04`, e a chave do cache do `target/` leva o runner: um `target/`
do 24.04 restaurado no 22.04 desfaria isso calado. As ferramentas também
precisam rodar lá: o `cargo-audit` vem no pacote musl, estático, porque o gnu
da 0.22.2 pede a glibc 2.39; o `tauri-cli` 2.12.0 pede no máximo a 2.34. E o
`relatar-cobertura` pede Python 3.11 (`typing.Self`), mas o `python3` do 22.04
é o 3.10: com `so` escrito, o job confere o `python3` do runner e, se for mais
velho, instala o 3.12 com o `setup-python` antes de tudo.

**As ferramentas do AppImage, fixadas e conferidas.** Para montar o AppImage, o
bundler do Tauri (o `prepare_tools` do tauri-bundler 2.10.0, que o tauri-cli
2.12.0 usa) baixa sem conferir hash três arquivos que vão para dentro do pacote
publicado: o `AppRun`, que é o ponto de entrada do AppImage; o `linuxdeploy`; e
o plugin `linuxdeploy-plugin-appimage` da release `continuous`, que o dono
troca quando quer. O `appimagetool` de dentro do plugin ainda baixa, também da
`continuous`, o runtime type2: a cabeça ELF que roda primeiro quando alguém
abre o AppImage. O passo `Ferramentas do AppImage` baixa os quatro antes, de
URL fixa, e confere o sha256 de cada um:

| Arquivo | De onde | sha256 |
|---|---|---|
| `AppRun-x86_64` | `tauri-apps/binary-releases`, release `apprun-old` | `f30140a4…` |
| `linuxdeploy-07333c6-x86_64.AppImage` | `tauri-apps/binary-releases`, release `linuxdeploy-07333c6` | `36a2d7e2…` |
| `linuxdeploy-plugin-appimage.AppImage` | `linuxdeploy/linuxdeploy-plugin-appimage`, release `1-alpha-20250213-1` | `992d502a…` |
| `runtime-x86_64` | `AppImage/type2-runtime`, release `20251108` | `2fca8b44…` |

Os três primeiros vão para o `$XDG_CACHE_HOME/tauri`, com o nome que o
`prepare_tools` procura, e ele só baixa o que não existe. O passo Tauri aponta
o `XDG_CACHE_HOME` para lá. O runtime entra pelo `LDAI_RUNTIME_FILE`, que o
plugin repassa ao `appimagetool` como `--runtime-file`. O plugin e o runtime
vêm das últimas releases **versionadas**, e não da `continuous`. Duas travas
provam isso no próprio job: qualquer linha `Downloading` do bundler na saída
reprova o passo, e o AppImage tem de começar com o runtime conferido, byte a
byte, fora as seções que o `appimagetool` preenche (digest, update info e
assinatura). Para subir o `tauri-cli`, confira esta lista no `prepare_tools`
da versão nova: se um nome mudar, a primeira trava reprova. O
`bundle.useLocalToolsDir` do `tauri.conf.json` não é suportado, porque muda o
diretório de ferramentas, e a mesma trava o acusa.

**No Windows**, o Git Bash não traz `zip`: o `.zip` do binário extra sai do
7-Zip da imagem do runner, que também abre o `.zip` do `tauri-cli`. O WiX e o
NSIS o próprio bundler baixa com hash fixo no código (`validating hash` no
log): sha256 no WiX, sha1 no NSIS e no `nsis_tauri_utils`.

---

## Pré-requisitos fora daqui

1. **`apps/<nome>/values.yaml` no repositório de GitOps.** O deploy falha de
   propósito se não existir: quem define o que um app é não é o pipeline.
2. **Credencial de escrita no GitOps** — `GITOPS_SSH_KEY` (chave de deploy
   criada *no* repositório de GitOps, preferida: alcança aquele repositório e
   mais nada) ou `GITOPS_TOKEN` (fine-grained, `Contents: RW`).
3. **`permissions` declarado no job que chama** — `contents: write` para a tag e
   a release, `packages: write` para a imagem e o alias, `security-events:
   write` para o SARIF. Sem isso o run morre em `startup_failure` com
   *"requesting 'packages: write', but is only allowed 'packages: read'"*, que
   **não aparece no log de passo nenhum**.
4. **`SONAR_TOKEN`** no repositório, para a análise, e no SonarQube Cloud a
   **Análise Automática desligada** no projeto (Administration → Analysis
   Method). Com ela ligada, o scanner do CI reprova com *"You are running CI
   analysis while Automatic Analysis is enabled"*. E ela não substitui o CI:
   não recebe cobertura, e no `ddc-control` não analisou uma linha de Rust.
5. **Imagem acessível ao cluster.** Pacote privado no GHCR sem `imagePullSecret`
   deixa o pod em `ImagePullBackOff` dizendo que não encontrou a imagem — o que
   não parece um problema de credencial.
6. **O `Portao` como status check obrigatório** no ruleset da branch de
   produção ([O mínimo exigido](#o-mínimo-exigido)).
