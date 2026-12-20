# 🎨 Markdown Colorido com HTML e Equações LaTeX

---

## 📋 Sobre Este Projeto

Este repositório demonstra como criar **README.md** visualmente rico no GitHub usando HTML inline suportado, equações matemáticas LaTeX/MathJax e formatação especial.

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

## 📐 Equações LaTeX / MathJax

O GitHub suporta equações matemáticas usando delimitadores específicos:

- **Inline**: `$E = mc^2$` — equação dentro do texto
- **Display**: `$$ ... $$` — equação em bloco centralizado

> ⚠️ **Nota**: O suporte a LaTeX varia por plataforma. GitHub, GitLab e alguns editores suportam, mas outros podem não renderizar.

### Fórmula Quadrática

$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

### Identidade de Euler

$$e^{i\pi} + 1 = 0$$

### Somatório

$$\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$$

### Integral Definida

$$\int_{a}^{b} f(x) \, dx = F(b) - F(a)$$

### Equação Inline no Texto

A famosa equação $E = mc^2$ relaciona energia e massa.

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

## Equações

Inline: $E = mc^2$

Display:

$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

$$e^{i\pi} + 1 = 0$$

$$\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$$

$$\int_{a}^{b} f(x) \, dx = F(b) - F(a)$$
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
