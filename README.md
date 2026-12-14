<p align="center">
  <img src="assets/logo-512.png" alt="Carteira Advisor" width="128" height="128">
</p>

<h1 align="center">Carteira Advisor MCP</h1>

<p align="center">
  Conecte o Claude, o ChatGPT, o Cursor e outros agentes de IA às carteiras dos seus clientes no
  <a href="https://carteiraadvisor.com">Carteira Advisor</a>.
</p>

---

O Carteira Advisor MCP é um servidor remoto do [Model Context Protocol](https://modelcontextprotocol.io) que dá aos agentes de IA acesso **somente leitura** aos dados do Carteira Advisor: clientes, carteiras, posições, rentabilidade, risco, liquidez, proventos e faturamento.

O agente vê exatamente o que o usuário vê no app. O escopo de clientes e carteiras vem do login, nunca dos argumentos da tool.

## URL do servidor

```
https://api-prod.carteiradeinvestimentos.com/v1/trade-rules/mcp
```

- Transporte: Streamable HTTP
- Autenticação: OAuth 2.1 com PKCE e registro dinâmico de cliente. O login é o mesmo do Carteira Advisor, com 2FA quando estiver ativo.
- Escopos: `ca:client:read`, `ca:wallet:read`

> O acesso exige uma conta ativa no Carteira Advisor. Durante o rollout, o MCP está liberado só para alguns escritórios. Fale com o nosso time para ativar o seu.

## Como conectar

### Claude (claude.ai e Claude Desktop)

1. Abra **Configurações → Conectores → Adicionar conector personalizado**.
2. Cole a URL do servidor.
3. Clique em **Conectar** e faça login com a sua conta do Carteira Advisor.

### ChatGPT

1. Abra **Configurações → Apps e conectores** e ative o modo desenvolvedor, se for pedido.
2. Crie um conector com a URL do servidor e autenticação **OAuth**.
3. Faça login com a sua conta do Carteira Advisor.

### Cursor

Adicione ao `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "carteira-advisor": {
      "url": "https://api-prod.carteiradeinvestimentos.com/v1/trade-rules/mcp"
    }
  }
}
```

O Cursor abre o navegador para o login e guarda o token.

### Claude Code

```bash
claude mcp add --transport http carteira-advisor https://api-prod.carteiradeinvestimentos.com/v1/trade-rules/mcp
```

Depois rode `/mcp` dentro do Claude Code para fazer o login.

## Tools

Todas as tools são somente leitura.

| Tool | Título | O que retorna |
|------|--------|---------------|
| `list_clients` | Listar clientes | Clientes que o usuário pode acessar |
| `get_client` | Dados do cliente | Cadastro não sensível do cliente (sem documento, telefone, nascimento ou endereço) |
| `list_wallets` | Listar carteiras | Carteiras de um cliente |
| `get_wallet` | Dados da carteira | Dados não sensíveis da carteira |
| `get_wallet_summary` | Resumo da carteira | Patrimônio, rentabilidade TWR e valores consolidados |
| `get_wallet_positions` | Posições da carteira | Posições atuais por ativo |
| `list_wallet_assets` | Ativos da carteira | Ativos da carteira, paginados |
| `get_asset_detail` | Detalhe do ativo | Detalhe de um ativo e resumo de proventos |
| `get_profitability` | Rentabilidade da carteira | Tabela de rentabilidade no período |
| `get_risk` | Risco da carteira | Relatório de risco no período |
| `get_liquidity` | Liquidez da carteira | Liquidez por prazo, com os ativos de cada faixa |
| `list_dividends` | Proventos | Proventos da carteira no ano ou por ativo |
| `get_billing` | Faturamento da carteira | Configuração e valores de faturamento no período |
| `list_investor_profiles` | Perfis de investidor | Perfis de investidor do escritório e faixas de alocação |
| `list_company_users` | Usuários do escritório | Usuários ativos do escritório |
| `list_crm` | Registros de CRM | Pipelines, quadros, tarefas e agenda do CRM |

## Exemplos de uso

- "Quais são as 5 maiores posições da carteira do cliente João?"
- "Compare a rentabilidade das carteiras do cliente Maria com o CDI nos últimos 12 meses."
- "Quanto da carteira principal do cliente vence nos próximos 90 dias?"
- "Liste os proventos recebidos por essa carteira em 2026."

## Segurança e privacidade

- Somente leitura: nenhuma tool cria, altera ou apaga dados.
- Isolamento por escritório e por cliente: o escopo vem do token e é validado em toda chamada.
- Dados sensíveis (senha, documento, telefone, nascimento, endereço) não são retornados.
- Toda chamada de tool fica registrada em log de auditoria.
- Limite de 120 chamadas por minuto por usuário.

Política de privacidade: <https://www.carteiradeinvestimentos.com/politica-de-privacidade>

## Suporte

- E-mail: [contato@carteiraadvisor.com](mailto:contato@carteiraadvisor.com)
- Site: <https://carteiraadvisor.com>

---

## English

**Carteira Advisor MCP** is a remote, read-only MCP server for [Carteira Advisor](https://carteiraadvisor.com), a portfolio management platform for Brazilian wealth advisors. It lets AI agents read the clients, wallets, positions, returns, risk, liquidity, dividends and billing data the signed-in user can already see in the app.

- **Server URL:** `https://api-prod.carteiradeinvestimentos.com/v1/trade-rules/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 + PKCE with dynamic client registration (scopes `ca:client:read`, `ca:wallet:read`)
- **Requires** an active Carteira Advisor account.
- **Support:** [contato@carteiraadvisor.com](mailto:contato@carteiraadvisor.com)
