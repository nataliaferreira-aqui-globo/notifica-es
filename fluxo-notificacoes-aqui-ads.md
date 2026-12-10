# Fluxo de Notificações Iniciais — Aqui Ads

**Objetivo:** Substituir a antiga tela dedicada de notificações por uma arquitetura não-intrusiva composta por:
1. **Toast no topo da tela** (reaproveitando o slot visual da barra de admin) para alertas prioritários/críticos.
2. **Modal/Drawer lateral** (reaproveitando o padrão de componente da assistente Andreia) para centralizar e organizar todas as notificações com autonomia de abrir/fechar.

---

## 1. Classificação das Notificações & Hierarquia Visual

Na aba lateral, as notificações são organizadas em duas seções: **`Requer atenção`** (prioritárias) e **`Outras notificações`** (demais avisos), além de **4 categorias** no slider (`Todas`, `Pagamento`, `Arte`, `Informações` — onde entra também Marketing).

| Grupo | Cenário | Seção na Aba Lateral | Toast Superior | Semântica / Visual (DS) |
| :--- | :--- | :--- | :--- | :--- |
| **Pagamento** | Pagamento não aprovado | `Requer atenção` | **Crítico (1º lugar)** | Superfície neutra `#F4F4F5` + **apenas ícone vermelho `#DC2626`** + botão `#18181B` |
| **Arte** | Arte reprovada | `Requer atenção` | **Crítico** | Superfície neutra `#F4F4F5` + **apenas ícone vermelho `#DC2626`** + botão `#18181B` |
| **Pagamento** | Pagamento pendente (Boleto `≤ 5d`, Cartão `≤ 3d`, Pix `≤ 48h`) | `Requer atenção` | **Alta** *(sobe para Crítico se `≤ 5 dias`)* | Ícone âmbar (ou `#DC2626` se `≤ 5d`) |
| **Arte** | Envio/Aprovação de arte pendente (`≤ 7d`) | `Requer atenção` | **Alta** *(sobe para Crítico se `≤ 5 dias`)* | Ícone âmbar (ou `#DC2626` se `≤ 5d`) |
| **Informações** | Fim próximo + renovação (`≤ 3 dias antes do fim`) | `Outras notificações` | **Crítica no Toast** *(abaixo das operacionais, para estimular venda)* | Ícone `#DC2626` no toast; botão secundário na aba lateral |
| **Informações** | Começo de campanha (`≤ 3 dias`, só se pagto + arte ok) | `Outras notificações` | — *(apenas aba lateral)* | Ícone neutro/âmbar + botão secundário |
| **Arte** | Arte aprovada | `Outras notificações` | — *(apenas aba lateral)* | Ícone verde + botão secundário |
| **Informações (Mkt)** | Cupom / Campanha sazonal (módulo configurável) | `Outras notificações` *(ou `Requer atenção` se `Prioritária`)* | Entra no toast apenas se marcada como **`Prioritária`** | Botão secundário |

> **Padrão Visual do DS:** Fundo neutro `#F4F4F5` / `#FFFFFF`, texto `#18181B` / `#3F3F46`, botões `rounded-lg`. Na aba lateral, **apenas o 1º item visível** usa botão sólido `#18181B`; os demais usam botão secundário branco (`#D4D4D8`) com `:hover` ficando `#18181B`.

---

## 2. Regras de Negócio & Comportamento

1. **Conta Admin não recebe Toast:**
   - Quando o usuário estiver logado com perfil administrador (`is_admin === true`), a barra amarela de conta administradora continua exclusiva e o toast de notificações não é exibido.
2. **Fechamento do Toast (`Fechar`) com Cooldown:**
   - Se o usuário clicar em `Fechar` no toast sem resolver a pendência, salvamos o horário do fechamento.
   - Se fizer reload dentro da janela de tempo `X` (cooldown), o toast não reaparece. Passado o tempo `X`, ele volta no próximo login/reload até ser resolvido. **Quebra de cooldown:** se surgir uma nova notificação crítica operacional durante o cooldown, o toast reaparece imediatamente.
3. **Abertura Exclusiva da Aba Lateral, Categorias & Leitura:**
   - O modal/drawer lateral **só abre mediante clique no botão de Notificações** (ícone de sino com badge no header) ou em **`Ver todas`** no toast.
   - Caso o chat da Andreia esteja aberto, clicar em Notificações alterna o conteúdo do painel lateral (sem abrir dois drawers simultâneos).
   - **Categorias fixas e extensíveis:** `Todas`, `Pagamento`, `Arte` e `Informações` (onde entra Marketing) permanecem visíveis mesmo se zeradas (`0`); novas categorias (ex.: `Parceiros`) serão criadas sob demanda.
   - **Sem botão `✓` ou exclusão:** ao clicar na notificação ou no CTA, ela já consta como `lida` (sem opção de excluir notificações lidas).
4. **Resolução Automática e Encerramento ("Por Fora"):**
   - Se um **pagamento pendente ou não aprovado** for pago por outro caminho e o back-end confirmar o retorno, a notificação é **encerrada e removida** (não aparece mais no toast nem como pendência).
   - Campanhas **canceladas**, **expiradas**, **finalizadas** (`end_date < hoje`) ou **já renovadas** têm seus alertas operacionais e toast de renovação encerrados automaticamente.
   - Notificações informativas (ex.: *Arte aprovada*, *Início de campanha*) permanecem na aba lateral com contexto, data e botão de acesso.
