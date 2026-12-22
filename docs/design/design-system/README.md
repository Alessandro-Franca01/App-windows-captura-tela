A Ferramenta de Captura é um clone portátil da Ferramenta de Recorte do Windows: captura a tela (retângulo, forma livre, janela, tela inteira, rolagem automática e manual, GIF), anota a imagem, faz OCR, vive na bandeja e pode ser usada por programas de IA, sempre com permissão do usuário. É um único `.exe` em WinForms + GDI+ (.NET Framework 4), com aparência nativa do Windows. Este sistema nasceu como retrato do app antes do redesenho (PR #14). O redesenho já foi aplicado: para cores, ícones e controles atuais, a fonte é `src/Theme.cs`, `src/Icons.cs`, `src/AppRenderer.cs` e a seção "Camada visual" do `CLAUDE.md`. `tokens.json` e as telas em `assets/` continuam com o visual antigo.

## Fundamentos de conteúdo
- Escreva em português do Brasil, direto e curto, no imperativo para ações: "Salvar", "Copiar texto", "Permitir uma vez". Use sempre a grafia correta, com acentos.
- Chame o usuário de "você" e o programa de IA pelo nome do cliente, como em "Claude Code (IA) quer:". Sem emoji; o único símbolo decorativo do código é o "●" do botão "● Iniciar".
- Modos de captura têm sempre estes nomes: Retângulo, Forma livre, Janela, Tela inteira, Rolagem automática, Rolagem manual, Gravar GIF. Mostre o atalho (teclas 1 a 7 na seleção; F1 abre a Ajuda; Print Screen e Ctrl+Shift+S capturam).
- Um pedido de permissão diz o que a IA quer fazer e oferece quatro respostas: "Permitir uma vez", "Permitir sempre", "Negar", "Negar sempre". Sem resposta em 60 s, nega.

## Fundamentos visuais
- Temas: claro, escuro e "seguir o Windows" (`Theme.IsDark`).
- Cores vêm dos tokens de `Theme` (`Surface`, `SurfaceRaised`, `Ink`, `Muted`, `Success`, `Danger`, `Warning`, `AccentStrong`, `AccentText`, `BarBack`, `Hover`...). Os de texto têm contraste de pelo menos 4,5:1 nos dois temas.
- Estado nunca só por cor: use ícone e texto.
- Tipografia: Segoe UI. Diálogos usam medidas a 96 dpi e chamam `Theme.ScaleForDpi` e `Theme.Apply`.
- Alvos clicáveis com pelo menos 32 px; foco visível e navegação por teclado.

## Iconografia
Ícones vetoriais de traço em grade de 24, desenhados em GDI+ por `Icons.Draw` (`src/Icons.cs`). Sem fontes de ícones externas.

## Restrições de implementação
WinForms, GDI+ e um `.exe` sem bibliotecas. Desenho personalizado (owner-draw, renderer de ToolStrip) é possível; acrílico, animações complexas e sombras suaves em janelas filhas não são. Caixas do sistema (Salvar como, Escolher cor, Escolher pasta) não se redesenham. A janela principal precisa funcionar a partir de 700×400 px.

## Telas de referência
`assets/Screens/` traz as visões gerais de todas as telas atuais nos temas claro e escuro (escala de 125%, sobre uma área de trabalho fictícia). O prompt de redesenho completo está em `docs/design/PROMPT-CLAUDE-DESIGN.md` do repositório.

## Não sincronizado
Não há biblioteca de componentes (os controles são nativos do WinForms), então não há `bundle.js`, previews nem guidelines de componentes. Valores vindos de cores do sistema (`SystemColors`) foram gravados com o valor padrão do Windows 10/11. Variáveis ausentes: raios, sombras e bordas do tema claro, que o código não define. Fonte: `Alessandro-Franca01/App-windows-captura-tela`, PR #14 (`14b7bff`), sobre `main@101c050`.
