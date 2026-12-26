# Inventário de interface: Agenda Cultural

Prática da aula 1. Base: [`devpr1nce/agenda-cultural`](https://github.com/devpr1nce/agenda-cultural), commit `3786611`, rodando no perfil `dev` em 1280 px de largura. Os valores foram lidos do `app.css` e conferidos no navegador.

## Conclusão

A interface já é coerente: 13 variáveis de design no `:root`, um único estilo de botão principal e fragmentos Thymeleaf reaproveitados. A divergência está em pontos específicos. Os três primeiros a resolver:

1. **Etiquetas:** `.selo` e `.status` são a mesma peça escrita duas vezes, e "Cancelado" tem duas aparências.
2. **Medidas:** há 24 valores diferentes de espaçamento e 14 tamanhos de texto, sem escala.
3. **Contraste:** o anel de foco azul sobre o cartaz laranja e a borda dos campos ficam abaixo de 3:1.

## Componentes

"Versões" conta aparências diferentes para a mesma função. Estados, como erro ou selecionado, não contam.

| Padrão | Print | Onde aparece | Versões | Decisão |
| --- | --- | --- | --- | --- |
| Botão principal | ![](prints/botao-primario.png) ![](prints/botao-pequeno.png) ![](prints/botao-buscar.png) | Agenda, login, cadastro, painel, topo | 3 alturas: 46, 37 e 58 px | **Unir** em dois tamanhos. O de 58 px não foi escolhido: o "Buscar" só esticou para acompanhar o campo |
| Ação secundária | ![](prints/salvar-voltar.png) | "Voltar" nos dois formulários | 1, com cara de link | **Manter**. É navegação, então link está certo |
| Ação em linha | ![](prints/acoes-tabela.png) | Tabelas do painel, "Sair" no topo | 2: normal e perigo | **Manter** o visual e aumentar a área de clique, hoje com 24 px de altura |
| Etiqueta | ![](prints/selo-categoria.png) ![](prints/selo-cancelado.png) ![](prints/status-rascunho.png) ![](prints/status-publicado.png) ![](prints/status-cancelado.png) | Capas (`.selo`) e tabelas (`.status`) | 5 cores em 2 classes | **Unir** numa classe só, com variantes. Fonte, peso, padding e raio já são idênticos |
| Campo | ![](prints/campo-form.png) ![](prints/campo-cartaz.png) ![](prints/campo-busca.png) | Formulários, filtros, busca | 3: borda de 1 px, de 2 px e busca maior | **Unir** a base e deixar "sobre o cartaz" como variante |
| Campo com erro | ![](prints/campo-invalido.png) | Cadastro e formulários do painel | 1 | **Manter**. Usa borda e texto, não depende só de cor |
| Chip de período | ![](prints/chips.png) | Agenda | 1 | **Manter** |
| Caixa de seleção | ![](prints/check.png) | Agenda e form. de evento | 1 | **Manter**, mas remover o `!important` de `label.check` |
| Alerta | ![](prints/alerta-sucesso.png) ![](prints/alerta-erro.png) | Login, agenda, detalhe, painel | 3: neutro, sucesso e erro | **Manter** |
| Cartão | ![](prints/card-evento.png) ![](prints/card-local.png) | Agenda e página do local; lista de locais | 2, com hovers diferentes | **Unir** a superfície (fundo, raio, hover). O conteúdo continua distinto |
| Estado vazio | ![](prints/vazio-bloco.png) ![](prints/vazio-linha.png) | Agenda; locais e painel | 2: bloco com título e linha solta | **Unir**. O bloco ajuda mais, porque sugere o próximo passo |
| Título de página | ![](prints/titulo-abertura.png) ![](prints/titulo-detalhe.png) ![](prints/titulo-pagina.png) | Todas as telas | 3 tamanhos de `h1` | **Manter** os três, com nomes: cartaz, destaque e página |
| Subtítulo | sem print | Cartões e "Próximos eventos" | 2 tamanhos de `h2` | **Manter** |
| Data em destaque | ![](prints/data.png) | Cartão de evento | 1 | **Manter** |
| Tabela | ![](prints/tabela-topo.png) | Painel | 1 | **Manter** |
| Paginação | ![](prints/paginacao.png) | Agenda | 1 | **Manter** |
| Topo e rodapé | ![](prints/topo.png) ![](prints/rodape.png) | Todas as telas | 1 | **Manter** |

## Cores

| Cor | Situação | Decisão |
| --- | --- | --- |
| `--tinta`, `--papel`, `--azul`, `--erro` e as demais do `:root` | Já têm nome | **Manter** |
| `#e4e6f0`, `#d3f3e7`, `#ffe1db` | Fundos neutro, de sucesso e de erro, cada um repetido em `.alerta` e `.status` | **Unir**: criar um nome para cada |
| `#fff` | Aparece 8 vezes fora do `:root`, embora `--papel` tenha o mesmo valor | **Unir**: criar "texto sobre fundo escuro", porque o papel é outro |
| `#2f4bff` | Repetido em `.cat-musica-ao-vivo`, igual a `--azul` | **Unir** |
| `#a9abc2`, `#ffb163`, `#cfcee6` | Borda de campo, hover do chip e texto do rodapé, sem nome | **Unir** ao `:root` |
| `#c22d1b`, `#ff7fb0`, `#d6248a`, `#007a57`, `#ff9a1f` | Identidade das categorias | **Manter** |

## Medidas

| Padrão | Versões | Decisão |
| --- | --- | --- |
| Raio | 3: 10 px (`--raio`), 6 px e 999 px | **Manter** os valores e nomear os dois que faltam |
| Tamanho de texto | 14, com vizinhos quase iguais: 0,85, 0,9 e 0,95rem; 1,55 e 1,6rem | **Unir** numa escala |
| Espaçamento | 24 valores em rem, de 0,15 a 4. Só entre 0,7 e 0,9 há cinco | **Unir** numa escala de 6 a 8 passos |

## Acessibilidade

| Par | Contraste | Mínimo | Resultado |
| --- | --- | --- | --- |
| Anel de foco `--azul` sobre `--laranja` | 2,58:1 | 3:1 | Reprova |
| Borda de campo `#a9abc2` sobre `--fundo` | 2,05:1 | 3:1 | Reprova: a borda é o que revela o campo |
| Texto suave sobre `--fundo` | 6,14:1 | 4,5:1 | Passa |
| Texto de erro sobre fundo de erro | 5,38:1 | 4,5:1 | Passa |
| Branco sobre a cor de Festa | 4,68:1 | 4,5:1 | Passa, com pouca folga |

Mínimos: WCAG 2.2, critérios [1.4.3](https://www.w3.org/wai/wcag22/understanding/contrast-minimum.html) e [1.4.11](https://w3.org/WAI/WCAG22/Understanding/non-text-contrast).

## Fora do visual, mas notado

- "Excluir" e "Cancelar" enviam o formulário direto, sem pedir confirmação no template.
- Na lista de locais, "Ativo" usa a classe `publicado` e "Desativado" usa `cancelado`. A classe diz um estado de evento, não o papel. É a mesma lição dos tokens semânticos.

## Vale criar um design system para este projeto?

**A favor**
1. Já existe repetição real para unir: etiquetas, campos, cartões e três fundos de cor copiados.
2. A base está pronta. As variáveis do `:root` viram tokens com pouco trabalho.

**Contra**
1. É um produto só, mantido por uma pessoa, e a interface já é coerente. O retorno em velocidade seria pequeno.
2. O foco do portfólio é back-end. Tempo gasto aqui sai do deploy e da revisão de segurança, que estão no roadmap.

**Veredito:** um sistema completo, não agora. Tokens e quatro ou cinco peças unificadas, sim. O `mini-ds` se justifica como estudo.
