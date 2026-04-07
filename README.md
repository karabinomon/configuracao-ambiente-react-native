# Configuração do Ambiente — React Native on Windows 11

> **Atividade Interdisciplinar — Mobile & Front-End**
> Configure seu ambiente de desenvolvimento para criar aplicativos React Native com Android Studio.

---

## Pré-requisitos

Você já possui o **Android Studio** instalado e já desenvolveu um app Android. Ótimo! Isso significa que parte do ambiente já está pronta. Siga os passos abaixo para complementar a configuração necessária para o React Native.

---

## Dependências Necessárias

Você precisará instalar e configurar:

- Node.js
- JDK (Java Development Kit) 17
- Android SDK configurado na pasta `C:\src`
- Variáveis de ambiente

---

## Passo 1 — Instalar Node.js e JDK via winget

Abra o **Prompt de Comando como Administrador** (clique com o botão direito no Menu Iniciar → "Terminal (Admin)" ou "Prompt de Comando (Admin)") e execute os comandos abaixo:

### Instalar o Node.js (versão LTS)

```powershell
winget install OpenJS.NodeJS.LTS
```

> Verifique se a versão instalada é **22.11.0 ou superior**. Após a instalação, feche e abra um novo terminal e confirme com:
> ```powershell
> node --version
> ```

### Instalar o JDK 17 (Microsoft OpenJDK)

```powershell
winget install Microsoft.OpenJDK.17
```

> O React Native recomenda o **JDK 17**. Versões mais recentes podem causar incompatibilidades com o Gradle.

---

## Passo 2 — Configurar a localização da Android SDK

Como você já tem o Android Studio instalado, a SDK já foi baixada. Agora precisamos **movê-la ou redirecioná-la** para a pasta padrão que usaremos neste projeto: `C:\src`.

### 2.1 — Criar a pasta de destino

Abra o Prompt de Comando como Administrador e execute:

```powershell
mkdir C:\src
```

### 2.2 — Alterar o local da SDK no Android Studio

1. Abra o **Android Studio**.
2. Vá em **File → Settings** (ou `Ctrl + Alt + S`).
3. Navegue até **Languages & Frameworks → Android SDK**.
4. No campo **Android SDK Location**, altere o caminho para:
   ```
   C:\src\android
   ```
5. Clique em **Apply** e aguarde o Android Studio reorganizar os arquivos.

> **Atenção:** Se o Android Studio mover os arquivos automaticamente, ótimo. Se não, você pode copiar manualmente a pasta SDK do local antigo (geralmente `C:\Users\<seu_usuario>\AppData\Local\Android\Sdk`) para `C:\src\android`.

### 2.3 — Verificar o SDK instalado

Ainda dentro de **Android Studio → SDK Manager**, certifique-se de que os itens abaixo estão instalados:

**Aba "SDK Platforms"** — marque "Show Package Details" e verifique em `Android 15 (VanillaIceCream)`:

- [x] `Android SDK Platform 35`
- [x] `Intel x86 Atom_64 System Image` ou `Google APIs Intel x86 Atom System Image`

**Aba "SDK Tools"** — marque "Show Package Details" e verifique:

- [x] `Android SDK Build-Tools 36.0.0`
- [x] `Android SDK Command-line Tools (latest)`

Clique em **Apply** para instalar os itens que estiverem faltando.

---

## Passo 3 — Configurar as Variáveis de Ambiente

O React Native precisa que algumas variáveis de ambiente estejam definidas para compilar os apps.

### 3.1 — Criar a variável ANDROID_HOME

1. Abra o **Painel de Controle**.
2. Clique em **Contas de Usuário** → **Contas de Usuário** novamente.
3. Clique em **Alterar as variáveis de ambiente**.
4. Na seção de variáveis do usuário, clique em **Novo...** e preencha:
   - **Nome da variável:** `ANDROID_HOME`
   - **Valor da variável:** `C:\src\android`
5. Clique em **OK**.

### 3.2 — Adicionar o platform-tools ao PATH

1. Ainda na tela de variáveis de ambiente, selecione a variável **Path** (na seção do usuário).
2. Clique em **Editar**.
3. Clique em **Novo** e adicione o seguinte caminho:
   ```
   C:\src\android\platform-tools
   ```
4. Clique em **OK** em todas as janelas abertas.

### 3.3 — Verificar as variáveis

Abra um **novo** Prompt de Comando (feche o anterior para carregar as novas variáveis) e execute:

```powershell
echo %ANDROID_HOME%
```

O retorno esperado é:
```
C:\src\android
```

Para confirmar que o `platform-tools` está no PATH, execute:

```powershell
adb --version
```

Se aparecer a versão do ADB, está tudo certo! ✅

---

## Passo 4 — Verificar a instalação completa

Abra um novo terminal e verifique cada ferramenta:

```powershell
node --version
# Esperado: v22.x.x ou superior

java --version
# Esperado: openjdk 17.x.x

adb --version
# Esperado: Android Debug Bridge version x.x.x
```

---

## Próximos Passos

Com o ambiente configurado, você está pronto para criar seu primeiro projeto React Native!

- Para criar um novo projeto, consulte: [Get Started without a Framework](https://reactnative.dev/docs/getting-started-without-a-framework)
- Para integrar React Native em um app Android existente, consulte: [Integration with Existing Apps](https://reactnative.dev/docs/integration-with-existing-apps)
- Para aprender mais sobre React Native: [Introduction to React Native](https://reactnative.dev/docs/getting-started)

---

> 📌 **Referência oficial:** [https://reactnative.dev/docs/set-up-your-environment](https://reactnative.dev/docs/set-up-your-environment)