5. **Regra de Disparo, Fuso (`America/Sao_Paulo`) e Escalonamento Temporal (`<= janela`):**
   - **Pagamentos:** Boleto (`≤ 5 dias antes`), Cartão (`≤ 3 dias antes`), Pix (`≤ 48h antes`) — cobrindo também campanhas criadas já dentro da janela. Se faltar **até 5 dias** para o início, pendência de pagamento escala para **Crítico**.
   - **Arte:** pendência de envio/aprovação dispara **`≤ 7 dias antes`** do início (e escala para **Crítico** se faltar `≤ 5 dias`).
   - **Começo de campanha (trava de coerência + contagem diária):** **SÓ aparece se `pagamento === aprovado` E `arte === aprovada`** (se houver pendência, apenas os alertas de pagamento/arte aparecem). A partir de 3 dias antes, o texto atualiza diariamente (`"começa em 3 dias"`, `"começa em 2 dias"`, `"começa amanhã"`, `"vai ao ar hoje"`).
   - **Edge Case — Pagamento + Arte aprovados (Precedência):** se `days_to_start > 3`, exibir a confirmação imediatamente na aba lateral (mesmo fora das janelas de 3/5/7 dias); se `days_to_start <= 3`, exibir apenas `Começo de campanha` para não duplicar avisos.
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
| **Pagamento pendente** | `Falta pouco para sua campanha ir ao ar` | `Finalize o pagamento de "[Nome da campanha]" para sua campanha iniciar.` *(se `≤ 5 dias`: `"[Nome da campanha]" começa em [X] dias! Conclua o pagamento para ir ao ar.`)* | `Você tem [N] campanhas aguardando pagamento para iniciarem.` | `Concluir pagamento` / `Ir para Meus Anúncios` |
| **Arte reprovada** | `Sua arte precisa de um ajuste` | `Ajuste o arquivo de "[Nome da campanha]" para aprovarmos e ir ao ar.` | `[N] campanhas precisam de ajuste na arte para seguirem ao ar.` | `Ajustar arte` / `Ir para Meus Anúncios` |
| **Arte pendente (`≤ 5 dias`)** | `Estamos aguardando sua arte` | `"[Nome da campanha]" começa em [X] dias. Envie seu arquivo para aprovarmos a tempo.` | `[N] campanhas começam logo. Envie as artes para aprovarmos a tempo.` | `Enviar arte` / `Ir para Meus Anúncios` |
| **Arte aprovada** | `Boas notícias: arte aprovada` | `Tudo certo com "[Nome da campanha]"! Sua campanha vai ao ar em [DD/MM].` | `Suas [N] artes foram aprovadas e já estão prontas para ir ao ar.` | `Ver campanha` / `Ir para Meus Anúncios` |
| **Começo de campanha (`≤ 3 dias`)** | `Sua campanha vai ao ar` | `"[Nome da campanha]" começa em 3 dias. Tudo pronto para ir ao ar!` *(atualiza para `2 dias`, `amanhã`, `hoje`)* | `[N] campanhas suas estão prestes a ir ao ar.` | `Acompanhar` / `Ir para Meus Anúncios` |
| **Fim próximo + Renovação** | `Mantenha sua campanha no ar` | `"[Nome da campanha]" termina em [X] dias. Renove para continuar no ar.` | `[N] campanhas estão perto do fim. Renove para continuarem no ar.` | `Renovar agora` / `Ir para Meus Anúncios` |
| **Marketing** | `Condição especial para sua marca` | `Use o cupom [CUPOM] até [DD/MM] e garanta [X]% OFF na sua próxima ação.` | — *(sempre única)* | `Aproveitar cupom` / `Ver oferta` |

---

## 4. Dependências Técnicas (Front-end & Back-end)

### Front-end
- Componentizar o **container do Drawer lateral** (compartilhado entre Andreia e Notificações).
- Componentizar o **Toast superior** no mesmo slot estrutural da barra de admin: no desktop (`≥ 1024px`), barra centralizada (`max-w-[1240px]`, `24px` entre blocos) com `< 1 / N >`, texto em `12px` em 1 linha, `Ver todas`, CTA e `Fechar` à direita; no mobile/tablet (`< 1024px` ou `< 2xl` com aba aberta), layout em 3 blocos com quebra natural.
- Adicionar ícone de **sino + badge numérico** no header (ao lado do carrinho/configurações).
- Revalidar estado das notificações após conclusão de pagamento ou envio de arte na plataforma.

### Back-end & Analytics
- **Máquina de estados:** `active`, `dismissed_toast` (com quebra de cooldown por novo erro crítico), `resolved` (remoção por pagamento, cancelamento, expiração ou fim de campanha) e `read`/`unread`.
- **Gatilhos por evento:** webhooks/filas de `payment.failed`, `payment.pending`, `payment.approved`, `creative.rejected`, `creative.approved`, `campaign.cancelled`.
- **Jobs temporais (Cron diário em `America/Sao_Paulo` com idempotência):** `days_to_start <= 3` (contagem diária), `days_to_start <= 5` (escalonamento Crítico), `days_to_start <= 7` (arte pendente) e `days_to_end <= 3` (renovação).
- **Lógica de agrupamento:** retornar payloads individuais quando `count === 1` e compilados quando `count >= 2` por tipo de status.
- **Módulo de Marketing:** cadastro com `título`, `descrição`, `cta_label`, `cta_url`, `data_inicio`, `data_fim` e flag booleana `prioritaria`.
- **Tagueamento (`click_button`):** manter evento único e todas as propriedades atuais, adicionando apenas `surface`, `notification_category` e `notification_urgency`.
