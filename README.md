# portaria

**A partir de 1º de fevereiro de 2027, agente de IA só entra no Gmail, no Drive e na Agenda pela porta do Google.**

Aqui tem o resumo do que muda, em português, com o link oficial de cada coisa, e um prompt que confere se o seu agente
passa: [`PROMPT.md`](PROMPT.md).

## O que muda

Em 24 de novembro de 2026, o Google publicou o
[Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools), que vale a partir de 1º de fevereiro de 2027:

- **Agente de IA tem que entrar pelo servidor MCP do Google ou pelo Workspace CLI** (`gwscli`), e não mais pela API
  direto. Vale para Gmail, Drive, Agenda, Docs, Sheets, Slides, Chat e Tasks.
- **Agente de fora que continuar na API** fica preso no limite do plano grátis, mesmo num projeto do plano pago.
- **App comum, sem IA, segue igual.** E agente interno de empresa no Google Workspace, usado só por gente da mesma
  organização, também pode seguir na API.
- **As regras da casa:** memória, embeddings e perfis tirados dos seus dados, no máximo 30 dias. Desconectou, apaga
  tudo. Treinar modelo com os seus e-mails, proibido. Se o Google achar que o agente quebrou as regras, corta o acesso
  na hora.

Fonte: [anúncio do Google](https://workspace.google.com/blog/product-announcements/built-for-trust-and-control-new-ai-agent-protections-and-developer-tools-in-google-workspace)
e [notas de versão do Gmail](https://developers.google.com/workspace/gmail/release-notes) (24/11/2026).

## Quanto custa

- **Plano Standard, grátis:** até 5.000 pedidos por dia, por projeto, em cada servidor MCP (Gmail, Drive, Agenda...).
  Algumas ferramentas contam mais de um pedido. O Google calcula que menos de 1% de quem desenvolve vai precisar de mais.
- **Plano Scaled, pago:** para passar disso. Nos servidores MCP do Gmail, da Agenda e do Drive, a partir de 1º de abril
  de 2027 ele cobra desde o primeiro pedido, de US$ 0,10 a US$ 0,50 por mil pedidos, conforme o tipo de pedido.

Fonte: [planos e cotas](https://developers.google.com/workspace/guides/quota-usage-tiers) e
[preços por faixa](https://developers.google.com/workspace/guides/quota-pricing).

## Passar na portaria: o caminho oficial

**1. Ligar a IA na sua própria conta do Google** (Claude, Gemini, Antigravity):
no [guia do servidor MCP do Gmail](https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server), siga
"Quick setup for personal use". Uma página só cria o projeto, liga o servidor e faz o login já marcado como agente,
sem verificação do app. Depois é colar o endereço `https://gmailmcp.googleapis.com/mcp/v1` na sua IA, como o guia mostra.
O servidor pode levar até 10 dias para aparecer na sua conta.

**2. Agente que roda no seu computador** (Claude Code, Codex, Antigravity, automação no terminal):
o [Workspace CLI](https://developers.google.com/workspace/guides/workspace-cli), `gwscli`. Ele baixa do site do Google
(dl.google.com), não do GitHub.

**3. Agente do time, com várias pessoas entrando:**
- No Google Cloud Console, em Google Auth Platform > Clients, marque o cliente OAuth do agente como **"Use this client
  for an AI-powered agent"** ([ajuda do Google](https://support.google.com/cloud/answer/15549257)). Sem isso, o servidor
  MCP recusa o pedido.
- Troque as chamadas da API pelo servidor MCP do produto (o do Gmail tem 30 ferramentas, de buscar conversa a enviar e
  responder: [lista oficial](https://developers.google.com/workspace/gmail/api/reference/mcp)).
- Confira as regras da casa no seu código: [`PROMPT.md`](PROMPT.md).

## Antes de confiar

Este repositório não é do Google. É um resumo em português das páginas oficiais, conferido em 5 de dezembro de 2026. Se
o Google mudar alguma regra, vale a página dele. O prompt confere o que está no código que você colar; o que roda fora
dele (um serviço pago, uma ferramenta de terceiro) quem muda é a empresa que faz.

## Quem fez

Marcos Kalango, [@marcos.kalango](https://www.instagram.com/marcos.kalango/) no Instagram. Licença MIT: use, mude e
compartilhe.
