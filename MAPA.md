# Mapa de componentes: tela da agenda

Prática da aula 2. Tela escolhida: `/eventos` da [Agenda Cultural](https://github.com/devpr1nce/agenda-cultural), porque é a que reúne mais peças do [inventário](INVENTARIO.md). Níveis conforme [Atomic Design, cap. 2](https://atomicdesign.bradfrost.com/chapter-2/).

## Conclusão

- A tela tem 4 organismos, 10 moléculas e 10 átomos.
- **Cinco átomos aparecem em duas ou mais moléculas:** Título, Texto, Link, Campo e Imagem. Contando as outras telas, o Botão e a Seleção também.
- O pior conteúdo quebrou três coisas, e todas se corrigem na **Capa** ou no **Cartão**, não na página.

## Árvore

Sublinhado = aparece em mais de um lugar, nesta ou em outras telas. São os primeiros candidatos ao `mini-ds`.

- **Página:** Agenda, com 20 eventos reais
  - **Template:** topo, abertura, resultados, rodapé
    - **Organismo:** <u>Topo</u> (`.topo`)
      - Molécula: <u>Marca</u> (`.marca`) → <u>Imagem</u>, <u>Texto</u>
      - Átomos soltos: <u>Link</u> (3), <u>Botão</u> pequeno
    - **Organismo:** Cartaz de filtros (`.cartaz`)
      - Átomos soltos: <u>Título</u>, <u>Imagem</u>
      - Molécula: Busca (`.busca`) → <u>Campo</u>, <u>Botão</u>
      - Molécula: Grupo de chips (`.periodos`) → Chip (4)
      - Molécula: Refino (`.refinar`) → <u>Seleção</u> (2), <u>Campo</u>, <u>Caixa de seleção</u>
    - Molécula: Resumo (`.resultado`) → <u>Texto</u>, <u>Link</u> "Limpar filtros"
    - **Organismo:** <u>Grade de eventos</u> (`.grade`)
      - Organismo: <u>Cartão de evento</u> (`.card`) → <u>Título</u>, <u>Texto</u>
        - Molécula: <u>Capa</u> (`.capa`) → <u>Imagem</u>, <u>Etiqueta</u>
        - Molécula: <u>Data</u> (`.data`) → <u>Texto</u>
    - Molécula: <u>Estado vazio</u> (`div.vazio`), no lugar da grade → <u>Título</u>, <u>Texto</u>, <u>Link</u>
    - Molécula: Paginação (`.paginacao`) → <u>Texto</u>, <u>Link</u>
    - **Organismo:** <u>Rodapé</u> (`.rodape`)
      - Átomos soltos: <u>Texto</u> (2)

## Onde cada átomo se repete

| Átomo | Moléculas desta tela | Outras telas |
| --- | --- | --- |
| Título | Cartão, Estado vazio | Todas |
| Texto | Marca, Resumo, Cartão, Data, Estado vazio, Paginação | Todas |
| Link | Resumo, Estado vazio, Paginação | Todas, pelo Topo |
| Campo | Busca, Refino | Login, cadastro, formulários do painel |
| Imagem | Marca, Capa | Detalhe do evento |
| Botão | Busca | Ações dos formulários, painel |
| Seleção | Refino | Locais, formulários do painel |
| Caixa de seleção | Refino | Formulário de evento |
| Etiqueta | Capa | Detalhe do evento; como `.status`, nas tabelas |
| Chip | Grupo de chips | Nenhuma |

## Os níveis na tela

Quatro cartões bastam para o desenho. A página real mostra 12 por vez.

**Organismos**

![Organismos contornados](mapa/nivel-organismos.png)

**Moléculas**

![Moléculas contornadas](mapa/nivel-moleculas.png)

**Átomos**

![Átomos contornados](mapa/nivel-atomos.png)

**Template:** a estrutura sem o conteúdo

![Template em cinza](mapa/template.png)

## Teste com o pior conteúdo

Três eventos inventados num banco local, mais buscas extremas, em 1280 px e 360 px.

![Cartões com conteúdo extremo](mapa/pior-conteudo.png)

| Situação | O que aconteceu | Onde corrigir |
| --- | --- | --- |
| Categoria "Gastronomia" sem imagem | **Quebra:** em 1280 px, a palavra é cortada na borda da capa | Capa: reduzir a fonte conforme a largura |
| Endereço de imagem que não existe | **Quebra:** aparece o ícone de imagem quebrada | Capa: usar o cartaz de categoria como reserva |
| Título de 150 caracteres e local de 114 | **Quebra:** o cartão foi de 395 para 755 px e esticou toda a linha | Cartão: limitar o título a 3 linhas e o local a 2 |
| Filtros em 360 px | **Incômodo:** "Todas as categorias" aparece cortado | Refino: uma coluna em telas estreitas |
| Nome de usuário com 64 caracteres em 360 px | **Incômodo:** o topo chega a 212 px de altura | Topo: abreviar o nome |
| Palavra única de 62 letras | Resiste: quebra em linhas, graças ao `overflow-wrap` | Nada |
| Preço de R$ 99.999.999,99 | Resiste: passa para outra linha | Nada |
| Lista vazia | Resiste: explica e oferece saída ([print](mapa/lista-vazia-celular.png)) | Nada |
| Evento pago sem preço | Mostra "R$ null", mas só gravando direto no banco. `Evento.java` já barra pela aplicação | Opcional: tratar no Cartão |

Nenhum caso criou rolagem horizontal na página.

## Decisões que podem ser discutidas

- **Cartão é molécula ou organismo?** Ele contém Capa e Data, o que o empurra para organismo. Deixei como molécula porque tem uma função só: levar ao evento. O organismo é a Grade, que o repete.
- **Etiqueta** é um átomo só, embora o CSS tenha `.selo` e `.status`. O inventário já pedia para unir.
- **Pastas:** nomear pela função (`botao/`, `cartao-evento/`), não pelo nível. Os níveis servem para pensar.

## Os dois lados deste mapa

**Ganho:** ficou claro por onde começar. Botão, Campo, Etiqueta e Título cobrem a maior parte das telas.

**Custo:** o mapa envelhece. Se a tela mudar e ninguém o atualizar, ele passa a enganar. Vale revisá-lo a cada versão do `mini-ds`, não a cada commit.
