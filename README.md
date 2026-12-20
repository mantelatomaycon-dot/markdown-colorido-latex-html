# 🎨 Markdown Colorido com HTML e LaTeX Colorido

---

## 📋 Sobre Este Projeto

Este repositório demonstra como criar **README.md** visualmente rico no GitHub usando HTML inline suportado, **LaTeX colorido** (palavras, rótulos e símbolos pintados com MathJax) e formatação especial.

---

## ⚠️ Sobre a Sanitização de HTML no GitHub

O GitHub sanitiza (remove/ignora) muitos elementos HTML por segurança. Tags como `font`, atributos `style` (CSS inline) e `script` são **removidos**. Abaixo estão as tags e atributos **suportados**:

| Tag/Atributo | Suportado? | Observação |
|---|---|---|
| `h1`-`h6` com `align` | ✅ | Alinhamento de cabeçalhos |
| `p` com `align` | ✅ | Alinhamento de parágrafos |
| `strong` | ✅ | Negrito |
| `em` | ✅ | Itálico |
| `code` | ✅ | Código inline |
| `sub` | ✅ | Texto subscrito |
| `sup` | ✅ | Texto sobrescrito |
| `kbd` | ✅ | Teclas do teclado |
| `details` | ✅ | Conteúdo expansível |
| `summary` | ✅ | Rótulo para details |
| `br` | ✅ | Quebra de linha |
| `hr` | ✅ | Linha horizontal |
| `img` | ✅ | Apenas URLs de badges válidos |
| `font` | ❌ | REMOVIDO pelo GitHub |
| `style` (CSS) | ❌ | REMOVIDO pelo GitHub |
| `script` | ❌ | REMOVIDO por segurança |

---

## 🌈 Exemplos de Formatação HTML

### Título e Parágrafo Centralizado

```html
# Isso funciona no GitHub
```

### Subscrito e Sobrescrito

```html
H2O (subscrito) e E=mc2 (sobrescrito)
```

### Teclado

```html
Pressione as teclas para executar ações.
```

### Conteúdo Expansível

```html
Clique para expandir e ver mais conteúdo.
```

### Quebra de Linha e Separador

```html
Texto antes da quebra.
Texto depois da quebra.
```

---

## 🎨 Legenda de Cores com Emoji

| Emoji | Cor | Significado |
|---|---|---|
| 🔴 | Vermelho | Atenção / Aviso |
| 🟢 | Verde | Sucesso / OK |
| 🔵 | Azul | Informação |
| 🟡 | Amarelo | Alerta |
| ⚪ | Branco | Neutro |
| 🟣 | Roxo | Especial |

---

## 🎨 LaTeX Colorido: Texto, Rótulos e Símbolos

O GitHub renderiza LaTeX/MathJax em `$...$` (inline) e `$$...$$` (em bloco). Os comandos de cor permitem pintar **palavras, rótulos e símbolos** direto no README — o foco desta seção é **cor no texto**, e não uma coleção de equações.

> 💡 **Dica:** dentro de `$...$`, use `\text{...}` para preservar espaços e letras normais. Sem `\text{}`, o LaTeX ignora os espaços e exibe as letras em itálico (como variáveis).

> ⚠️ **Nota sobre cor:** o GitHub suporta apenas um **subconjunto** de LaTeX. Prefira `\color{...}{...}`; o comando `\textcolor{...}{...}` depende do renderer. Nunca use tags HTML com `style` para colorir: elas são removidas.

### Texto colorido inline

| Cor | Fonte | Resultado |
|---|---|---|
| Vermelho | `$\color{red}{\text{Texto vermelho}}$` | $\color{red}{\text{Texto vermelho}}$ |
| Azul | `$\color{blue}{\text{Texto azul}}$` | $\color{blue}{\text{Texto azul}}$ |
| Verde | `$\color{green}{\text{Texto verde}}$` | $\color{green}{\text{Texto verde}}$ |
| Laranja | `$\color{orange}{\text{Alerta}}$` | $\color{orange}{\text{Alerta}}$ |
| Roxo | `$\color{purple}{\text{Destaque}}$` | $\color{purple}{\text{Destaque}}$ |
| Cinza | `$\color{gray}{\text{Observação}}$` | $\color{gray}{\text{Observação}}$ |

### Várias cores em uma única expressão

