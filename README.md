<p align="center">
  <img src="icon.png" width="96" alt="Eureon Véu">
</p>

<h1 align="center">Eureon Véu</h1>

<p align="center">
  Parece uma IDE. Por baixo do véu, é um agente de IA trabalhando com você.
</p>

<p align="center">
  <a href="https://github.com/CoderlunEureon/eureonveu/releases/latest/download/EureonVeu-Setup.exe"><strong>⬇ Baixar para Windows</strong></a>
  ·
  <a href="https://github.com/CoderlunEureon/eureonveu/discussions">Sugestões e comentários</a>
  ·
  <a href="https://github.com/CoderlunEureon/eureonveu/releases">Novidades</a>
</p>

---

Abra o **Eureon Véu** e você vê o que espera de um editor: explorador, abas, terminal, Problemas, Executar e depurar, Git. Só que nenhum painel faz exatamente o que parece. Não existe janela de chat; a conversa com o agente está espalhada pelas peças que todo dev já conhece:

| O que parece | O que é |
|---|---|
| **Editor** | Escreva um comentário (`// valida o CPF`) e aperte **Tab**: o código se materializa logo abaixo. Tab aceita, Esc descarta, Alt+] traz outra versão. |
| **Ponto de parada** (a bolinha vermelha na margem, ou F9) | Um pedido preso àquela linha: "trata o erro de rede aqui". A cor acompanha o pedido. |
| **Problemas** | A fila de pedidos, com cara de erros e avisos: rodar, pausar, reordenar, responder perguntas, aprovar comandos e revisar mudanças. |
| **Call Stack** | O plano do agente, passo a passo, ao vivo. **F6** pausa de verdade antes da próxima ação; **F5** continua. |
| **Variáveis** | O que o agente está levando em conta: arquivos lidos, decisões, suposições. Fixe ou tire o que quiser. |
| **Terminal** | Comandos rodam normalmente; uma frase ("por que esse teste quebra?") vai para o agente. `?` força o agente, `!` força o shell. Comando falhou? **Entender o erro**. |
| **Explorador** | Arquivos que o agente quer criar aparecem como fantasmas até você aceitar. |
| **Git** | Cada pedido vira um conjunto de mudanças: revise por arquivo ou por trecho, desfaça o pedido inteiro e deixe o agente escrever a mensagem do commit. |
| **"Compilando…"** na barra de status | É o agente pensando. |
| **Minimapa** | Com o Mapa de autoria ligado, as linhas escritas pela IA ganham o tom da aurora. |

E duas piscadelas:

- **Modo Disfarce**: o código da IA aparece em velocidade de digitação humana, com pausas e erros corrigidos na hora.
- **Tecla do Chefe** (Ctrl+Shift+F12): esconde todo vestígio do agente. Aperte de novo e o véu sobe.

Nada é gravado sem você aceitar. Comandos pedem aprovação, e os destrutivos (`rm`, `git push`, `git reset --hard`…) sempre perguntam, até no modo piloto. Com vários pedidos em paralelo, cada um trabalha numa cópia isolada do projeto (git worktree).

## O motor

Escolha nas configurações (seção **Depuração**):

- **Chave da API da Anthropic**: fica criptografada pelo Windows e nunca sai do processo principal.
- **Claude Code**: usa o Claude Code já instalado e logado na sua máquina. As ferramentas dele ficam desligadas; ele só enxerga as do Véu, com as mesmas regras.

## Requisitos

Windows 10 ou 11, 64 bits.

## Instalação

Baixe o [instalador](https://github.com/CoderlunEureon/eureonveu/releases/latest/download/EureonVeu-Setup.exe) e execute. Na primeira vez o Windows pode mostrar **"O Windows protegeu o computador"**: clique em **Mais informações → Executar assim mesmo**. O aviso aparece porque o instalador ainda não tem assinatura digital paga; o app é o mesmo publicado aqui.

O Véu se atualiza sozinho: quando sai uma versão nova, ele baixa em segundo plano e avisa para reiniciar.

## Sugestões, dúvidas e problemas

Use as [Discussões](https://github.com/CoderlunEureon/eureonveu/discussions). Encontrou um erro? Abra uma [issue](https://github.com/CoderlunEureon/eureonveu/issues) dizendo o que fez, o que esperava e o que aconteceu.

---

Este repositório guarda as versões publicadas e a conversa com quem usa. O Eureon Véu é gratuito e desenvolvido pela [Coderlun](https://coderlun.com) · contato@coderlun.com
