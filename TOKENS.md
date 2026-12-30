# Tokens: guia da aula 3

Os valores vêm das variáveis que a [Agenda Cultural](https://github.com/devpr1nce/agenda-cultural) já tinha no `:root`. Aqui eles ganharam camadas. Você não precisa dominar CSS para acompanhar: a parte 2 explica o que é usado.

| Arquivo | Para que serve |
| --- | --- |
| [`tokens/tokens.json`](tokens/tokens.json) | Os tokens no formato aberto DTCG 2025.10, que ferramentas leem |
| [`tokens/tokens.css`](tokens/tokens.css) | Os mesmos tokens em CSS, que o navegador lê |
| [`exemplo/index.html`](exemplo/index.html) | Um cartão que só usa tokens |

## 1. Veja funcionando

1. Baixe o repositório e abra `exemplo/index.html` no navegador.
2. Em `tokens/tokens.css`, troque `var(--color-ink-900)` por `var(--color-blue-600)` na linha `--color-action-primary`.
3. Salve e recarregue a página.

| Antes | Depois de mudar uma linha |
| --- | --- |
| ![Botão escuro](exemplo/antes.png) | ![Botão azul](exemplo/depois.png) |

O título continuou escuro, embora usasse o mesmo valor que o botão. Isso acontece porque `text` e `action` são papéis diferentes. Desfaça a troca quando terminar.

## 2. O CSS que você precisa hoje

**Uma regra tem alvo e declarações.** O ponto indica classe: `.botao` vale para todo elemento com `class="botao"`.

```css
.botao {
  color: white;   /* propriedade: valor; */
}
```

**Variável é uma constante com nome.** Pense no `static final` do Java. O nome começa com dois hifens e é lido com `var()`.

```css
:root { --color-white: #ffffff; }            /* declara */
.botao { color: var(--color-white); }        /* usa */
```

`:root` é a página inteira. O que é declarado ali chega a todos os elementos, porque variáveis são herdadas de pai para filho. ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties))

Uma diferença importante para o Java: um nome digitado errado **não gera erro**. O navegador ignora a declaração em silêncio. Se uma cor sumir, confira o nome primeiro.

**Espaço tem dentro e fora.** `padding` afasta o conteúdo da borda. `margin` afasta o elemento dos vizinhos. Com dois valores, o primeiro é em cima e embaixo, o segundo é nos lados.

```css
padding: var(--space-2) var(--space-4);   /* 8px em cima e embaixo, 16px nos lados */
```

**`border-radius`** arredonda os cantos.

## 3. Por que duas camadas

```
.botao  →  --color-action-primary  →  --color-ink-900  →  #17153b
usa        papel (semântico)          valor (primitivo)
```

| Decisão | Motivo |
| --- | --- |
| 10 primitivos, de 12 permitidos | Sobram duas vagas para as cores de erro e foco, nas próximas aulas |
| `surface` e `on-action` apontam para o mesmo branco | Hoje são iguais, mas no tema escuro vão se separar |
| `--tinta` virou `ink.900` e também `text` e `action.primary` | O nome antigo misturava o valor com três usos |
| Espaços 4, 8, 16 e 24 px | Substituem parte dos 24 valores do inventário. O número do nome vezes 4 dá os pixels |
| Espaço e raio sem camada semântica | A escala já basta. Mais camadas seriam só mais nomes |
| Sem tokens de texto | O `exemplo.css` ainda tem `24px` escrito à mão. Fica para quando houver uma escala de títulos |

## 4. Os dois lados

**Ganho:** trocar a cor da ação custa uma linha, e o `exemplo.css` não tem nenhuma cor escrita.

**Custo:** há dois arquivos para manter iguais. Se alguém mudar só um, eles divergem sem aviso. Com 15 tokens dá para conferir no olho. Acima disso, vale gerar o CSS com [Style Dictionary](https://styledictionary.com/) ou [Terrazzo](https://terrazzo.app/).

## 5. Agora você, em três passos pequenos

Faça um por vez e recarregue a página. Se quebrar, `git restore .` desfaz tudo o que não foi commitado.

1. **Trocar um valor:** mude `--radius-md` para `20px`. O que mudou, e o que não mudou?
2. **Trocar um token:** em `.botao`, use `--radius-md` no lugar de `--radius-sm`.
3. **Criar um token:** adicione `--space-8: 32px` e use no `padding` do `body`. Depois, crie o equivalente no `tokens.json`.

<details>
<summary>Conferir as respostas</summary>

1. Só o cartão ficou mais redondo. O botão usa `--radius-sm`.
2. `border-radius: var(--radius-md);`
3. No CSS, `--space-8: 32px;` no `:root` e `padding: var(--space-8);` no `body`. No JSON, dentro de `space`: `"8": { "$value": { "value": 32, "unit": "px" } }`, com vírgula depois do item anterior.

</details>
