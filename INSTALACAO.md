# Como rodar o Insight Sales (Paperclip) na sua máquina

Este repositório é uma versão própria do [Paperclip](https://github.com/paperclipai/paperclip).
Este guia mostra o que instalar e como rodar essa versão no seu computador, e
depois como receber as versões novas.

Leva uns 30 minutos na primeira vez. Quase todo esse tempo é download e compilação.

---

## 1. O que você precisa

| Item | Versão | Para que serve |
| --- | --- | --- |
| **Linux ou macOS** | No Windows: Ubuntu 24.04 pelo WSL 2 (veja o passo 2) | O Paperclip não roda direto no Windows |
| **Git** | qualquer versão recente | Baixar e atualizar o código |
| **Node.js** | **24.11 ou maior** | Rodar o servidor e a interface |
| **pnpm** | **9.15.4** | Instalar as dependências |
| **Rust** | 1.97.1 (o projeto instala sozinho) | Compilar o executor dos agentes |
| **Ferramentas de compilação** | `build-essential`, `pkg-config`, `python3` | Usadas pelo Rust e pelo servidor |
| **Claude Code** | versão nativa do Linux/macOS | Conectar os agentes à sua assinatura do Claude |
| **Conta no GitHub** | com acesso a este repositório | Clonar o código |

Espaço em disco: reserve pelo menos **10 GB**.

---

## 2. Só no Windows: instalar o Ubuntu (WSL)

Abra o **PowerShell como administrador** e rode:

```powershell
wsl --install -d Ubuntu-24.04
```

Reinicie o computador se ele pedir. Depois abra o app **Ubuntu** no menu Iniciar
e crie seu usuário e senha do Linux.

> **Importante:** daqui em diante, **todos os comandos são digitados no terminal
> do Ubuntu**, não no PowerShell. O código também fica dentro do Ubuntu, na sua
> pasta pessoal (`~`), e não em `C:\`.

No macOS ou no Linux, pule este passo.

---

## 3. Instalar as ferramentas

### Ubuntu (incluindo o WSL)

```bash
# Ferramentas básicas
sudo apt update
sudo apt install -y git curl build-essential pkg-config python3

# Node.js 24 (pelo nvm)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 24
nvm alias default 24

# pnpm, na versão que o projeto usa
corepack enable
corepack prepare pnpm@9.15.4 --activate

# Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source ~/.cargo/env

# Claude Code (versão nativa)
curl -fsSL https://claude.ai/install.sh | bash
```

Feche e abra o terminal de novo. Depois confira as versões:

```bash
node -v      # v24.x
pnpm -v      # 9.15.4
cargo -V     # cargo 1.x
claude -v    # x.y.z (Claude Code)
which claude # tem que ser um caminho como /home/<você>/.local/bin/claude
```

> **No WSL, confira o `which claude`.** Se ele mostrar um caminho começando com
> `/mnt/c/...`, o Ubuntu está usando o Claude do Windows, e a conexão com o Claude
> vai travar em "Preparing browser sign-in…". Nesse caso, rode
> `source ~/.profile` (ou abra um terminal novo) e confira de novo.

### macOS

```bash
xcode-select --install
brew install git node@24 pnpm rustup python3
rustup-init -y
curl -fsSL https://claude.ai/install.sh | bash
```

---

## 4. Baixar o código

```bash
cd ~
git clone -b main https://github.com/BezerraThi/Insight_Sales_advocacia-.git
cd Insight_Sales_advocacia-
```

**Branches:**
- **`main`**: a versão estável. **Use esta.**
- **`staging`**: onde as mudanças são feitas e testadas antes de ir para a `main`. Use só se for desenvolver.

---

## 5. Instalar as dependências

```bash
pnpm install
```

---

## 6. Criar a chave de login (só na primeira vez)

O Paperclip roda com login e senha e precisa de uma chave secreta para assinar as
sessões. Crie essa chave uma vez:

```bash
mkdir -p ~/.paperclip/instances/default
umask 077
echo "BETTER_AUTH_SECRET=$(openssl rand -hex 32)" >> ~/.paperclip/instances/default/.env
```

> Esse arquivo fica fora do repositório e nunca vai para o GitHub. Não compartilhe
> o conteúdo dele.

---

## 7. Rodar

```bash
pnpm dev --bind custom --bind-host 127.0.0.1
```

Na primeira vez, o comando compila o executor em Rust e prepara o banco de dados,
o que leva alguns minutos. Ele está pronto quando aparecer a tabela com
`Deploy`, `Bind` e `Auth`.

Abra no navegador: **http://localhost:3100**

Para parar: `Ctrl+C` no terminal. Se o terminal foi fechado, rode `pnpm dev:stop`.

> **Por que `--bind custom --bind-host 127.0.0.1`?** O `pnpm dev` puro roda sem
> login e só libera o acesso para programas da própria máquina Linux. No WSL, o
> navegador está no Windows, então o acesso é bloqueado com
> "Board access required". Com esses parâmetros, o Paperclip pede login e
> continua acessível só no seu computador.

---

## 8. Primeiro acesso

1. Abra http://localhost:3100 e clique em **criar conta**.
2. Vai aparecer **"No organization access"**. Isso é esperado.
3. Volte ao terminal e procure a mensagem **`BOARD CLAIM REQUIRED`**. Logo abaixo
   dela tem um link como
   `http://127.0.0.1:3100/board-claim/...?code=...`.
4. Com a sua conta logada, abra esse link no navegador. Sua conta vira dona da
   instalação.
5. Siga o assistente: crie a empresa e, em **Connect a model**, escolha
   **Claude** e entre com a sua conta da Anthropic.

> O link de reivindicação só funciona uma vez. Se ele não aparecer mais, rode
> `grep -A2 "BOARD CLAIM" ~/dev.log` se você estiver salvando o log, ou
> reinicie o `pnpm dev`.

---

## 9. Atualizar para uma versão nova

Quando uma versão nova for publicada na `main`:

```bash
cd ~/Insight_Sales_advocacia-
pnpm dev:stop
git pull
pnpm install
pnpm dev --bind custom --bind-host 127.0.0.1
```

O banco de dados é atualizado (migrado) sozinho ao iniciar. Seus agentes, empresas
e testes continuam salvos.

---

## 10. Onde ficam os seus dados

Tudo o que você cria (empresas, agentes, tarefas, testes, segredos) fica **na
sua máquina**, em:

```
~/.paperclip/instances/default/
```

Essa pasta **não** vai para o GitHub. Cada pessoa que clona o repositório começa
com um Paperclip vazio.

### Levar os seus dados para outra máquina

1. Na máquina de origem, pare o servidor **e o banco de dados**, e gere um pacote:
   ```bash
   cd ~/Insight_Sales_advocacia-
   pnpm dev:stop

   # O pnpm dev:stop não desliga o banco embutido (Postgres). Desligue-o de
   # forma limpa, senão o pacote pode sair com o banco inconsistente:
   PG_BIN=$(ls -d node_modules/.pnpm/@embedded-postgres+*/node_modules/@embedded-postgres/*/native/bin | head -1)
   "$PG_BIN/pg_ctl" -D ~/.paperclip/instances/default/db stop -m fast -w || true
   # "server stopped" ou "Is server running?" significam que o banco já está desligado.

   tar czf ~/paperclip-instance.tar.gz -C ~ .paperclip
   chmod 600 ~/paperclip-instance.tar.gz
   sha256sum ~/paperclip-instance.tar.gz   # anote, para conferir na outra máquina
   ```
2. Copie o `paperclip-instance.tar.gz` para a outra máquina por um meio privado
   (pendrive, Drive pessoal, `scp`).
   ⚠️ **Esse arquivo contém segredos e a chave que os descriptografa. Trate como
   uma senha.**
3. Na outra máquina, siga os passos 1 a 5 deste guia, **pule o passo 6** (a chave
   já vem no pacote) e extraia:
   ```bash
   sha256sum paperclip-instance.tar.gz   # tem que bater com o valor anotado
   tar xzf paperclip-instance.tar.gz -C ~
   ```
4. Use **a mesma versão do código** nas duas máquinas (a mesma branch e o mesmo
   commit) e rode o passo 7.
5. Pode ser preciso conectar o Claude de novo, porque o login da sua assinatura é
   salvo em cada máquina.

> Não use as duas máquinas ao mesmo tempo: elas viram duas cópias separadas que
> não se sincronizam.

---

## Problemas comuns

| Sintoma | Causa e solução |
| --- | --- |
| `cargo: command not found` | O Rust não foi instalado ou o terminal não foi reaberto. Rode `source ~/.cargo/env`. |
| `BETTER_AUTH_SECRET ... must be set` | Faltou o passo 6, ou o arquivo foi criado fora de `~/.paperclip/instances/default/.env`. |
| "Board access required" | O `pnpm dev` foi iniciado sem `--bind custom --bind-host 127.0.0.1`. |
| "No organization access" depois de criar a conta | Falta abrir o link de reivindicação do passo 8. |
| Fica parado em "Preparing browser sign-in…" | No WSL, o Ubuntu está usando o Claude do Windows. Veja o aviso no passo 3. |
| Porta 3100 em uso | Já tem um Paperclip rodando. Rode `pnpm dev:stop`. |
| `node: ... unsupported engine` | O Node está abaixo da 24.11. Rode `nvm install 24 && nvm use 24`. |

Para detalhes técnicos de desenvolvimento, veja [doc/DEVELOPING.md](doc/DEVELOPING.md)
(em inglês).
