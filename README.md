# CraqueView

Dashboard interativo de desempenho de jogadores de futebol, feito em um único arquivo HTML (HTML, CSS e JavaScript puros, sem bibliotecas).

![Tela principal do CraqueView](imagens/dashboard.png)

> **Os dados são fictícios.** Os nomes de jogadores e clubes são reais, mas os números não representam o desempenho de ninguém. As cobranças de pênalti são simuladas e o mapa de presença é estimado pela posição.

## O que dá para fazer

- **Ranking:** clicar em qualquer métrica da ficha ou do perfil reordena o ranking e mostra o novo primeiro colocado.
- **Filtros:** busca por texto, posição e clube, combináveis entre si.
- **Ficha do jogador:** histórico do valor de mercado, radar de desempenho e medidores de precisão.
- **Comparação:** dois jogadores lado a lado, com radares sobrepostos e o maior valor de cada métrica destacado.
- **Visual:** carta holográfica que reage ao cursor, campo e gol em 3D e cards translúcidos.

![Comparação entre dois jogadores](imagens/comparacao.png)

## Como abrir

Baixe o `index.html` e abra no navegador. Não precisa de servidor nem de instalação.

## Arquivos

| Caminho | Conteúdo |
|---|---|
| `index.html` | O dashboard completo, com os dados embutidos |
| `dados/` | Os dois CSVs de origem |
| `imagens/` | Capturas de tela deste README |
| `LICENSE` | Texto da GNU GPL versão 3 |
| `CREDITOS.md` | Autor, licença e origem de cada foto |

## Como foi feito

Projeto de estudo em análise de dados e visualização, feito a partir de um curso e desenvolvido com o auxílio do Claude Code.

## Licença e créditos

- Distribuído sob a [GNU GPL versão 3](LICENSE).
- O efeito da carta holográfica foi adaptado de [Pokémon Cards CSS](https://github.com/simeydotme/pokemon-cards-css), de Simon Goellner, também sob GPL-3.0.
- As fotos vêm do Wikimedia Commons, com licenças Creative Commons próprias, diferentes da GPL do código. Autor, licença e link de cada uma estão em [CREDITOS.md](CREDITOS.md). Quem não tem foto livre aparece com as iniciais.
- Não há brasões de clubes. O projeto não tem vínculo com clubes, atletas ou ligas.
