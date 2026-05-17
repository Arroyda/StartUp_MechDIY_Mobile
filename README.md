# MechDIY Mobile

Aplicativo Android nativo que funciona como wrapper para a plataforma web MechDIY — uma solução de manutenção automotiva DIY (faça você mesmo).

## Sobre o Projeto

O MechDIY Mobile é um aplicativo híbrido que entrega a experiência nativa do Android enquanto renderiza a aplicação web hospedada em [mech-diy.netlify.app](https://mech-diy.netlify.app) via WebView. Isso permite que o time mantenha uma única base de código web e distribua o app na Google Play Store.

## Funcionalidades

- Carregamento da plataforma web MechDIY em tela cheia via WebView
- Suporte completo a JavaScript, DOM Storage e reprodução de mídia
- Navegação de volta integrada com o histórico do WebView
- Viewport responsivo compatível com o layout web
- Suporte ao Android 7.0 (API 24) ou superior

## Tech Stack

| Camada | Tecnologia | Versão |
|---|---|---|
| Linguagem | Kotlin | - |
| Min SDK | Android 7.0 (API 24) | - |
| Target SDK | Android 15 (API 36) | - |
| Build | Gradle KTS + AGP | 9.2.1 |
| UI | AndroidX + Material Design | 1.10.0 |
| Navegação | AndroidX Navigation Component | 2.6.0 |
| Renderização web | Android WebView | Nativo |
| View Binding | Habilitado | - |
| Testes | JUnit + Espresso | 4.13.2 / 3.5.1 |
| Hospedagem web | Netlify | - |

## Pré-requisitos

- Android Studio Hedgehog ou superior
- JDK 11
- Android SDK API 24+
- Conexão com a internet (o app requer acesso à web em tempo de execução)

## Como rodar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/StartUp_MechDIY_Mobile.git
   ```

2. Abra o projeto no Android Studio.

3. Sincronize o Gradle e aguarde o download das dependências.

4. Conecte um dispositivo ou inicie um emulador (API 24+).

5. Clique em **Run** ou execute:
   ```bash
   ./gradlew installDebug
   ```

## Estrutura do Projeto

```
app/
└── src/main/
    ├── java/com/example/mechdiy/
    │   └── MainActivity.kt          # Atividade principal com WebView
    ├── res/
    │   ├── layout/
    │   │   └── activity_main.xml    # Layout com WebView em tela cheia
    │   └── navigation/
    │       └── nav_graph.xml        # Grafo de navegação (Navigation Component)
    └── AndroidManifest.xml
```

## Configuração do WebView

A `MainActivity` configura o WebView com as seguintes opções:

- `javaScriptEnabled = true`
- `domStorageEnabled = true`
- `mediaPlaybackRequiresUserGesture = false`
- `useWideViewPort = true`
- URL carregada: `https://mech-diy.netlify.app`

## Permissões

| Permissão | Motivo |
|---|---|
| `INTERNET` | Necessária para carregar a aplicação web |

## Testes

```bash
# Testes unitários
./gradlew test

# Testes instrumentados (requer dispositivo/emulador)
./gradlew connectedAndroidTest
```

## Contribuindo

1. Crie uma branch a partir de `main`: `git checkout -b feature/minha-feature`
2. Faça suas alterações e commite: `git commit -m "feat: minha feature"`
3. Abra um Pull Request descrevendo as mudanças

## Licença

Distribuído sob a licença MIT. Consulte o arquivo `LICENSE` para mais detalhes.
