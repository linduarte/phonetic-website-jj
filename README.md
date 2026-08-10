# 📘 Phonetic Website — Estudo Comparativo: Git vs. Jujutsu (`jj`)

> *"Para entender o presente do controle de versão, é preciso respeitar quem moldou suas fundações e reconhecer quem está projetando seu futuro."*

---

### 🏛️ Origens e Filosofia

* **Git (Linus Torvalds, 2005):** Projetado pelo criador do Linux para substituir o BitKeeper, o Git revolucionou o desenvolvimento de software com sua arquitetura distribuída, velocidade e integridade por meio de hashes DAG (*Directed Acyclic Graph*). No entanto, sua interface e modelo mental acumularam complexidades que frequentemente geram atrito na Staging Area e no gerenciamento de estado.

* **Jujutsu (Martin von Zweigbergk, 2021+):** Desenvolvido por Martin von Zweigbergk (especialista em ferramentas de controle de versão com histórico marcante no desenvolvimento do Git e do Mercurial no Google), o **Jujutsu (`jj`)** surge como um controle de versão moderno e compatível com a árvore do Git. Ele reimagina o fluxo de trabalho mantendo o motor do Git sob o capô, mas eliminando o atrito da *staging area*, introduzindo rascunhos automáticos, operações desfazíveis (`jj undo`) e o tratamento de conflitos como dados de primeira classe.

Este repositório acompanha e adapta os exercícios do livro de **Roberto Vormittag**, traduzindo o fluxo tradicional do Git para a mentalidade elegante e fluida do Jujutsu.



#📜 Preâmbulo: Do Reinado Absoluto do Git à Ousadia Jovem do Jujutsu
#### 👑 O Rei Soberano: Mais de Duas Décadas de Git
Há mais de vinte anos, o Git reina absoluto e incontestável no desenvolvimento de software. Criado para suprir a necessidade de um controle de versão distribuído, rápido e robusto, ele se transformou na espinha dorsal de praticamente todo projeto moderno — da simples página web na lousa de um estudante ao desenvolvimento corporativo de grande escala integrado a plataformas como o GitHub. Ele moldou nossa forma de pensar sobre branches, commits e colaboração. Contudo, o peso dos anos traz consigo decisões de design originais que, embora geniais para a sua época, hoje impõem barreiras de fricção mental desnecessárias (como a famosa e temida staging area para quem está começando).

#### 🥋 O Jovem Revolucionário: A "Não-História" do Jujutsu
Em contrapartida, o Jujutsu (jj) surge quase como um adolescente audacioso: ainda em fase experimental, desbravando caminhos e tomando seus primeiros passos em direção à maturidade, mas carregando uma energia capaz de promover mudanças sísmicas na forma como encaramos o versionamento. O jj não tenta apenas ser mais uma interface para o Git; ele propõe repensar o modelo mental da ferramenta. Ao eliminar a necessidade de pensar em termos de áreas de transição e focar inteiramente em um grafo dinâmico de revisões (Parent e Working Copy), ele acena para o futuro com uma leveza impressionante.

## 🎨 Modelo Mental: A Arquitetura Visual do Git vs. Jujutsu

Para entender os ganhos práticos do Jujutsu, precisamos contrastar a forma como cada ferramenta lida com o seu código.

### 1. O Fluxo Tradicional do Git: As Três Áreas de Fricção

No Git clássico (como apresentado na didática de Roberto Vormittag), o desenvolvedor precisa transitar o código por três etapas distintas antes que ele seja salvo no histórico:

```mermaid
graph LR
    WD["📁 Working Directory<br/><i>(Arquivos no Disco)</i>"]
    SA["⏳ Staging Area / Index<br/><i>(Sala de Espera)</i>"]
    REPO["📦 Repository / HEAD<br/><i>(Histórico Gravado)</i>"]

    WD -- "git add" --> SA
    SA -- "git commit" --> REPO
    SA -. "git restore --staged" .-> WD
    REPO -. "git reset" .-> SA

    style WD fill:#2d3748,stroke:#cbd5e0,color:#fff
    style SA fill:#d69e2e,stroke:#cbd5e0,color:#fff
    style REPO fill:#2b6cb0,stroke:#cbd5e0,color:#fff

```
A Fricção no Git: Se você alterar um arquivo e esquecer de executar o git add, suas mudanças ficam "soltas" e não entram no commit. O iniciante precisa gerenciar manualmente o que entra e o que sai da Staging Area.