$\color{red}{\text{Vermelho}},\ \color{green}{\text{verde}}\ \text{e}\ \color{blue}{\text{azul}}$

$\color{orange}{\text{Atenção:}}\ \color{gray}{\text{revise o conteúdo antes de publicar.}}$

### Símbolos e rótulos coloridos

$\color{green}{\text{✔}}\ \color{orange}{\text{⚠}}\ \color{red}{\text{✘}}$

*   $\color{red}{\text{[ERRO]}}$ — falha ao compilar
*   $\color{orange}{\text{[AVISO]}}$ — estilo fora do padrão
*   $\color{green}{\text{[OK]}}$ — teste aprovado
*   $\color{blue}{\text{[INFO]}}$ — versão 1.0.0

### Fonte LaTeX

```latex
% Cor simples em texto inline
$\color{red}{\text{Texto vermelho}}$
$\color{blue}{\text{Texto azul}}$
$\color{green}{\text{Texto verde}}$

% Várias cores em uma única expressão
$\color{red}{\text{Vermelho}},\ \color{green}{\text{verde}}\ \text{e}\ \color{blue}{\text{azul}}$

% Símbolos e rótulos coloridos
$\color{green}{\text{✔}}\ \color{orange}{\text{⚠}}\ \color{red}{\text{✘}}$
$\color{red}{\text{[ERRO]}}\ \color{green}{\text{[OK]}}$

% Bloco exibido com \textcolor e cores em hexadecimal
$$
\textcolor{#1a7f37}{\text{Status: aprovado}}
\qquad
\textcolor{#cf222e}{\text{Status: reprovado}}
$$

% Nome de cor e cor hexadecimal
$\color{#0969da}{\text{Azul do GitHub}}$
```

### ⚠️ Subconjunto suportado, sanitização e diferenças de plataforma

*   O GitHub usa um **subconjunto** do LaTeX (via MathJax). Comandos de cor como `\color{...}` e `\textcolor{...}` funcionam, mas pacotes inteiros do LaTeX **não** são carregados.
*   `\definecolor`, `\colorlet` e os recursos do pacote `xcolor` **não** funcionam. Use apenas nomes de cores padrão (`red`, `blue`, `green`, `orange`, `purple`, `gray`, `yellow`, ...) ou hexadecimal (`#0969da`).
*   HTML dentro de `$...$` é ignorado: não use spans com `style` para pintar texto. Prefira `\textcolor{...}{...}` ou `\color{...}{...}`.
*   Caracteres especiais do LaTeX dentro de `\text{...}` podem precisar de escape ou podem quebrar a renderização.
*   **Diferenças de plataforma:** github.com e o app móvel usam o mesmo renderizador, mas extensões de IDE, exportações para PDF e outros viewers podem ignorar a cor ou o próprio LaTeX.

---

## 🧪 Playground: Copie e Teste

Copie o código abaixo e cole em um arquivo `README.md` para testar a renderização:

```markdown
# 🎨 Teste de Markdown Colorido

## Formatação Básica

**Negrito** e *itálico* e `código inline`

## HTML Suportado no GitHub

Texto com destaque.

## Teclado

Pressione Ctrl+S para salvar.

## LaTeX Colorido

Inline: $\color{red}{\text{Texto vermelho}}$

Várias cores na mesma expressão:

$\color{red}{\text{Vermelho}}$, $\color{green}{\text{Verde}}$ e $\color{blue}{\text{Azul}}$
```

---

## 📝 Notas sobre Renderização por Plataforma

| Plataforma | HTML Básico | LaTeX/MathJax |
|---|---|---|
| **GitHub** | ✅ Sim | ✅ Sim |
| **GitLab** | ✅ Sim | ✅ Sim |
| **Bitbucket** | ⚠️ Parcial | ❌ Não |
| **VS Code Preview** | ✅ Sim | ⚠️ Extensão necessária |
| **Outros** | ❓ Variável | ❓ Variável |

---

## 🤝 Contribuição

Contribuições são bem-vindas! Sinta-se livre para:

1. Fazer um **fork** do projeto
2. Criar uma **branch** para sua feature (`git checkout -b minha-feature`)
3. Fazer o **commit** das mudanças (`git commit -m 'Adiciona nova feature'`)
4. Fazer o **push** (`git push origin minha-feature`)
5. Abrir um **Pull Request**

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

---

Feito com ❤️ e ☕
