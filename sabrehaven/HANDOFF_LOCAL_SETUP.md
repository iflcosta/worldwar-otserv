# Handoff: Colocar o Sabrehaven online e logável localmente

## Contexto (leia antes de fazer qualquer coisa)

Este repositório (`worldwar-otserv`) tem dois diretórios com propósitos diferentes:

- **`worldwar/`** — dump de um OTServ de 2007 (YurOTS/OTServ antigo), usado **só como referência de design**. Era um servidor de guerra (PvP-enforced, Thais, contas 1-7 = 7 mundos diferentes, personagens lendários fixos como Bubble, Mateusz Dragon Wielki, Eternal Oblivion). Não é pra rodar, é pra estudar mecânicas.
- **`sabrehaven/`** — a **base real de desenvolvimento**. É um fork do TheForgottenServer 1.2 (C++) combinado com Nostalrius 7.7, com suporte a clientVersion 7.8/7.92/8.0 e mapas globais completos pra cada versão. **Este é o servidor que precisa ficar online e logável.**

**Objetivo desta sessão**: fazer o `sabrehaven/` compilar, subir, e permitir login com um personagem de teste — sem nenhuma mudança de mecânica de jogo ainda (isso vem depois). É só "tirar do papel".

Não faça mudança de gameplay/mecânica de guerra nesta etapa. Só infraestrutura: build, banco, config, conexão de cliente.

---

## 1. O que compilar

O código-fonte C++ está em `sabrehaven/src/`, com dois sistemas de build:
- `sabrehaven/CMakeLists.txt` — build via CMake (Linux/macOS, recomendado)
- `sabrehaven/vc14/theforgottenserver.sln` — projeto Visual Studio 2015+ (Windows)

Use CMake se estiver em Linux/macOS. Se estiver no Windows, ou usa o `.sln` com Visual Studio, ou considera WSL2 + CMake (mais simples de reproduzir os passos abaixo).

### Dependências (nomes para Ubuntu/Debian — ajuste pro seu gerenciador de pacotes)

```bash
sudo apt update
sudo apt install -y build-essential cmake git \
    libboost-system-dev libboost-filesystem-dev libboost-iostreams-dev \
    default-libmysqlclient-dev \
    liblua5.1-0-dev \
    libpugixml-dev \
    libgmp-dev \
    libcrypto++-dev \
    libfmt-dev \
    zlib1g-dev \
    mysql-server
```

Se algum `find_package` do CMake falhar (`Crypto++`, `GMP`, `PugiXML`, `fmt`), o nome exato do pacote varia por distro — resolva um de cada vez, o CMake avisa qual está faltando.

### Build

```bash
cd sabrehaven
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

Isso deve gerar um executável `tfs` (ou `theforgottenserver`, confira o nome exato que o CMake produziu).

---

## 2. Banco de dados (MySQL)

O servidor é 100% MySQL, sem fallback pra XML.

```bash
sudo mysql -u root -e "CREATE DATABASE sabrehaven CHARACTER SET utf8;"
mysql -u root sabrehaven < sabrehaven.sql
```

Ajuste `sabrehaven/config.lua` pras credenciais reais do seu MySQL local:

```lua
mysqlHost = "127.0.0.1"
mysqlUser = "root"
mysqlPass = ""          -- coloque a senha real se tiver
mysqlDatabase = "sabrehaven"
mysqlPort = 3306
```

### Criar uma conta + personagem de teste

Não encontrei um account manager in-game nem AAC web configurado neste dump — o caminho mais rápido pra ter algo logável é inserir direto via SQL. `accounts.name` é numérico (estilo TFS clássico, login por número de conta):

```sql
INSERT INTO accounts (id, name, password, type, premdays, email, creation)
VALUES (1, 1, SHA1('1'), 1, 0, '', UNIX_TIMESTAMP());

