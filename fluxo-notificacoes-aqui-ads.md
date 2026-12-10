# Fluxo de Notificações Iniciais — Aqui Ads

**Objetivo:** Substituir a antiga tela dedicada de notificações por uma arquitetura não-intrusiva composta por:
1. **Toast no topo da tela** (reaproveitando o slot visual da barra de admin) para alertas prioritários/críticos.
2. **Modal/Drawer lateral** (reaproveitando o padrão de componente da assistente Andreia) para centralizar e organizar todas as notificações com autonomia de abrir/fechar.

---

## 1. Classificação das Notificações

As notificações são divididas em **Exigem Ação** vs. **Informativas**, ordenadas sempre por urgência: **Crítico → Alta → Média → Baixa**.

| Grupo | Cenário | Tipo | Urgência | Semântica / Cor |
| :--- | :--- | :--- | :--- | :--- |
| **Pagamentos** | Pagamento não aprovado | Exige Ação | **Crítico** (imediata) | 🔴 Vermelho (`danger`) + Ícone alerta |
| **Arte** | Arte reprovada | Exige Ação | **Crítico** (imediata) | 🔴 Vermelho (`danger`) + Ícone erro |
| **Pagamentos** | Pagamento pendente (Pix/boleto/cartão não pago) | Exige Ação | **Alta** *(sobe para 🔴 Crítico se `≤ 5 dias` para o início)* | 🟠 Âmbar (`warning`) + Ícone relógio |
| **Arte** | Envio/Aprovação de arte pendente | Exige Ação | **Alta** *(sobe para 🔴 Crítico se `≤ 5 dias` para o início)* | 🟠 Âmbar (`warning`) + Ícone upload |
| **Campanha** | Fim próximo + chamada para renovação | Exige Ação *(suave)* | **Média** | 🔵 Azul (`info`) + Ícone calendário |
| **Campanha** | Início próximo (`3 dias antes`) | Informativa | **Média / Baixa** | 🟢 Verde (`success`) ou Azul (`info`) |
| **Arte** | Arte aprovada | Informativa | **Baixa** | 🟢 Verde (`success`) + Ícone check |
| **Marketing** | Cupom / Campanha sazonal (módulo configurável) | Informativa | **Baixa** *(sobe para 🟠 Alta se marcada como `Prioritária`)* | 🟣 Neutro/Roxo sutil + Ícone tag |

> **Nota visual:** O laranja `#FF5A00` já é a cor de marca/CTA da Aqui Ads. Por isso, alertas de urgência **Alta** usam âmbar distinto + ícone + texto de status para evitar confusão com elementos padrão da interface (WCAG AA).

---

## 2. Regras de Negócio & Comportamento

1. **Conta Admin não recebe Toast:**
   - Quando o usuário estiver logado com perfil administrador (`is_admin === true`), a barra amarela de conta administradora continua exclusiva e o toast de notificações não é exibido.
2. **Fechamento do Toast (`X`) com Cooldown:**
   - Se o usuário fechar um toast crítico no `X` sem resolver a pendência, salvamos o horário do fechamento.
   - Se fizer reload dentro da janela de tempo `X` (cooldown), o toast não reaparece. Passado o tempo `X`, ele volta no próximo login/reload até ser resolvido.
3. **Abertura Exclusiva da Aba Lateral:**
   - O modal/drawer lateral **só abre mediante clique no botão de Notificações** (ícone de sino com badge no header).
   - Caso o chat da Andreia esteja aberto, clicar em Notificações alterna o conteúdo do painel lateral (sem abrir dois drawers simultâneos).
4. **Resolução Automática ("Por Fora"):**
   - Se um **pagamento pendente ou não aprovado** for pago por outro caminho e o back-end confirmar o retorno, a notificação é **encerrada e removida** (não aparece mais no toast nem como pendência).
   - Notificações informativas (ex.: *Arte aprovada*, *Início de campanha*) permanecem na aba lateral com contexto, data e botão de acesso.
5. **Escalonamento Temporal (`≤ 5 dias` para o início):**
   - Qualquer pendência de **pagamento** ou **envio/aprovação de arte** para uma campanha que começa em **até 5 dias** escala automaticamente para **Crítico**.
6. **Compilação vs. Individualidade (Roteamento de Botão):**
   - **1 campanha afetada:** exibe o nome da campanha e o botão direciona para o **detalhamento da campanha** (`/meus-anuncios/:id`).
   - **2+ campanhas no mesmo status:** exibe de forma **compilada** (ex.: *"3 campanhas aguardando pagamento"*) e o botão redireciona para **Meus Anúncios** (`/meus-anuncios`).
7. **Módulo de Marketing (`Prioritária` vs. Padrão):**
   - O time de marketing pode marcar a opção **`Prioritária`** (ex.: campanhas relâmpago ou sazonais).
   - Quando marcada como `Prioritária`, aparece no toast do topo (sempre abaixo de críticas operacionais de pagamento/arte) e com destaque no drawer. Caso contrário, fica apenas na aba lateral como **Baixa**.

