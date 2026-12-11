# Code Notebook AI

Code Notebook AI is a VS Code extension that explains selected code and suggests a better option using Google Gemini.

## Features

- Explain code, suggest an improvement, or do both.
- Use language-aware analysis profiles for JavaScript/TypeScript, Python, Java, C#, C/C++, Go, Rust, PHP, Ruby, Kotlin, and Swift. Other languages use a cautious generic profile.
- Review results in a VS Code panel beside the editor.
- Copy suggested code or choose **Replace selection** to apply it.
- Review a static data-flow diagram with AI-described data states at each step, and copy the explanation.
- Choose beginner, intermediate, or advanced explanations.
- Securely save a personal Gemini API key in VS Code SecretStorage, with environment variables available for development.
- Analyze only the selected code; Code Notebook AI does not read or upload the rest of your file.
- Optionally re-analyze selected code automatically after edits, with a short debounce.

## Requirements

- VS Code 1.85 or later
- Node.js 22 or later for development and packaging
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

## Install and use

1. Install dependencies: `npm install`.
2. Open this folder in VS Code and press `F5` to launch the Extension Development Host.
3. When Code Notebook AI starts for the first time, it asks for your Gemini API key. Create a key in [Google AI Studio](https://aistudio.google.com/app/apikey), paste it into the prompt, and Code Notebook AI saves it in VS Code's secure secret storage. The key is stored for your VS Code profile and works in your open projects. If you dismiss the prompt, open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and run **Code Notebook AI: Set Gemini API Key**. Run that command again any time you need to replace the key.
4. Select code and use the **Code Notebook AI** status bar action, press `Ctrl+Alt+M` (`Cmd+Option+M` on macOS), right-click and choose **Code Notebook AI: Explain and Improve Selection**, or run it from the Command Palette.
5. Review the explanation and suggestion. Choose **Replace selection** only when you want to apply it.
6. To enable automatic analysis after edits, run **Code Notebook AI: Toggle Live Analysis**. It is off by default; when enabled, only the selected code is sent to Gemini after you pause typing.
7. Run **Code Notebook AI: Set Learning Level** to tailor explanations to your experience.

The first request sends the selected text and its language identifier to Google's Gemini API. The key saved in VS Code SecretStorage is sent to Google for authentication. If no key has been saved, Code Notebook AI can use `CODEMENTOR_GEMINI_API_KEY` from the VS Code process environment or a local `.env` file for development. Do not select secrets or code you are not allowed to send to an external AI service.

For a shared key in a publicly distributed extension, use a backend proxy that holds the key server-side. Environment variables work for a centrally managed VS Code installation or development host, but users who control their own VS Code process can inspect its environment. Never put a private Gemini key in the extension source or package.

The flowchart and complexity values are Gemini estimates based on the selected code; Code Notebook AI does not execute code or produce a measured runtime trace.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `codementor.analysisMode` | `both` | `both`, `explain`, or `improve` |
| `codementor.geminiModel` | `gemini-4-hydrogen` | Gemini model ID used for analysis |
| `codementor.fallbackGeminiModel` | `gemini-3.6-flash` | Model tried after repeated temporary server errors; set to an empty string to disable |
| `codementor.liveAnalysis` | `false` | Automatically analyze selected code after edits; toggle with the Code Notebook AI command |
| `codementor.learningLevel` | `beginner` | Explanation depth: `beginner`, `intermediate`, or `advanced` |

To replace the key, run **Code Notebook AI: Set Gemini API Key** from the Command Palette. For development, Code Notebook AI also accepts `CODEMENTOR_GEMINI_API_KEY` from the VS Code process environment or a local `.env` file when no key has been saved in VS Code. If a model is retired or unavailable to your account, change `codementor.geminiModel` or `codementor.fallbackGeminiModel` in VS Code Settings.

If Gemini returns HTTP 429, Code Notebook AI now shows Google's error detail when available. Check the usage and rate limits for the Google AI Studio project that owns the key. Creating another key in the same project does not reset that project's quota; a different key only helps if it belongs to a project with available quota. If live analysis is enabled, turn it off while troubleshooting to avoid requests after edits.

## Build and package

```sh
npm run compile
npm run package
```

The package command creates a `.vsix` file. Install it in VS Code with **Extensions: Install from VSIX...** or `code --install-extension code-notebook-ai-0.0.1.vsix`.

## GitHub and Marketplace

The source code is hosted at [github.com/Kiran-0226/CodeMentor](https://github.com/Kiran-0226/CodeMentor). Download the current [Code Notebook AI VSIX](https://github.com/Kiran-0226/CodeMentor/raw/refs/heads/main/code-notebook-ai-0.0.1.vsix) to install it directly. To build a new version, run `npm run package`; upload the generated `.vsix` through the Visual Studio Marketplace publisher portal or commit it to the repository.

Publishing to the Visual Studio Marketplace requires a registered Marketplace publisher and an access token. The VSIX can also be installed locally without publishing.

## License

MIT