INSERT INTO players (name, group_id, account_id, level, vocation, health, healthmax,
                      experience, looktype, maglevel, mana, manamax, town_id,
                      posx, posy, posz, cap, sex)
VALUES ('Testador', 1, 1, 8, 0, 150, 150, 0, 136, 0, 0, 0, 1, 0, 0, 0, 400, 1);
```

Notas:
- `password` — confirmado em `src/iologindata.cpp:72` que é `transformToSHA1(password)` puro, sem salt. `SHA1('1')` no INSERT acima já está correto pro login com senha `1`.
- `town_id = 1` com `posx/posy/posz = 0` deixa o TFS posicionar o personagem automaticamente no templo daquela cidade (comportamento padrão do engine) — não precisa adivinhar coordenadas do mapa.
- Confirme que `town_id = 1` existe no mapa (`data/world800/map.otbm`) — se o servidor recusar por causa disso, tente outro id pequeno (2, 3...) ou leia o log de boot, que costuma acusar erro se a cidade não existir.

---

## 3. Rodar o servidor

```bash
cd sabrehaven
./build/tfs        # ajuste o caminho/nome real do binário gerado
```

Confira no `config.lua`:
- `clientVersion = 800` (já está certo, mapeia pra `data/world800/map.otbm` automaticamente — a lógica em `src/game.cpp:188` monta o caminho como `data/world<clientVersion>/<mapName>.otbm`)
- `ip = "127.0.0.1"` — ok pra teste local
- `loginProtocolPort = 7171`, `gameProtocolPort = 7172` — portas padrão, confirme que nada mais no seu PC já usa essas portas

Se o boot falhar, o mais provável é: banco não conectando (credenciais/porta erradas), tabela faltando (schema não importado direito), ou dependência de build faltando silenciosamente linkada errado.

---

## 4. Conectar com o cliente

**Importante**: este servidor usa uma chave RSA customizada (`sabrehaven/key.pem`, `private_custom_rsa.pem`, `public_custom_rsa.pem`) — um cliente OT genérico/CipSoft **não vai autenticar**. Use um dos clientes já inclusos no repo, que já vêm com a chave pública correspondente:

- `sabrehaven/800OTClient/` — já tem um binário Linux pronto: `otclient_linux`
- `sabrehaven/SabrehavenOTClient/` — sem binário Linux pronto neste dump (só `init.lua`, `.apk`); pode precisar compilar o OTClient a partir do source se for usar este

Caminho mais rápido pra testar:

```bash
cd sabrehaven/800OTClient
chmod +x otclient_linux
./otclient_linux
```

Dentro do cliente, configure o servidor pra apontar pra `127.0.0.1` porta `7171`, e logue com conta `1` / senha `1` (ou o que você tiver inserido no SQL acima).

Se estiver no Windows/macOS sem binário pronto, será preciso compilar o OTClient a partir do source (repositório separado, verifique link no README do Sabrehaven) ou usar WSL2/uma VM Linux só pra rodar o client de teste.

---

## 5. Checklist de "pronto"

- [ ] `tfs` compila sem erro
- [ ] Banco `sabrehaven` criado e schema importado
- [ ] Servidor sobe sem crash, escutando em 7171/7172
- [ ] Conta de teste existe no banco
- [ ] Cliente conecta, tela de login aceita a conta
- [ ] Personagem aparece no mundo (posição válida, não cai num buraco/água por causa de town_id errado)

Quando isso tudo funcionar, pare — não comece a portar a mecânica de guerra ainda. Essa é a próxima etapa, feita depois que o "hello world" jogável estiver confirmado.

---

## Se travar em algo

Volte pra sessão remota (Claude Code on the web, mesmo repositório, branch `claude/otserv-war-research-7xw4ux`) e descreva o erro — ela tem o contexto completo da análise do `worldwar/` e da estrutura do `sabrehaven/` já feita, incluindo onde ficam os hooks de skull system, death handling, etc., pra quando a gente for portar as mecânicas de guerra.