---

## 3. UX Writing (Voz Eletromidia + Aqui Ads), Limites Mobile & Botões

Padrão adotado: **Tom acolhedor, consultivo e assertivo**, mostrando parceria para colocar a campanha no ar sem gerar ansiedade ou urgência apelativa.
Estrutura: **O que aconteceu (com empatia) → Próximo passo simples e objetivo**.

- **Título:** máx. `28–32 caracteres` (2 a 5 palavras)
- **Corpo:** máx. `80–90 caracteres` (até 2 linhas no mobile)
- **Botão (CTA):** máx. `18–22 caracteres` (verbo + objeto)

| Cenário | Título | Copy Individual (`1 campanha`) | Copy Compilada (`2+ campanhas`) | Botão (`1` / `2+`) |
| :--- | :--- | :--- | :--- | :--- |
| **Pagamento não aprovado** | `Falha na validação do pagamento` | `Não se preocupe: revise os dados de "[Nome]" para ela ir às telas.` | `Não se preocupe: revise os dados de [N] campanhas para irem às telas.` | `Revisar pagamento` / `Ir para Meus Anúncios` |
| **Pagamento pendente** | `Falta pouco para ir às telas` | `Finalize o pagamento de "[Nome]" para ativar sua campanha.` *(se `≤ 5 dias`: `"[Nome]" começa em [X] dias! Conclua o pagamento para estrear.`)* | `Você tem [N] campanhas aguardando pagamento para começarem a brilhar.` | `Concluir pagamento` / `Ir para Meus Anúncios` |
| **Arte reprovada** | `Sua arte precisa de um ajuste` | `Ajuste o arquivo de "[Nome]" para aprovarmos e ir às telas.` | `[N] campanhas precisam de ajuste na arte para seguirem para as telas.` | `Ajustar arte` / `Ir para Meus Anúncios` |
| **Arte pendente (`≤ 5 dias`)** | `Estamos aguardando sua arte` | `"[Nome]" começa em [X] dias. Envie seu arquivo para aprovarmos a tempo.` | `[N] campanhas começam logo. Envie as artes para aprovarmos a tempo.` | `Enviar arte` / `Ir para Meus Anúncios` |
| **Arte aprovada** | `Boas notícias: arte aprovada` | `Tudo certo com "[Nome]"! Sua campanha estreia nas telas em [DD/MM].` | `Suas [N] artes foram aprovadas e já estão prontas para as telas.` | `Ver campanha` / `Ir para Meus Anúncios` |
| **Começo de campanha (`3 dias`)** | `Falta pouco para ir ao ar` | `"[Nome]" começa em 3 dias nos pontos onde seus clientes passam.` | `[N] campanhas suas começam em 3 dias. Tudo pronto para estrear.` | `Acompanhar` / `Ir para Meus Anúncios` |
| **Fim próximo + Renovação** | `Mantenha sua marca nas telas` | `"[Nome]" termina em [X] dias. Renove para continuar nas telas do bairro.` | `[N] campanhas estão perto do fim. Renove para seguir nos mesmos pontos.` | `Renovar agora` / `Ir para Meus Anúncios` |
| **Marketing** | `Condição especial para sua marca` | `Use o cupom [CUPOM] até [DD/MM] e garanta [X]% OFF na sua próxima ação.` | — *(sempre única)* | `Aproveitar cupom` / `Ver oferta` |

---

## 4. Dependências Técnicas (Front-end & Back-end)

### Front-end
- Componentizar o **container do Drawer lateral** (compartilhado entre Andreia e Notificações).
- Componentizar o **Toast superior** no mesmo slot estrutural da barra de admin, com suporte às variantes semânticas e limite de exibição para não empurrar a dobra no mobile (máx. 1 toast compacto no mobile; até 2 no desktop com indicador `+N avisos`).
- Adicionar ícone de **sino + badge numérico** no header (ao lado do carrinho/configurações).
- Revalidar estado das notificações após conclusão de pagamento ou envio de arte na plataforma.

### Back-end
- **Máquina de estados:** `active`, `dismissed_toast` (com timestamp para cooldown `X`), `resolved` (remoção imediata no retorno de pagamento) e `read`/`unread`.
- **Gatilhos por evento:** webhooks/filas de `payment.failed`, `payment.pending`, `payment.approved` (encerra pendência), `creative.rejected`, `creative.approved`.
- **Jobs temporais (Cron diário):** verificação de `start_date - 3 dias` (informativa), `start_date - 5 dias` (escalonamento para Crítico em pagamento/arte pendente) e `end_date - X dias` (renovação).
- **Lógica de agrupamento:** retornar payloads individuais quando `count === 1` e compilados quando `count >= 2` por tipo de status.
- **Módulo de Marketing:** cadastro com `título`, `descrição`, `cta_label`, `cta_url`, `data_inicio`, `data_fim` e flag booleana `prioritaria`.