2. O Modelo do Jujutsu (jj): O Grafo Vivente
No Jujutsu, a Staging Area não existe. Sua pasta de trabalho (Working Copy) é sempre uma revisão ativa do próprio histórico:
```mermaid
graph TD
    OLD["📜 Commit Anterior / Histórico<br/>(Revisão consolidada)"]
    PARENT["📌 Parent Revision (@-)<br/>Commit base estável"]
    WORK["✏️ Working Copy Revision (@)<br/>Seu disco local agora (Rascunho vivo)"]

    OLD --> PARENT
    PARENT --> WORK

    classDef past fill:#1a202c,stroke:#4a5568,color:#a0aec0
    classDef parent fill:#2b6cb0,stroke:#63b3ed,color:#fff
    classDef working fill:#6b46c1,stroke:#b794f4,color:#fff

    class OLD past
    class PARENT parent
    class WORK working
```

3. A Coexistência Pacífica: O Modo --colocate
Ao utilizar o jj git init --colocate, as duas estruturas trabalham em conjunto sob o mesmo diretório. O jj gerencia o rascunho enquanto mantém a pasta .git 100% atualizada para o GitHub e outras ferramentas:

```mermaid
graph TD
    subgraph Projeto ["📂 phonetic-website-jj"]
        GIT["⚙️ .git/<br/><i>Backend Git Tradicional</i>"]
        JJ["🥋 .jj/<br/><i>Motor Jujutsu</i>"]
        FILES["📄 Arquivos do Projeto<br/><i>(index.html, style.css)</i>"]
    end

    FILES <-->|"Rastreamento Contínuo"| JJ
    JJ <-->|"Sincronização Automática"| GIT
    GIT <-->|"Remote Push / Pull"| GITHUB["🐙 GitHub Remote"]

    style GIT fill:#c53030,stroke:#cbd5e0,color:#fff
    style JJ fill:#805ad5,stroke:#cbd5e0,color:#fff
    style FILES fill:#2d3748,stroke:#cbd5e0,color:#fff
    style GITHUB fill:#1a202c,stroke:#cbd5e0,color:#fff
```

### Criando o site que nos servirá de apoio ao longo de todo processo de demonstrações: 

### 🛠️ Passo a Passo: Inicializando o Repositório e o Prompt Visual

Com o conceito em mente, executamos os comandos no PowerShell para criar o ambiente do projeto `phonetic-website-jj`.

### 1. A Sequência de Comandos no Terminal

```powershell
# 1. Cria a pasta do projeto
mkdir phonetic-website-jj

# 2. Entra no diretório recém-criado
cd phonetic-website-jj

# 3. Inicializa o repositório no modo híbrido (JJ + Git)
jj git init --colocate

```
> $|$
Inicialize o repositório em modo colocated:
Este comando vai criar tanto a estrutura do Jujutsu (.jj) quanto a do Git (.git) simultaneamente.

