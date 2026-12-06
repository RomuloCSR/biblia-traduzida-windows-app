# Bíblia Traduzida — Computador Windows

A Bíblia inteira, traduzida do inglês para o português do Brasil com palavras do dia a dia, no seu computador.

## [🪟 Baixar para Windows](https://github.com/RomuloCSR/biblia-traduzida-windows-app/releases/latest/download/BibliaTraduzida-Windows.zip)

**Grátis • Sem anúncios • Funciona sem internet • Não precisa instalar**

---

## Usar em 3 passos

1. Clique em **🪟 Baixar para Windows** acima. O arquivo `BibliaTraduzida-Windows.zip` é baixado.
2. Na pasta *Downloads*, clique com o botão direito no arquivo → **Extrair tudo...** → **Extrair**.
3. Abra a pasta `BibliaTraduzida` e dê **dois cliques** em **`BibliaTraduzida.exe`**.

Funciona no Windows 11 ou no Windows 10 atualizado.

### Se aparecer a tela azul "O Windows protegeu o computador"

O Windows mostra esse aviso para qualquer programa novo que não vem da Microsoft Store. É um aviso padrão, não quer dizer que o programa tenha problema.

Clique em **Mais informações** (logo abaixo do texto do aviso) e depois em **Executar assim mesmo**.

### Levar no pendrive

Copie a **pasta `BibliaTraduzida` inteira** para o pendrive. Em qualquer computador com Windows, abra a pasta e dê dois cliques em `BibliaTraduzida.exe`.

> Mantenha juntos, na mesma pasta: `BibliaTraduzida.exe`, `WebView2Loader.dll` e a pasta `ui`. Sem eles o programa não abre.

**Envie para quem precisa:** copie este link:

```
https://github.com/RomuloCSR/biblia-traduzida-windows-app/releases/latest/download/BibliaTraduzida-Windows.zip
```

---

## O que o programa faz

* Os 66 livros da Bíblia Traduzida, do inglês (WEB, domínio público) para o português do Brasil, com ajuda de IA.
* Clique no ícone da Bíblia (ou no título) no topo para voltar ao início, a lista dos livros.
* Antigo e Novo Testamento, livros, capítulos e versículos. Botões **Anterior** e **Próximo**, ou as setas do teclado.
* Letra maior ou menor (**A−** e **A+**, ou `Ctrl` `+` e `Ctrl` `−`).
* **Copiar** e **Enviar** o capítulo ou só os versículos marcados (clique no versículo para marcar). O texto é copiado para colar no WhatsApp.
* 4 cores (Padrão, Azul, Vinho, Verde) e modo claro ou escuro.
* Lembra o último capítulo lido.
* Grátis, sem anúncios, sem cadastro e sem coleta de dados. Funciona sem internet.

## É seguro?

Sim. O projeto é gratuito, sem fins lucrativos e de código aberto: tudo o que está dentro do programa está nesta página, para qualquer pessoa conferir. Ele só usa a internet se você clicar num link do **Sobre** (site ou GitHub), que abre no navegador.

Se o programa avisar que falta o **WebView2**: ele já vem no Windows 10 e 11 atualizados. Se faltar, baixe grátis no site da Microsoft: [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).

## Links

* Site do projeto: [biblialivre.app.br/biblia-traduzida](https://www.biblialivre.app.br/biblia-traduzida/)
* Bíblia Traduzida para celular Android: [biblia-traduzida-celular-android-apk](https://github.com/RomuloCSR/biblia-traduzida-celular-android-apk)
* Bíblia Traduzida para computador Linux: [biblia-traduzida-aplicativo-linux](https://github.com/RomuloCSR/biblia-traduzida-aplicativo-linux)
* Versões anteriores: aba [Releases](https://github.com/RomuloCSR/biblia-traduzida-windows-app/releases)

Achou um erro? Avise somente pelo GitHub, na aba **Issues**.
Doação espontânea para a obra via PIX: `21980934118`

---

## Para o desenvolvedor

Tudo o que o programa precisa está neste repositório. Nada lê pastas de fora.

| Pasta / arquivo | O que é |
|---|---|
| `ui/` | A tela (HTML, CSS e JavaScript). `ui/dados/biblia.js` é gerado, não edite à mão |
| `texto/json/` | Os 66 livros (fonte do `biblia.js`) |
| `windows/src/app.cpp` | Janela do Windows com WebView2 |
| `windows/kit/` | Arquivos do Microsoft WebView2 SDK (`WebView2.h` e `WebView2Loader.dll`) |
| `windows/compilar.ps1` / `empacotar.ps1` | Geram o `BibliaTraduzida.exe` e o zip |
| `windows/capturar-janela.ps1` | Abre o programa e tira o print da janela (para os testes) |
| `ferramentas/gerar_dados.py` / `conferir_dados.py` | Gera e confere o `biblia.js` com os 66 JSON |
| `ferramentas/gerar-icones.ps1` | `windows/src/biblia.ico` a partir de `ui/imagens/icone.png` |
| `ferramentas/testes.ps1` | Capturas, teste do Copiar e do "lembrar", programa de verdade, palavras proibidas |

Montar e conferir (PowerShell, na pasta deste repositório; precisa do GCC / MinGW-w64 e do WSL com Python 3):

```
wsl -e sh -c "python3 -B ferramentas/gerar_dados.py && python3 -B ferramentas/conferir_dados.py"
powershell -ExecutionPolicy Bypass -File windows\compilar.ps1
powershell -ExecutionPolicy Bypass -File windows\empacotar.ps1
powershell -ExecutionPolicy Bypass -File ferramentas\testes.ps1
```

O conferidor tem que dizer `RESULTADO: OK, iguais`. O zip sai em `release-1.1\BibliaTraduzida-Windows.zip` (fora do git).
O programa guarda o último capítulo em `%LOCALAPPDATA%\BibliaTraduzida`. Versão 1.1.

Licença: [CC0 1.0](LICENSE) (domínio público).
