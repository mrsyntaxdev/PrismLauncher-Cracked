<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="/program_info/org.prismlauncher.PrismLauncher.logo-darkmode.svg">
  <source media="(prefers-color-scheme: light)" srcset="/program_info/org.prismlauncher.PrismLauncher.logo.svg">
  <img alt="Prism Launcher" src="/program_info/org.prismlauncher.PrismLauncher.logo.svg" width="40%">
</picture>
</p>

<p align="center">
  <b>Prism Launcher Cracked</b> — fork modificado do <a href="https://github.com/PrismLauncher/PrismLauncher">Prism Launcher</a> que permite contas <i>offline</i> sem autenticação Microsoft.
</p>

> [!CAUTION]
> **NÃO use contas oficiais Microsoft/Mojang neste launcher.** Este fork desativa toda a verificação de autenticação. Usá-lo com contas originais pode violar os Termos de Serviço do Minecraft. Use **apenas** para jogo offline.

---

## Índice

- [Download](#download)
- [Como funciona](#como-funciona)
  - [1. `ownsMinecraft()` sempre retorna `true`](#1-ownsminecraft-sempre-retorna-true)
  - [2. `anyAccountIsValid()` sempre retorna `true`](#2-anyaccountisvalid-sempre-retorna-true)
  - [3. Fluxo de lançamento simplificado](#3-fluxo-de-lançamento-simplificado)
  - [4. Redirecionamento de APIs oficiais da Mojang](#4-redirecionamento-de-apis-oficiais-da-mojang)
  - [5. Criação de conta offline direta](#5-criação-de-conta-offline-direta)
- [Como usar — conta offline](#como-usar--conta-offline)
  - [Método A: Criar conta ao iniciar o jogo](#método-a-criar-conta-ao-iniciar-o-jogo)
  - [Método B: Criar conta pelo gerenciador de contas](#método-b-criar-conta-pelo-gerenciador-de-contas)
- [Como é gerado o UUID offline](#como-é-gerado-o-uuid-offline)
- [Avisos legais](#avisos-legais)

---

## Download

Obtenha a versão mais recente na [**Página de Releases**](https://github.com/Diegiwg/PrismLauncher-Cracked/releases).

---

## Como funciona

O fork aplica **5 modificações independentes** que trabalham em conjunto para eliminar a necessidade de autenticação Microsoft. Cada camada lida com um ponto diferente do fluxo de verificação.

### 1. `ownsMinecraft()` sempre retorna `true`

**Arquivo:** `launcher/minecraft/auth/MinecraftAccount.h:119`

No original, o método `ownsMinecraft()` verifica se a conta não é Offline **e** se o campo `minecraftEntitlement.ownsMinecraft` está ativo. No fork, ele simplesmente retorna `true`:

```cpp
// Original:
bool ownsMinecraft() const { return data.type != AccountType::Offline && data.minecraftEntitlement.ownsMinecraft; }

// Modificado:
bool ownsMinecraft() const { return true; }
```

**Efeito:** Qualquer conta (mesmo offline, sem licença real) é reportada como proprietária do Minecraft. Esta é a bypass mais crítica — permite que contas offline passem em qualquer verificação de direito de posse.

### 2. `anyAccountIsValid()` sempre retorna `true`

**Arquivo:** `launcher/minecraft/auth/AccountList.cpp:592–595`

O método `anyAccountIsValid()` percorre a lista de contas verificando se alguma possui Minecraft. Agora retorna `true` incondicionalmente:

```cpp
// Original:
bool AccountList::anyAccountIsValid() {
    for (auto account : m_accounts) {
        if (account->ownsMinecraft()) return true;
    }
    return false;
}

// Modificado:
bool AccountList::anyAccountIsValid() { return true; }
```

**Efeito:** O launcher nunca força o usuário a adicionar uma conta Microsoft válida. Isto afeta:
- A tela de boas-vindas inicial (`Application.cpp:1233`)
- O botão "Add Offline" no gerenciador de contas (`AccountListPage.cpp:143`)
- A verificação de download na página de versão da instância (`VersionPage.cpp:425`)

### 3. Fluxo de lançamento simplificado

**Arquivo:** `launcher/LaunchController.cpp:128–132`

O método `decideLaunchMode()` original continha ~90 linhas de lógica complexa que validava a conta, renovava tokens e decidia entre modo Normal, Demo ou Offline. Agora é substituído por:

```cpp
LaunchDecision LaunchController::decideLaunchMode() {
    m_actualLaunchMode = LaunchMode::Normal;
    return LaunchDecision::Continue;
}
```

**Efeito:** O jogo sempre inicia em modo Normal, ignorando completamente toda a validação de conta, renovação de tokens e verificação de estado.

### 4. Redirecionamento de APIs oficiais da Mojang

**Arquivo:** `launcher/minecraft/MinecraftInstance.cpp:479–483`

Ao iniciar o Minecraft, são passados argumentos Java que redirecionam todas as APIs de autenticação da Mojang para um domínio que não existe:

```cpp
args << "-Dminecraft.api.auth.host=https://nope.invalid";
args << "-Dminecraft.api.account.host=https://nope.invalid";
args << "-Dminecraft.api.session.host=https://nope.invalid";
args << "-Dminecraft.api.services.host=https://nope.invalid";
```

**Efeito:** O próprio jogo não consegue contactar `auth.mojang.com`, `api.mojang.com`, `session.minecraft.net` ou `api.minecraftservices.com`. Mesmo que tentasse fazer verificação online, as requisições falhariam. Isto mantém o Minecraft completamente isolado em modo offline.

| Propriedade | API Original | Redirecionado para |
|---|---|---|
| `minecraft.api.auth.host` | `https://auth.mojang.com` | `https://nope.invalid` |
| `minecraft.api.account.host` | `https://api.mojang.com` | `https://nope.invalid` |
| `minecraft.api.session.host` | `https://session.minecraft.net` | `https://nope.invalid` |
| `minecraft.api.services.host` | `https://api.minecraftservices.com` | `https://nope.invalid` |

### 5. Criação de conta offline direta

**Arquivo:** `launcher/LaunchController.cpp:95–109`

Quando não existe nenhuma conta no launcher e o usuário tenta iniciar o jogo, em vez de exigir uma conta Microsoft, o fork abre diretamente um diálogo para criar uma conta offline:

```cpp
if (accounts->count() == 0) {
    ChooseOfflineNameDialog dialog(
        tr("Nenhuma conta encontrada. Insira um nome de usuário para criar uma conta offline."),
        m_parentWidget);
    if (dialog.exec() == QDialog::Accepted) {
        MinecraftAccountPtr account = MinecraftAccount::createOffline(dialog.getUsername());
        account->login()->start();
        accounts->addAccount(account);
        accounts->setDefaultAccount(account);
    }
}
```

---

## Como usar — conta offline

Existem duas maneiras de criar e usar uma conta offline.

### Método A: Criar conta ao iniciar o jogo

1. Abra o Prism Launcher (Cracked).
2. Se não houver nenhuma conta, um diálogo aparecerá automaticamente: **"Nenhuma conta encontrada. Insira um nome de usuário para criar uma conta offline."**
3. Digite o nome de usuário desejado e clique em **OK**.
4. A conta será criada e definida como padrão automaticamente.
5. Crie ou selecione uma instância e clique em **Jogar**.

### Método B: Criar conta pelo gerenciador de contas

1. Abra o Prism Launcher (Cracked).
2. Clique no ícone de **engrenagem** (Configurações) no canto inferior esquerdo.
3. Vá até a aba **Contas** (Accounts).
4. Clique no botão **Add Offline** na barra de ferramentas.
5. Na janela que abrir, digite o nome de usuário desejado e clique em **OK**.
6. A conta aparecerá na lista. Selecione-a, clique em **Set Default** e feche as configurações.
7. Crie ou selecione uma instância e clique em **Jogar**.

> [!NOTE]
> O botão "Add Microsoft" ainda existe mas **não deve ser usado**. A autenticação Microsoft pode até funcionar tecnicamente (o fluxo OAuth não foi removido), mas usar contas reais neste launcher viola os Termos de Serviço da Mojang/Microsoft.

---

## Como é gerado o UUID offline

**Arquivo:** `launcher/minecraft/auth/MinecraftAccount.cpp:282–296`

Para garantir compatibilidade com o modo offline vanilla do Minecraft, o UUID é gerado deterministicamente a partir do nome de usuário usando o mesmo algoritmo do jogo oficial:

```
UUID = UUID.nameUUIDFromBytes("OfflinePlayer:" + username)
```

Isto significa que o mesmo nome de usuário sempre produzirá o mesmo UUID, exatamente como o Minecraft vanilla faz em modo offline.

---

## Avisos legais

- **Este fork é fornecido apenas para fins educacionais.**
- O uso de contas offline pode violar os Termos de Serviço do Minecraft.
- **Nunca use contas Microsoft/Mojang originais neste launcher.** O launcher não valida tokens adequadamente, e suas credenciais podem ficar expostas.
- Este projeto não é afiliado à Mojang Studios, Microsoft, ou ao projeto oficial Prism Launcher.

---

<p align="center">
  <sub>Fork de <a href="https://github.com/PrismLauncher/PrismLauncher">Prism Launcher</a> — <a href="https://github.com/Diegiwg/PrismLauncher-Cracked">PrismLauncher-Cracked</a></sub>
</p>
