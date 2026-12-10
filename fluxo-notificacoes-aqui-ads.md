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
| **Campanha** | Fim próximo + chamada para renovação (`3 dias antes`) | Informativa / Venda | **Crítica no Toast** *(na aba lateral fica em `Outras notificações`)* | 🔵 Azul (`info`) + Ícone calendário |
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
5. **Regra de Disparo e Escalonamento Temporal:**
   - **Pagamentos:** Boleto (`5 dias antes`), Cartão (`3 dias antes`), Pix (`48h antes`). Se faltar **até 5 dias** para o início, pendência de pagamento escala para **Crítico**.
   - **Arte:** pendência de envio/aprovação dispara **7 dias antes** do início (e escala para **Crítico** se faltar `≤ 5 dias`).
   - **Começo de campanha (trava de coerência + contagem diária):** **SÓ aparece se `pagamento === aprovado` E `arte === aprovada`** (se houver pendência, apenas os alertas de pagamento/arte aparecem). A partir de 3 dias antes, o texto atualiza diariamente (`"começa em 3 dias"`, `"começa em 2 dias"`, `"começa amanhã"`, `"vai ao ar hoje"`).
   - **Edge Case — Pagamento + Arte aprovados (independente da janela de datas):** sempre que **ambos** (`pagamento === aprovado` **E** `arte === aprovada`) estiverem concluídos, a confirmação (*"Tudo certo com '[Nome da campanha]'! Sua campanha vai ao ar em [DD/MM]"*) **deve aparecer imediatamente na aba lateral**, mesmo que a campanha esteja fora das janelas de 3/5/7 dias (ex.: daqui a 20 dias).
   - **Edge Case — Troca de Arte após Aprovação:** se o usuário alterar a arte depois de tudo aprovado (ex.: faltando 2 dias), o ciclo de arte reinicia: o aviso de `Começo de campanha` é suspenso até a nova arte ser aprovada, e todas as regras de pendência/reprovação (`≤ 5 dias` = Crítico) voltam a se aplicar normalmente.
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
- **Variável `[Nome da campanha]`:** refere-se sempre ao **nome da campanha** (`campaign_name`), nunca ao nome da pessoa/usuário.

| Cenário | Título | Copy Individual (`1 campanha`) | Copy Compilada (`2+ campanhas`) | Botão (`1` / `2+`) |
| :--- | :--- | :--- | :--- | :--- |
| **Pagamento não aprovado** | `Falha na validação do pagamento` | `Não se preocupe: revise os dados de "[Nome da campanha]" para sua campanha começar.` | `Não se preocupe: revise os dados de [N] campanhas para elas começarem.` | `Revisar pagamento` / `Ir para Meus Anúncios` |
| **Pagamento pendente** | `Falta pouco para sua campanha ir ao ar` | `Finalize o pagamento de "[Nome da campanha]" para sua campanha ganhar destaque.` *(se `≤ 5 dias`: `"[Nome da campanha]" começa em [X] dias! Conclua o pagamento para ir ao ar.`)* | `Você tem [N] campanhas aguardando pagamento para ganharem destaque.` | `Concluir pagamento` / `Ir para Meus Anúncios` |
| **Arte reprovada** | `Sua arte precisa de um ajuste` | `Ajuste o arquivo de "[Nome da campanha]" para aprovarmos e ir ao ar.` | `[N] campanhas precisam de ajuste na arte para seguirem ao ar.` | `Ajustar arte` / `Ir para Meus Anúncios` |
| **Arte pendente (`≤ 5 dias`)** | `Estamos aguardando sua arte` | `"[Nome da campanha]" começa em [X] dias. Envie seu arquivo para aprovarmos a tempo.` | `[N] campanhas começam logo. Envie as artes para aprovarmos a tempo.` | `Enviar arte` / `Ir para Meus Anúncios` |
| **Arte aprovada** | `Boas notícias: arte aprovada` | `Tudo certo com "[Nome da campanha]"! Sua campanha vai ao ar em [DD/MM].` | `Suas [N] artes foram aprovadas e já estão prontas para ir ao ar.` | `Ver campanha` / `Ir para Meus Anúncios` |
| **Começo de campanha (`3 dias`)** | `Sua campanha vai ao ar` | `"[Nome da campanha]" começa em 3 dias. Tudo pronto para ir ao ar!` | `[N] campanhas suas começam em 3 dias. Tudo pronto para irem ao ar.` | `Acompanhar` / `Ir para Meus Anúncios` |
| **Fim próximo + Renovação** | `Mantenha sua campanha no ar` | `"[Nome]" termina em [X] dias. Renove para continuar no ar.` | `[N] campanhas estão perto do fim. Renove para continuarem no ar.` | `Renovar agora` / `Ir para Meus Anúncios` |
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
- **Jobs temporais (Cron diário):** verificação de `start_date - 3 dias` (informativa, com contagem diária), `start_date - 5 dias` (escalonamento para Crítico em pagamento/arte pendente), `start_date - 7 dias` (arte pendente) e `end_date - 3 dias` (renovação).
- **Lógica de agrupamento:** retornar payloads individuais quando `count === 1` e compilados quando `count >= 2` por tipo de status.
- **Módulo de Marketing:** cadastro com `título`, `descrição`, `cta_label`, `cta_url`, `data_inicio`, `data_fim` e flag booleana `prioritaria`.
