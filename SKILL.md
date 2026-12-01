---
name: roblox-ui-engineering
description: Cria, redesenha, refina, corrige e audita interfaces Roblox no Codex. Use para HUDs, inventários, menus, lojas e outras telas em Studio ou Luau quando importarem direção visual, legibilidade, layout adaptativo, interação ou fidelidade a uma referência.
metadata:
  version: "1.4.0"
---

# Roblox UI Engineering

Crie interfaces que pareçam pertencer ao jogo e funcionem nos seus dispositivos e entradas. Trate direção visual, comportamento e evidência como parte da mesma entrega.

## Escolha o fluxo pelo pedido

- **Criar ou redesenhar.** Identifique a ação principal, o que o jogador precisa perceber primeiro e quanto espaço do gameplay precisa ficar livre. Use a arte, o HUD existente e as referências escolhidas pelo usuário. Pergunte sobre direção visual apenas se faltar uma escolha que mude materialmente o resultado.
- **Polir ou corrigir.** Localize o componente e quem controla suas propriedades. Preserve eventos, foco, nomes, ordem, geometria e estilos fora do escopo. Reuse os componentes e serviços existentes. Confira o caso afetado e o comportamento vizinho com maior risco de regressão.
- **Criticar ou auditar.** Trabalhe em leitura quando o pedido for de análise. Localize e priorize os problemas, explique seu efeito para o jogador e indique uma forma de verificar o ajuste. Separe o que foi observado do que foi inferido.

## Para telas novas e redesigns

1. Escolha a `ScreenGui` pela função da camada. Use `AnchorPoint = (0.5, 0.5)` nos blocos visuais que animam pelo centro, mesmo quando um contêiner os posiciona junto à borda. Use [composição nativa](references/composicao-nativa.md) para escolher insets, constraints e escala. Monte a composição em **Offset no Device Simulator a 1920 × 1080** como referência visual, salvo resolução ou fluxo explícito do projeto. Confira o HUD sobre o jogo e finalize hierarquia, cor, tipografia, ícones e acabamento na referência. Para HUDs, defina antes da revisão quanto espaço o bloco pode ocupar em cada perfil e como a ação vai se distinguir do painel. Use [direção visual](references/direcao-visual.md) para acabamento estilizado e botões.
2. Registre os valores originais e a geometria útil já resolvida. Identifique quem controla cada eixo. Converta para **Scale** as propriedades dimensionais elegíveis segundo a base de cada propriedade. Depois compare Offset e Scale no mesmo tamanho. Preserve âncoras, contratos de layout e limites de leitura e toque. Converta a espessura dos `UIStroke` que acompanham a escala para `ScaledSize` e confira o modo gravado. Quando a direção visual pedir sombra, escolha `UIShadow` nativo. Antes de finalizar, audite também os raios de `UICorner` e o desfoque, deslocamento e expansão de `UIShadow` na árvore salva. Registre e justifique os valores fixos restantes no acabamento proporcional.
3. Confira os tamanhos-alvo e os estados que mudam a composição. Se o HUD ocupar demais a tela menor, compare o tamanho proporcional com a caixa resolvida e revise primeiro mínimos, dimensões fixas e área segura. Use mínimos técnicos baixos no contêiner e preserve leitura e toque por meio do arranjo. Use uma prévia dos arranjos em Edit com o mesmo cálculo da UI quando ela mudar só em runtime. Confira o arquivo final reaberto quando entregar um place. Verifique todos os textos visíveis, a ocupação relativa, a hierarquia e a leitura dos efeitos. Alterne perfis no mesmo arquivo e na mesma sessão do Studio. Corrija ocupação, legibilidade ou ação pouco reconhecível antes de concluir. Use [verificação no Studio](references/studio-verificacao.md) para medir o layout e reproduzir a prévia. Declare quando a prévia foi reaplicada manualmente.
4. **Nunca use emojis na UI criada**, incluindo rótulos e marcadores decorativos. Quando o usuário fornecer uma pasta de ícones, inspecione-a e prepare candidatos adequados antes de criar substitutos. Priorize imagens onde um ícone representa um objeto ou ação. Se o envio estiver pendente, prepare o PNG, aponte onde ele entra e use um rótulo funcional provisório. Para ícones representativos com assets adequados disponíveis, evite reconstruí-los com Frames.

## Referências sob demanda

- [Composição nativa](references/composicao-nativa.md) para presets de ScreenGui, âncoras, constraints, UIScale e CanvasGroup.
- [Direção visual](references/direcao-visual.md) para cor, tipografia, acabamento, fidelidade e crítica.
- [Engenharia de UI](references/engenharia-ui.md) para layout, comportamento, texto, interação e movimento.
- [Propriedades e conversão](references/propriedades-e-conversao.md) para o fluxo Offset → Scale e operações sobre geometria ou modificadores.
- [Assets e importação](references/assets-e-importacao.md) quando a tela precisar buscar, gerar, importar ou integrar imagens.
- [Edição e verificação no Studio](references/studio-verificacao.md) para organização, Script Sync, edição e evidência.

Quando a entrega for uma receita isolada ou o Studio estiver indisponível, forneça a hierarquia, os valores e o procedimento de prévia. Identifique as medidas calculadas e a validação de Studio que ficou pendente.

Antes de criar qualquer controlador, descubra onde o projeto guarda scripts de UI, como eles chegam ao cliente e quais módulos já existem. Em projetos com uma pasta em `StarterPlayerScripts`, siga essa convenção e encontre a tela em `PlayerGui`. Em Script Sync, edite pela fonte sincronizada. Use um único caminho de edição e respeite o escopo de Studio, Play e envio de assets.

Na entrega, informe o que foi inspecionado, o que foi visto em cada tamanho e quais interações foram executadas. Se uma checagem ficar pendente, identifique o cenário e o motivo.
