# O prompt: o seu agente passa na portaria do Google?

Abra a IA que você usa (Claude, ChatGPT, Gemini), cole o texto abaixo inteiro e, logo embaixo, o código do agente ou o
fluxo exportado (no n8n e no Make, é o JSON do fluxo). No Claude Code, no Codex ou no Cursor, abra a pasta do projeto e
cole só o texto.

Ele só lê e aponta. Não muda nada, não manda e-mail e não pede senha. **Não cole senha, token nem chave junto com o
código**: se o fluxo exportado tiver alguma, apague antes de colar.

```
Confere se este agente de IA que mexe no Google Workspace (Gmail, Drive, Agenda, Docs, Sheets, Slides, Chat ou Tasks)
segue as regras novas do Google, que valem a partir de 1º de fevereiro de 2027. Só leia e aponte. Não altere nada, não
rode nada que envie e-mail ou mude dados, não peça nem repita senha, token ou chave.

As fontes oficiais (se você tiver acesso à internet, confira nelas antes de responder):
- Workspace AI Tools Addendum: https://workspace.google.com/terms/ai-tools
- Planos e cotas: https://developers.google.com/workspace/guides/quota-usage-tiers
- Servidor MCP do Gmail: https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server
- Workspace CLI (gwscli): https://developers.google.com/workspace/guides/workspace-cli

As regras, resumidas:
1. Ferramenta que é ou usa agente de IA ou modelo de IA tem que acessar os dados do Workspace por um servidor MCP do
   Google (por exemplo https://gmailmcp.googleapis.com/mcp/v1) ou pelo gwscli. Exceção: agente interno de uma empresa no
   Google Workspace, usado só por gente da mesma organização, sem acesso de fora. App comum, sem IA, segue na API.
2. Agente de IA de fora que chama a API REST direto (gmail.googleapis.com, www.googleapis.com/gmail, drive/v3,
   calendar/v3, ou bibliotecas e nós que usam essa API, como googleapis, google-api-python-client e o nó do Gmail em
   ferramentas de automação) fica preso no limite do plano grátis (Standard), mesmo num projeto do plano pago (Scaled).
3. O cliente OAuth do agente tem que estar marcado como "Use this client for an AI-powered agent".
4. Não pode guardar por mais de 30 dias o que é tirado do Workspace: embeddings, índices de memória, perfis de usuário,
   grafos da organização e conclusões.
5. Não pode guardar nada depois que a pessoa desconecta o agente ou tira o acesso dele.
6. Não pode usar os dados para treinar, ajustar, avaliar ou destilar modelo, nem para fazer um produto parecido com o do
   Google.
7. Não pode varrer a API além do que a tarefa pedida precisa.
8. Plano grátis: até 5.000 pedidos por dia, por projeto, por produto, nos servidores MCP (algumas ferramentas contam
   mais de um pedido). Acima disso, plano pago; nos servidores MCP do Gmail, da Agenda e do Drive ele cobra desde o
   primeiro pedido a partir de 1º de abril de 2027.

O que fazer:
A. Diga em uma frase o que o agente faz.
B. Responda cada pergunta com SIM, NÃO ou NÃO DÁ PRA SABER, e cite o arquivo e a linha (ou o nó do fluxo) que prova a
   resposta. Não chute: se o trecho não está no que eu mandei, a resposta é NÃO DÁ PRA SABER.
   1. Ele usa agente ou modelo de IA para decidir o que fazer com os dados do Workspace?
   2. É de uso interno de uma empresa no Google Workspace, sem ninguém de fora? (se não der pra saber, me pergunte)
   3. Ele chama a API REST do Google direto? Onde?
   4. Ele já usa um servidor MCP do Google ou o gwscli? Onde?
   5. O cliente OAuth está marcado como agente de IA? (isso fica no Google Cloud Console, em Google Auth Platform >
      Clients: me diga onde conferir)
   6. Ele guarda embeddings, memória ou perfil tirados do Workspace? Por quanto tempo? Tem algo que apaga com 30 dias?
   7. Apaga tudo quando a pessoa desconecta?
   8. Usa e-mail, arquivo ou evento para treinar, ajustar ou avaliar modelo?
   9. Quantos pedidos ele faz por dia, mais ou menos? Cabe em 5.000 por projeto?
C. Dê o veredito: PASSA NA PORTARIA, PRECISA MUDAR ATÉ 1º DE FEVEREIRO DE 2027 ou NÃO PRECISA (interno ou sem IA).
D. Se precisa mudar, liste os passos na ordem, curtos, cada um com o link oficial. Não escreva o código novo sem eu pedir.
E. Termine com o que você não conseguiu conferir.
```

Este prompt resume as páginas oficiais do Google como estavam em 5 de dezembro de 2026. Se as regras mudarem, valem as
páginas do Google.