### 4. Vincula o repositório local ao GitHub
git remote add origin [https://github.com/linduarte/phonetic-website-jj.git](https://github.com/linduarte/phonetic-website-jj.git)

![](_assets/image-20260805-153841-0d4xnt.png)

### 🔍 Anatomia do Terminal: O que aconteceu na imagem?

Analisando a execução passo a passo, é possível observar o momento exato em que a combinação do **Starship** (nosso renderizador visual de prompt) com o **Jujutsu** entra em ação:

1. **`mkdir` e `cd` (Criação e Navegação):**
   Antes da inicialização, o prompt exibe apenas o caminho do diretório (`D:\reposground\personal\phonetic-website-jj`). O terminal ainda não identifica nenhum repositório ativo.

2. **`jj git init --colocate` (A Inicialização Híbrida):**
   O Jujutsu responde confirmando `Initialized repo in "."`. A partir deste milissegundo, duas estruturas nascem simultaneamente na pasta:
   * A pasta `.jj/` (para o motor moderno do Jujutsu).
   * A pasta `.git/` (devido à flag `--colocate`, garantindo total compatibilidade com ferramentas do ecossistema Git).

3. **A Transformação do Prompt (A Leitura Visual do Starship):**
   Assim que o repositório é criado, o **Starship** (que é um utilitário de prompt configurado no PowerShell para ler o estado do sistema) detecta a presença do `.jj` e altera automaticamente a interface do terminal:
   ```text
   ..._phonetic-website-jj 🥋 vrrz 🕒15:07 >

🥋 (Kimono do Jujutsu): O símbolo das artes marciais que o Starship utiliza para indicar visualmente que você está dentro de um repositório sob gestão do Jujutsu.

vrrz (Change ID do Trabalhador Ativo @): Este é o identificador único e estável da sua Working Copy Revision (@). No jj, cada rascunho ativo recebe um código curto de letras (como vrrz) para que você saiba exatamente em qual "página em branco" do histórico está pisando.

git remote add origin ... (Conexão com o GitHub):
Como o repositório opera no modo colocated, o comando nativo do git funciona perfeitamente para vincular o projeto ao GitHub, provando a convivência harmônica entre as duas ferramentas.

💡 Nota: Se você deseja configurar o Starship no seu PowerShell para ter essa mesma leitura visual do Jujutsu em tempo real, confira o Apêndice A no final deste guia.

E no nosso Apêndice A no final do documento, o trecho do starship.toml se consolida assim:

```TOML, INI
[jj]
symbol = "🥋 "
format = "on [$symbol$change_id]($style) [($description)]($style) [$working_copy]($style) "
style = "bold purple"
```

📝 O Ponto Zero: Comparando jj status vs git status
Antes de colar qualquer arquivo do projeto, executamos ambos os comandos para observar como cada ferramenta enxerga a "pasta vazia":

```Powershell
jj status
git status
```
![](_assets/image-20260805-160721-q6qf17.png)

 🔍 O que a imagem nos revela?
1. A Visão do Jujutsu (jj status):
The working copy has no changes.: Confirma que o diretório está limpo.

Working copy (@) : vrrznuln b2993dd8 (empty) (no description set):

@: Indica a sua Working Copy Revision ativa.

vrrznuln: O Change ID único (a identidade estável dessa alteração).

b2993dd8: O Commit ID de backend.

(empty): Confirma que este commit rascunho ainda não possui arquivos modificados.

Parent commit (@-) : zzzzzzzz 00000000 (empty) (no description set):

Mostra que o pai (@-) do seu rascunho é a raiz nula (root()).

2. A Visão do Git (git status):
On branch main: O Git foca na branch ativa.

No commits yet: Indica que o repositório está na estaca zero.

nothing to commit (create/copy files and use "git add" to track):

Aqui está a linguagem clássica do Git: ele avisa explicitamente que você precisará usar o "git add" assim que criar arquivos.


###💡 Por que essa comparação é reveladora?
No Git, um repositório sem commits é um "vazio". No Jujutsu, mesmo sem arquivos, você já possui uma cópia de trabalho ativa (@) com um identificador (vrrznuln) pronta para receber edições. O "espaço de trabalho" já existe antes mesmo do primeiro arquivo nascer!

![](_assets/image-20260805-162320-06l52p.png)


📝 O Momento de Ouro: Inserindo os Arquivos do "Phonetic Website"
Ao copiar os arquivos do site para a pasta, executamos novamente jj status e git status. O contraste fala por si só:

1. A Reação do Jujutsu (jj status):
A README.md, A cities.html, etc.: O prefixo A (Added) em verde confirma que o jj já absorveu automaticamente todos os arquivos para a revisão ativa @.

Zero comandos adicionais: Você não precisou digitar git add . ou selecionar arquivos. O rascunho @ é vivo e está pronto.

2. A Reação do Git (git status):
Changes not staged for commit: O Git coloca os arquivos em um limbo ("não preparados").

no changes added to commit (use "git add"...): Ele exige explicitamente uma ação manual do usuário antes que qualquer coisa possa ser gravada.

🎯 O Diagnóstico para o Guia
Essa imagem demonstra visualmente o fim da fricção do Staging Area: enquanto o Git obriga o iniciante a entender o conceito de "preparar arquivos", o Jujutsu simplesmente entende que se os arquivos estão no disco, eles pertencem à sua revisão de trabalho atual.

No livro do Vormittag, este capítulo é dedicado inteiramente a ensinar o leitor a selecionar os arquivos e movê-los para o index via git add. No nosso guia do Jujutsu (jj), transformamos essa etapa em uma grande revelação didática: a etapa que não precisa ser executada!


## 🛑 Step 4: Adding files to the index (staging area) — Ou a Etapa Fantasma

No capítulo 3 do livro de Roberto Vormittag, o **Step 4** é o momento em que o leitor aprende a usar o comando:

```bash
git add .
# ou
git add index.html
```
A finalidade no Git tradicional é "preparar" os arquivos (staging) antes de consolidar o commit.

👻 Por que no Jujutsu esta etapa é "Fantasma"?
Como vimos na captura de tela do nosso terminal no passo anterior, o Jujutsu elimina o conceito de staging area.

No momento em que os arquivos do Phonetic Website foram colocados na pasta, o jj os incluiu imediatamente no nó de trabalho ativo (@).

No Git: Trabalho no disco ➔ (exige git add) ➔ Staging Area ➔ (exige git commit) ➔ Histórico

No Jujutsu: Trabalho no disco = Working Copy Revision (@) (Já está no histórico como um rascunho vivo!)

💡 E se eu quisesse commitar apenas ALGUNS arquivos?
Um ponto crucial que o iniciante pode perguntar é: "Se o jj rastreia tudo automaticamente, como faço se quiser separar as mudanças em commits diferentes (o equivalente a um git add seletivo)?"

No jj, você não escolhe o que "adiciona", você escolhe como divide o seu rascunho!

Se você quiser mover apenas parte dos arquivos para um commit anterior ou novo, o Jujutsu oferece o comando jj split:

```Powershell
# Divide o rascunho atual (@) permitindo escolher quais arquivos vão para a revisão pai
jj split
```
O jj abrirá uma interface interativa para você escolher quais arquivos ficam na revisão anterior e quais continuam no rascunho. Sem necessidade de gerenciar o index.

![](_assets/image-20260805-163927-7nvghg.png)

Essa tela de interface TUI (Terminal User Interface) do Jujutsu é um dos recursos mais elegantes da ferramenta. Ela aparece justamente quando você quer responder àquela pergunta: "Quero dividir as alterações do meu rascunho em dois commits separados".

📝 O que estamos vendo na tela?
A interface do jj split apresenta a lista de todos os arquivos modificados no seu rascunho ativo:

[ ] (Caixas desmarcadas): Arquivos que vão permanecer no primeiro commit (a revisão que fica para trás).

[X] (Caixas marcadas / selecionadas): Arquivos que vão para o segundo commit (o novo rascunho).

README.md (Destacado): O cursor está posicionado sobre o arquivo README.md.

(+) na direita: Indica que o arquivo foi recém-criado/adicionado.

🛠️ Como interagir nesta tela:
Espaço (Space): Alterna entre marcar [X] e desmarcar [ ] o arquivo selecionado.

Seta para Cima / Baixo: Navega pela lista de arquivos.

c ou Ctrl+C / Enter (conforme a instrução do menu): Confirma a divisão.

```Plaintext
Quit
You have changes to 1 file. Are you sure you want to quit?
```
📝 O que a imagem nos mostra?
Seleção do Arquivo: Você marcou o README.md (o marcador mudou de ( ) para (•)).

Proteção Contra Erros: Ao tentar sair antes de concluir a operação, o jj abre esse aviso de segurança alertando que existem alterações pendentes em 1 arquivo, evitando que você cancele o processo sem querer.

🛠️ Como prosseguir no terminal agora:
Se você quiser CANCELAR o split (mantendo todos os arquivos juntos no mesmo commit inicial):

![](_assets/image-20260805-165442-gwb54e.png)

Selecione [Quit] com as setas e pressione Enter (ou pressione Esc).

Se você quiser CONFIRMAR a divisão (colocando os arquivos .html e .css no primeiro commit e o README.md no segundo commit):

Selecione [Go Back], pressione Enter, e depois selecione a opção de confirmar a divisão no menu do topo (c ou Ctrl+C, dependendo da tecla informada no rodapé).

Assim que você fechar a tela da TUI, podemos dar o jj describe no rascunho e preparar para subir o código para o GitHub.

[Go Back] [Quit]

Ao selecionar [Quit] e fechar a TUI, o Jujutsu simplesmente reportou:

```Plaintext
Error: Failed to edit diff
Caused by:
1: Failed to record changes
2: cancelled by user
```

Isso garante ao leitor do guia que cancelar uma operação é 100% seguro: nada foi alterado, nenhum arquivo foi perdido e seu rascunho @ continua intacto com todos os arquivos do Phonetic Website juntos!

> 🛡️ **Segurança do Jujutsu:** Caso você abra o `jj split` e decida cancelar (saindo da interface TUI), o `jj` interrompe o processo sem alterar nada (`cancelled by user`). Todos os seus arquivos permanecem intactos na revisão atual.

### 🚀 5. Publicando no GitHub: Bookmark e Push

No Jujutsu, as "branches" do Git são chamadas de **Bookmarks**. Para enviar nossa alteração para o repositório remoto no GitHub, associamos um *bookmark* à nossa revisão e executamos o envio:

```powershell
# 1. Define a intenção da revisão atual
jj describe -m "feat: adiciona estrutura inicial do Phonetic Website"

# 2. Cria o bookmark 'main' apontando para a cópia de trabalho (@)
jj bookmark create main -r "@"

# 3. Envia o bookmark para o repositório remoto (GitHub)
jj git push -b main
```

![](_assets/image-20260808-191428-gfssr6.png)

![](_assets/image-20260808-191504-io21m6.png)

![](_assets/image-20260808-192413-kxgepz.png)

🔍 Anatomia da Saída no Terminal

```Plaintext
Updated signatures of 1 commits.
Changes to push to origin:
  bookmark: main [add to 5ed013711bbf]
git: Writing objects: 100% (11/11)... done.
Warning: The working-copy commit became immutable; a new commit has been created on top of it.
Working copy (@) now at: yttrqkpk db304b0d (empty) (no description set)
Parent commit (@-)   : vrrznuln 5ed01371 main | feat: adiciona estrutura inicial do Phonetic Website
```

🎯 O que acabou de acontecer aqui?
Updated signatures of 1 commits: Se a assinatura de commits via SSH estiver habilitada no seu ambiente, o jj assina a revisão automaticamente antes de transmiti-la para o GitHub.

The working-copy commit became immutable: Conceito fundamental do Jujutsu! Assim que um commit é enviado para o servidor remoto, o jj o marca como imutável. Isso impede que você reescreva acidentalmente um histórico que já se tornou público.

A Nova Folha em Branco (yttrqkpk): Em vez de deixar você preso na alteração recém-enviada, o Jujutsu "congela" a revisão vrrz na main e abre instantaneamente um novo rascunho limpo (yttr) no topo da árvore, pronto para os seus próximos passos.

🛠️ 6.0 Implementando uma Feature Request: Adicionando a Letra "D"

Uma *feature request* é uma solicitação para alterar ou adicionar novas funcionalidades a uma aplicação. Neste exercício, recebemos o requisito de incluir a letra **D** em todo o **Phonetic Website**.

Para isso, editamos os três arquivos HTML no diretório de trabalho:
* **`cities.html`**: adição da cidade **Detroit**
* **`names.html`**: adição do nome **David**
* **`pilots.html`**: adição do termo fonético de aviação **Delta**

## 💾 6.1 Salvando a Nova Versão no Repositório Local

Conforme apresentado por Vormittag, após realizar as alterações (adição da letra "D" em `cities.html`, `names.html` e `pilots.html`), o próximo passo é armazenar essas mudanças como uma nova versão do site no repositório local.

---

### 🔄 A Diferença entre os Dois Modelos

#### O Modelo do Git (Duas Fases)
No Git tradicional, esse processo exige duas etapas distintas:
1. **`git add .` (Staging):** Prepara e agrupa todas as alterações relacionadas no *Index*.
2. **`git commit -m "..."`:** Grava o estado do *staging* como um novo commit com uma mensagem descritiva.

#### O Modelo do Jujutsu (Fase Única e Rastreamento Contínuo)
No **Jujutsu**, não existe a etapa intermediária de *staging*. O `jj` já agrupou e rastreou as modificações nos três arquivos em tempo real na sua cópia de trabalho atual (`@`).

Para transformar o rascunho ativo nessa nova versão oficial (o equivalente ao commit no Git), basta **descrever a intenção da alteração**:

```Powershell
jj describe -m "feat: adiciona letra D aos arquivos HTML"
```
2. Avançando o Bookmark Local
```Powershell
jj bookmark move main --to "@"
```
3. Enviando ao GitHub

```Powershell
jj git push -b main
```
![](_assets/image-20260810-134336-x8i6oi.png)

![](_assets/image-20260810-134956-ho8klt.png)

![](_assets/image-20260810-135024-na0f53.png)

![](_assets/image-20260810-135212-7nekvf.png)

## 🔍 4.3 Inspecionando o Estado (`git status` vs `jj status`)

Após finalizar o commit e enviar as alterações, se executarmos o comando do Git tradicional:

```powershell
git status
```
```Plaintext
Not currently on any branch.
nothing to commit, working tree clean
```
![](_assets/image-20260810-140421-lvckvh.png)

💡 Entendendo o Comportamento Interno
No Git (detached HEAD): O Git relata que a working tree está limpa (nothing to commit), mas indica Not currently on any branch. Isso ocorre porque o Jujutsu aponta o HEAD do Git diretamente para a revisão ativa (@), operando sem depender da movimentação do ponteiro de branch do Git.

No Jujutsu (jj status): O Jujutsu mostra que o commit anterior foi consolidado e que uma nova revisão em branco já está pronta e ativa no diretório de trabalho, aguardando as próximas alterações.

2. Visualização via Jujutsu (jj status)
```Powershell
jj status
```
```Plaintext
The working copy has no changes.
Working copy (@) : xpnlxtns 2c3f72da (empty) (no description set)
Parent commit (@-): yttrqkpk 82114ae1 main | feat: adiciona letra D aos arquivos HTML
```
![](_assets/image-20260810-140600-f6rso4.png)
💡 Conclusão
Enquanto o Git encerra o ciclo sinalizando que não há nada pendente, o Jujutsu já posiciona o desenvolvedor em um novo rascunho em branco (@), eliminando a necessidade de executar comandos manuais para iniciar a próxima alteração.


## 📜 Visualizando o Histórico do Projeto (`git log` vs `jj log`)

No capítulo *Viewing Project History*, Vormittag ensina como inspecionar o histórico de alterações do repositório.

---

### 1. No Git Tradicional (`git log`)
Ao executar o comando do Git:

```powershell
git log
```
```Plaintext
commit 82114ae1d271814fc0716ec437f29b80a4a0b811 (HEAD, origin/main, main)
Author: Charles Duarte <140444382+linduarte@users.noreply.github.com>
Date:   Sun Aug 9 18:55:04 2026 -0300

    feat: adiciona letra D aos arquivos HTML
```
![](_assets/image-20260810-141509-swliff.png)

> $|$ Análise: O Git lê o histórico linearmente até o ponteiro HEAD. Ele mostra que main e origin/main estão perfeitamente sincronizados no commit 82114ae1, mas ignora a existência do rascunho em aberto mantido pelo Jujutsu.

2. No Jujutsu (jj log)

```Powershell
jj log
```
```Plaintext
@  xpnlxtns 140444382+linduarte@users.noreply.github.com 2026-08-10 13:49:00 2c3f72da [✓]
│  (empty) (no description set)
◆  yttrqkpk 140444382+linduarte@users.noreply.github.com 2026-08-10 13:48:21 main 82114ae1 [✓]
│  feat: adiciona letra D aos arquivos HTML
```
![](_assets/image-20260810-142022-2yl500.png)

💡 Vantagens da Leitura no Jujutsu
Clareza de Estado: O jj log exibe em uma única árvore o rascunho em aberto (@), os commits selados (◆), os ponteiros de branch/bookmark (main) e os ícones de verificação de assinatura [✓].

Mapeamento Transparente: Permite visualizar ao mesmo tempo o Change ID do Jujutsu (ex: yttrqkpk) e a Commit Hash do Git (ex: 82114ae1).

🔀 Branches no Git vs. Bookmarks no Jujutsu
1. No Git Tradicional
Uma branch é um ponteiro móvel apontando para o commit mais recente de uma sequência de alterações.

Você precisa obrigatoriamente criar ou fazer checkout para uma branch (git checkout -b minha-feature) antes de começar a trabalhar.

O histórico é centrado no nome da branch.

2. No Jujutsu (jj)
Tudo é uma revisão (Commit em Grafo): O Jujutsu não exige que você crie uma branch para começar a alterar arquivos. Qualquer mudança gera um rascunho em uma árvore de revisões (Change IDs).

Entram os Bookmarks: O que o Git chama de "branch", o Jujutsu chama de bookmark.

Um bookmark no Jujutsu é apenas uma etiqueta móvel que você atribui a um commit específico quando deseja marcar um ponto relevante para enviar ao repositório remoto (como o GitHub) ou organizar o trabalho da equipe.

## 🌿 7. O Conceito de Branch (`Git Branches` vs `Jujutsu Bookmarks`)

No Git tradicional, Vormittag define uma *branch* como uma linha independente de desenvolvimento com histórico próprio de commits.

### 💡 A Mudança de Paradigma no Jujutsu

* **No Git:** Você é obrigado a criar e mudar para uma branch (`git checkout -b`) **antes** de começar o trabalho isolado.
* **No Jujutsu:** O desenvolvimento é orientado a **revisões anônimas em grafo**. Você simplesmente altera os arquivos no rascunho (`@`). As "branches" são chamadas de **`bookmarks`** e funcionam como etiquetas nomeadas que você adiciona para indicar pontos relevantes ou publicar no remoto.

---

### 🛠️ Mapeamento de Comandos Equivalentes

#### 1. Criar uma nova linha de desenvolvimento
* **Git:**
  ```powershell
  git branch minha-feature
```
Jujutsu:
```Powershell
jj bookmark create minha-feature
```

2. Alternar para uma linha existente
Git:
```Powershell
git checkout minha-feature
```
Jujutsu:
```Powershell
jj new minha-feature
```
3. Mover a etiqueta para o trabalho atual
Git:
(Acontece automaticamente ao criar um commit)

Jujutsu:
```Powershell
jj bookmark move minha-feature --to "@"
```

4. Listar todas as linhas/etiquetas do repositório
Git:
```Powershell
git branch
```
Jujutsu:
```Powershell
jj bookmark list
```
## 🔍 8. Comparando Versões (`git diff` vs `jj diff`)

No capítulo *Comparing Versions*, Vormittag explora o comando `git diff` para inspecionar minuciosamente as alterações de código feitas antes de consolidar uma versão.

### 💡 A Simplificação do Jujutsu

* **No Git:** É preciso alternar entre `git diff` (para arquivos não preparados) e `git diff --staged` (para arquivos adicionados no *index*), devido à existência da *Staging Area*.
* **No Jujutsu:** Como o rascunho (`@`) captura as alterações em tempo real, o comando `jj diff` exibe imediatamente todas as modificações da área de trabalho em relação ao commit pai, sem necessidade de *flags* intermediárias.

---

### 🛠️ Mapeamento de Comandos Equivalentes

#### 1. Inspecionar as alterações da área de trabalho
* **Git:**
  ```powershell
  git diff
  ```
Jujutsu:

```Powershell
jj diff
```
2. Inspecionar as alterações de um commit específico
Git:
```Powershell
git show <hash-do-commit>
```
Jujutsu:
```Powershell
jj diff -r <change-id>
```
3. Comparar dois pontos da árvore (ex: main com a revisão atual)
Git:
```Powershell
git diff main HEAD
```
Jujutsu:
```Powershell
jj diff --from main --to "@"
```
## 🔀 9. Alterações Parciais e a Ausência do Staging Area

No exercício do livro, Vormittag demonstra um caso comum no Git: realizar modificações (Letra E), adicioná-las ao Staging (`git add`), e em seguida fazer novas modificações (Letra F) sem adicioná-las.

### 1. No Git Tradicional
Ao rodar `git status`, o Git exibe duas instâncias das mesmas alterações:
* **Changes to be committed (staged):** A alteração da letra E.
* **Changes not staged for commit:** A alteração da letra F.

> **Complexidade do Git:** O desenvolvedor precisa inspecionar o código com `git diff` (para a letra F) e `git diff --staged` (para a letra E).

---

### 2. O Ganho Conceitual no Jujutsu

O Jujutsu **elimina completamente o Staging Area**. No modelo mental do `jj`, não há necessidade de rastrear o que está "preparado" versus "não preparado".

#### Como o Jujutsu resolve o mesmo problema de forma mais limpa?
Em vez de gerenciar estados intermediários na mesma pasta, você trabalha com **revisões empilhadas**:

1. **Adiciona a letra E** na revisão atual (`@`) e grava a intenção:
   ```powershell
   jj describe -m "feat: adiciona letra E aos arquivos HTML"

Abre uma nova revisão (jj new) para isolar a letra F:

```Powershell
jj new -m "feat: adiciona letra F aos arquivos HTML"
```

🎯 Vantagens do Jujutsu nesse cenário:
Histórico Limpo e Rastreável: Cada funcionalidade ganha sua própria revisão nativa sem misturar estados temporários na working copy.

Sem Comandos Intermediários: Você não precisa rodar git add, nem lidar com o acúmulo de mudanças "esquecidas" no index.

Refatoração Simples: Se quiser juntar as alterações da letra E e F em um único commit mais tarde, basta usar o comando jj squash.

## ⏪ 10. Desfazendo Alterações (`Git Undo` vs `Jujutsu Undo`)

Vormittag apresenta os três cenários clássicos para desfazer modificações no Git. A seguir, comparamos a complexidade do Git com a simplicidade do modelo do Jujutsu.

---

### 1. Desfazer alterações na Working Directory (Antes do Staging)
* **Cenário:** Você alterou arquivos na pasta, não gostou do resultado e quer voltar ao estado anterior.
* **Git:**
  ```powershell
  git restore <arquivo>
  ```
  # Ou o comando antigo: git checkout -- <arquivo>

Jujutsu:

```Powershell
jj restore <arquivo>
```
(Se quiser descartar TODAS as alterações não salvas da cópia de trabalho atual, basta usar jj restore sem argumentos).

2. Desfazer alterações após o Staging (Antes do Commit)
Cenário: Você rodou git add, mas desistiu de incluir aquele arquivo no commit.

Git:
```Powershell
git restore --staged <arquivo>
# Ou o comando antigo: git reset HEAD <arquivo>
```
Jujutsu:
Não se aplica. Como o Jujutsu não possui Staging Area, você não precisa de um comando para "remover da área de preparação". O arquivo simplesmente está ou não está modificado na revisão atual.

3. Desfazer Commits / Alterações Consolidadas
Cenário: O commit já foi gravado e você precisa voltar atrás.

Git:
```Powershell
# Para desfazer o último commit mantendo os arquivos intactos:
git reset --soft HEAD~1

# Para apagar o último commit E as alterações nos arquivos:
git reset --hard HEAD~1

# Para criar um novo commit que anula o anterior (útil para código já enviado ao servidor):
git revert <hash>
```

Jujutsu:
```Powershell
# Para descartar a revisão atual e criar um novo rascunho limpo:
jj abandon

# Para desfazer a ÚLTIMA AÇÃO executada no Jujutsu (qualquer uma!):
jj undo
```
🛡️ O Gran Poder do Jujutsu: jj undo e a Operação de Segurança
A maior vantagem do Jujutsu ao desfazer alterações reside em dois pilares:

jj undo Universal: O Jujutsu possui um "Ctrl+Z" verdadeiro para operações do sistema de controle de versão. Se você rodou um comando por engano (como alterar uma mensagem, mover um bookmark ou redefinir um commit), o jj undo restaura o estado exato em que o repositório estava antes do comando.

jj operation log (op log): Toda ação executada no jj gera um registro histórico de operações. Mesmo que você use jj abandon, nada é realmente perdido. É sempre possível navegar pelo histórico de operações e recuperar qualquer estado anterior.


## 🏷️ 11. Etiquetando Versões (`git tag` vs `jj bookmark`)

No Git tradicional, **Tags** são marcadores imutáveis para lançamentos (ex: `v1.0.0`).

### 💡 O Conceito no Jujutsu
O Jujutsu lê e importa tags do Git automaticamente. No ecossistema do `jj`, as marcas de desenvolvimento continuam sendo gerenciadas via **`bookmarks`**:

```powershell
# Cria o bookmark de versão no rascunho atual
jj bookmark create v1.0.0 -r "@"

# Envia a tag/bookmark para o GitHub
jj git push --bookmark v1.0.0
```

📁 12. Trabalhando com Arquivos (Mover, Deletar e Renomear)
No Git, mover ou renomear arquivos exige o uso de comandos específicos (git mv / git rm) para atualizar o index.

💡 Detecção Automática
O Jujutsu detecta alterações no sistema de arquivos em tempo real. Você pode renomear, mover ou deletar arquivos diretamente pelo PowerShell ou VS Code:

```PowerShell
# Renomeia ou deleta diretamente no sistema operacional
Rename-Item antigo.html novo.html
Remove-Item arquivo_obsoleto.html
# O Jujutsu rastreia a mudança no rascunho (@) automaticamente
jj status
```

🔀 13. Unindo Históricos e Resolução de Conflitos (Merge & Conflict Resolution)
Esta é uma das áreas onde o Jujutsu se destaca do Git tradicional.

1. Fusão de Código (Merge)
Em vez de fazer checkout para uma branch e executar um merge, o Jujutsu cria uma nova revisão combinando múltiplos pais:

```Powershell
jj new main minha-feature
```
2. Resolução de Conflitos (First-Class Conflicts)
No Git: Conflitos interrompem a operação e travam a pasta de trabalho até que tudo seja resolvido.

No Jujutsu: Conflitos são armazenados no histórico como estados válidos. Você pode gravar a revisão com conflito, alternar para outra tarefa e voltar para resolver mais tarde.

Como resolver no Jujutsu:
Abra o arquivo com marcas de conflito no VS Code.

Ajuste o texto para a versão final desejada e salve.

O Jujutsu detecta a solução automaticamente e limpa o estado de conflito:

```Powershell
jj status
```


