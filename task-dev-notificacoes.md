# Task de Engenharia: Fluxo de Notificações (Toast + Aba Lateral)

> **Responsáveis (Panteão):** 🦉 Atena (Produto / Regras & Aceite) + 🔨 Hefesto (Arquitetura 80/20, Front-end & Back-end)  
> **Protótipo de Referência (UI/Comportamento):** https://nataliaferreira-aqui-globo.github.io/notifica-es/  
> **Spec de Produto & Copys:** [fluxo-notificacoes-aqui-ads.md](./fluxo-notificacoes-aqui-ads.md)

---

## 🎯 TL;DR
Substituir a tela dedicada de notificações por um **Toast superior** (slot da barra de admin) para avisos prioritários e uma **Aba Lateral (Drawer)** compartilhada com o componente da Andreia para centralizar histórico, leitura e ações — com regras temporais de disparo no back-end, agrupamento por campanha e fallbacks resilientes.

> **⚠️ Regra de Variável:** Toda ocorrência de `[Nome da campanha]` nas copys deve usar **`campaign_name`** (nunca o nome do usuário/pessoa).

---

## 1. Back-end: Regras de Disparo, Estados & Agrupamento

### 1.1 Máquina de Estados da Notificação
- `active`: visível na aba lateral e elegível ao toast (se prioritária/crítica).
- `dismissed_toast`: usuário clicou em `Fechar` no toast; grava `toast_dismissed_at` para respeitar a janela de cooldown `X`. Continua visível na aba lateral. **Quebra de cooldown:** se surgir uma **nova notificação crítica operacional** durante o cooldown `X`, o toast deve reaparecer imediatamente.
- `resolved`: pendência concluída (via CTA ou "por fora") ou campanha encerrada/cancelada. **Regras de encerramento automático:**
  - Se **pagamento pendente ou não aprovado** for pago e confirmado no back-end, a notificação é encerrada e removida da listagem.
  - Se a campanha for **cancelada** (usuário, comercial ou Pix/Boleto expirado), **finalizada** (`end_date < hoje`) ou **já renovada**, encerrar e remover alertas operacionais e o toast de renovação daquela campanha.
- `read` / `unread`: controle de leitura (`Marcar lidas` em lote ou clique no card).

### 1.2 Janelas de Disparo, Ordem no Toast & Escalonamento (Cron + Webhooks)
> **Timezone & Idempotência:** Todos os cálculos de `days_to_start` e `end_date` devem usar o fuso **`America/Sao_Paulo`**, com chave única de idempotência (`campaign_id + type + reference_date`) para evitar duplicidade em reprocessamentos do cron.
> **Ordem estrita no Toast:** `1º Críticas Operacionais` (Pagamento não aprovado → Arte reprovada → Pagamento/Arte pendente `≤ 5d`) → `2º Renovação (3d antes do fim)` → `3º Marketing Prioritário`.

- **Pagamento não aprovado:** disparo imediato via webhook (`payment.failed`) → Prioridade **Alta / Crítica** (entra no toast).
- **Pagamento pendente (condição `<= janela` para cobrir campanhas criadas já dentro do prazo):**
  - **Boleto:** dispara quando `days_to_start <= 5 dias`.
  - **Cartão:** dispara quando `days_to_start <= 3 dias`.
  - **Pix:** dispara quando `hours_to_start <= 48h`.
  - *Escalonamento:* qualquer pagamento pendente com `days_to_start <= 5` sobe para **Crítico** (topo do toast).
- **Arte reprovada:** disparo imediato via webhook (`creative.rejected`) → **Crítico** (entra no toast).
- **Arte pendente:** dispara quando `days_to_start <= 7 dias` (escala para **Crítico** se `days_to_start <= 5`).
- **Começo de campanha (Pré-condição + Contagem Regressiva Diária):**
  - **Trava de coerência:** **SÓ dispara/aparece** se `pagamento === aprovado` **E** `arte === aprovada`. Se houver pendência de pagamento ou arte, não exibir "começo de campanha" (evita contradição com os alertas de pendência).
  - **Atualização diária:** começa **3 dias antes** (`days_to_start <= 3`) e atualiza a cada dia até o início:
    - `-3 dias`: `"[Nome da campanha]" começa em 3 dias. Tudo pronto para ir ao ar!`
    - `-2 dias`: `"[Nome da campanha]" começa em 2 dias. Tudo pronto para ir ao ar!`
    - `-1 dia`: `"[Nome da campanha]" começa amanhã. Tudo pronto para ir ao ar!`
    - `0 dias / imediato`: `Boas notícias: "[Nome da campanha]" vai ao ar hoje!`
    - *Compilação (`2+` campanhas com datas diferentes):* `[N] campanhas suas estão prestes a ir ao ar.`
- **Fim próximo + Renovação:** job diário dispara quando `days_to_end <= 3 dias` (enquanto `end_date >= hoje` e não renovada).
  - **Regra de exibição (estímulo de venda):** entra no Toast abaixo das críticas operacionais (`show_in_toast = true`), mas na aba lateral permanece em **`Outras notificações`** (não entra em `Requer atenção`).
- **Promoções (Módulo de Marketing):**
  - Entidade configurável (`title`, `body`, `cta_label`, `cta_url`, `starts_at`, `ends_at`, `prioritaria: boolean`).
  - `prioritaria === true`: entra no toast (abaixo de críticas operacionais e renovação).
  - `prioritaria === false`: apenas aba lateral.

### 1.3 Edge Cases Obrigatórios (Back-end)
1. **Começo de campanha imediato (`days_to_start < 3` ou retroativo):**
   - *SE* o comercial aprovar uma campanha para começar **amanhã, hoje ou que já deveria ter começado** (`start_date <= hoje + 2 dias`) e `pagamento === aprovado && arte === aprovada`, *ENTÃO* disparar `Começo de campanha` **imediatamente na aprovação** (sem esperar o cron de 3 dias antes), com copy dinâmica:
     - Amanhã (`days_to_start === 1`): `"[Nome da campanha]" vai ao ar amanhã. Tudo pronto para começar!`
     - Hoje / imediato (`days_to_start <= 0`): `Boas notícias: "[Nome da campanha]" já está indo ao ar!`
2. **Pagamento + Arte aprovados (Precedência vs. Janela de datas):**
   - *SE* `pagamento === aprovado` **E** `arte === aprovada`:
     - Quando `days_to_start > 3`: exibir a confirmação (`Tudo certo com "[Nome da campanha]"! Sua campanha vai ao ar em [DD/MM].`) **imediatamente na aba lateral**, independente da janela de datas (ex.: início daqui a 20 dias).
     - Quando `days_to_start <= 3`: exibir **apenas `Começo de campanha`** (evita duplicar com duas notificações quase idênticas no mesmo momento).
3. **Troca de Arte após Aprovação (Reset do Ciclo de Arte):**
   - *SE* a campanha já estava com tudo aprovado e o usuário **solicitar/subir uma nova arte** (ex.: faltando 2 dias para iniciar), o status da arte volta para o fluxo de aprovação e **todas as regras de arte se reaplicam do zero**:
     - A notificação de **`Começo de campanha`** é **suspensa/ocultada** imediatamente (pois `arte !== aprovada`).
     - Se faltar `≤ 5 dias` para o início, pendência ou reprovação da nova arte entra como **Crítico** (no toast).
     - Assim que a nova arte for **aprovada** (e `pagamento === aprovado`), dispara novamente `Boas notícias: arte aprovada` (ou `Começo de campanha` se `days_to_start <= 3`) com a contagem regressiva do dia atual.
4. **Agrupamento (1 vs. 2+ campanhas no mesmo status):**
   - `count === 1`: retorna `campaign_id` e `campaign_name`; CTA navega direto para `/meus-anuncios/:id`.
   - `count >= 2`: retorna payload compilado com `count`; CTA navega para `/meus-anuncios` (com filtro aplicado).
5. **Conta Administradora:**
   - *SE* `is_admin_impersonation === true`, *ENTÃO* não retornar/exibir toasts de cliente (a barra amarela de conta administradora permanece exclusiva no topo).

---

## 2. Front-end: Componentização, UI, Breakpoints & Momentos de "Fechar"

### 2.1 Reaproveitamento 80/20
- **Toast Superior:** ocupar o mesmo slot estrutural da barra de admin (quando `is_admin === false`).
- **Aba Lateral:** reutilizar o mesmo container de Drawer lateral da assistente **Andreia**. Ao clicar no sino com a Andreia aberta (ou vice-versa), alternar o conteúdo do painel sem abrir dois drawers simultâneos.
- **Abertura da Aba Lateral:** exclusiva via clique no **ícone de sino** no header (com badge numérico de não lidas) ou no botão `Ver todas` do toast.

### 2.2 Toast Superior (Comportamento & Breakpoints)
- **Desktop (`lg+` / `≥ 1024px`):**
  - Barra neutra (`#F4F4F5`, borda `#E4E4E7`), grupo centralizado (`max-w-[1240px]`, `gap: 24px`): paginação `< 1 / N >` + ícone (`#DC2626` nas críticas) + texto em `12px` (`#18181B` / `#3F3F46`) em **1 linha** + botão `Ver todas` (branco, borda `#D4D4D8`, `rounded-lg`) + botão CTA (`#18181B`, `rounded-lg`).
  - Link `Fechar` sublinhado (`#52525B`) fixado à direita.
- **Mobile & Tablet (`< 1024px`):**
  - Estrutura em 3 blocos: (1) Ícone + Título + Paginação `‹ 1/N ›`; (2) Mensagem com quebra natural (`break-words`, sem truncar); (3) Barra de ações com `Fechar` à esquerda e `Ver todas` + botão CTA à direita.
- **Momentos em que o Toast fecha / some:**
  1. **Clique em `Fechar`:** oculta o toast imediatamente e salva timestamp (`localStorage` + endpoint opcional). Durante o **cooldown `X`** (ex.: `2h`), reloads na página **não** reexibem o toast. Passado `X`, pendências ainda ativas voltam no próximo login/reload.
  2. **Resolução via CTA ou "por fora":** ao concluir pagamento ou envio de arte na plataforma, disparar invalidação/refetch de `GET /notifications` — se resolvido, o item sai do toast sem precisar de `F5`.
  3. **Troca para perfil Admin:** oculta o toast imediatamente.

### 2.3 Aba Lateral (Drawer)
- **Header:** Título `Notificações` + toggle segmentado `Todas | Não lidas [N]` + `Marcar lidas` + `✕`.
- **Slider de Categorias (Ordenado & Extensível):** as categorias **não** são ocultadas/excluídas quando zeradas (`0`); permanecem visíveis na ordem: **`Todas`** → **`Pagamento`** → **`Arte`** → **`Informações`** *(inclui Marketing)*. Novas categorias (ex.: `Parceiros`) serão adicionadas sob demanda quando novas notificações forem criadas.
- **Leitura & Sem Exclusão:** ao clicar na notificação ou no CTA, ela já passa automaticamente para `lida` (sem botão `✓` individual e **sem** botão de excluir/apagar notificações lidas no momento).
- **Botão `Ver todas` (Toast):** abre diretamente a aba lateral de notificações na mesma tela.
- **Seções:**
  - `Requer atenção` (fundo `#F4F4F5`): itens de prioridade alta/crítica.
  - `Outras notificações` (fundo `#FFFFFF`): demais avisos informativos/médios/baixos.
- **Hierarquia de Botões:** apenas o **1º item visível** usa botão sólido `#18181B`; os demais usam botão secundário branco (`#D4D4D8`) com `:hover` ficando `#18181B` (no mobile, apenas o 1º fica `#18181B`).
- **Mobile & Tablet (`< 1024px`):** data posicionada **abaixo do botão** de ação.

### 2.4 Direcionamentos dos Botões (Para onde o usuário vai ao clicar)

| Cenário | Botão (`1 campanha`) → Destino | Botão (`2+ campanhas`) → Destino |
| :--- | :--- | :--- |
| **Pagamento não aprovado** | `Revisar pagamento` → Detalhamento da campanha (`/meus-anuncios/:id?acao=pagamento`) | `Ir para Meus Anúncios` → Meus Anúncios (`/meus-anuncios?filtro=pagamento_nao_aprovado`) |
| **Pagamento pendente** | `Concluir pagamento` → Detalhamento da campanha (`/meus-anuncios/:id?acao=pagamento`) | `Ir para Meus Anúncios` → Meus Anúncios (`/meus-anuncios?filtro=pagamento_pendente`) |
| **Arte reprovada** | `Ajustar arte` → Detalhamento da campanha (`/meus-anuncios/:id?acao=arte`) | `Ir para Meus Anúncios` → Meus Anúncios (`/meus-anuncios?filtro=arte_reprovada`) |
| **Arte pendente** | `Enviar arte` → Detalhamento da campanha (`/meus-anuncios/:id?acao=arte`) | `Ir para Meus Anúncios` → Meus Anúncios (`/meus-anuncios?filtro=arte_pendente`) |
| **Arte aprovada** | `Ver campanha` → Detalhamento da campanha (`/meus-anuncios/:id`) | `Ir para Meus Anúncios` → Meus Anúncios (`/meus-anuncios`) |
| **Começo de campanha** | `Acompanhar` → Detalhamento da campanha (`/meus-anuncios/:id`) | `Ir para Meus Anúncios` → Meus Anúncios (`/meus-anuncios`) |
| **Fim próximo + Renovação** | `Renovar agora` → Fluxo de renovação da campanha (`/meus-anuncios/:id/renovar` ou detalhe) | `Ir para Meus Anúncios` → Meus Anúncios (`/meus-anuncios?filtro=renovacao`) |
| **Promoções (Marketing)** | `Aproveitar cupom` → `cta_url` configurada pelo Marketing (ex.: `/resultados?cupom=...`) | — *(sempre única)* |
| **Toast → `Ver todas`** | Abre a **Aba Lateral de Notificações** na mesma tela (sem sair da página atual) | — |

---

## 3. Fallbacks & Resiliência
- **Falha de API / Rede 4G:** falha na busca de notificações **nunca** pode bloquear a renderização da busca/mapa/resultados. Toast falha silenciosamente; aba lateral exibe estado de erro amigável com botão `Tentar novamente`.
- **`campaign_name` ausente ou muito longo:** fallback para `"sua campanha"` se nulo/vazio; `break-words` no mobile/tablet e limite seguro no back-end.
- **Promoção vencida:** back-end deve filtrar `starts_at <= now <= ends_at` antes de retornar ao front-end.
- **Lista vazia:** exibir estado *Empty* limpo na aba lateral (`Nenhuma notificação por aqui`).

---

## 4. Tagueamento / Analytics (Evento Único `click_button`)

> **Trava de Governança:** Não criar novos nomes de eventos nem propriedades extras fora das 3 listadas abaixo. Utilizar **exclusivamente** o evento existente **`click_button`**, mantendo **todas as demais propriedades atuais** do `click_button` na plataforma (`button_name`, `action_description`, etc.) e adicionando **apenas** estas 3 propriedades novas:

```json
{
  "surface": "top_toast | side_drawer | header",
  "notification_category": "Pagamento | Arte | Informações",
  "notification_urgency": "critical | high | medium | low"
}
```
*(Em cliques globais sem notificação específica — como sininho, filtros, fechar ou marcar lidas — enviar apenas `surface`, mantendo as demais propriedades padrão atuais de `click_button`).*

### Mapa de Disparos `click_button`
| Origem (`surface`) | Botão (`button_name` / ação padrão) | `notification_category` | `notification_urgency` |
| :--- | :--- | :--- | :--- |
| `header` | `Sino de notificações` (abrir/alternar aba lateral) | — | — |
| `top_toast` | `Paginação anterior / próxima` | `<categoria atual>` | `<urgência atual>` |
| `top_toast` | `Ver todas` (abrir aba lateral) | `<categoria atual>` | `<urgência atual>` |
| `top_toast` | `<CTA dinâmico>` *(ex: `Revisar pagamento`)* | `Pagamento \| Arte \| Informações` | `critical \| high \| medium \| low` |
| `top_toast` | `Fechar` (ocultar toast / cooldown) | `<categoria atual>` | `<urgência atual>` |
| `side_drawer` | `Todas` / `Não lidas` | — | — |
| `side_drawer` | `<Categoria>` *(ex: `Pagamento`, `Arte`, `Informações`)* | `<categoria selecionada>` | — |
| `side_drawer` | `Marcar lidas` | — | — |
| `side_drawer` | `Card da notificação` (leitura) | `Pagamento \| Arte \| Informações` | `critical \| high \| medium \| low` |
| `side_drawer` | `<CTA dinâmico>` *(ex: `Renovar agora`)* | `Pagamento \| Arte \| Informações` | `critical \| high \| medium \| low` |
| `side_drawer` | `Fechar aba lateral` | — | — |

---

## 5. Critérios de Aceite (QA)
- **Dado** que estou logado como **Admin**, **quando** acesso a página de resultados, **então** vejo apenas a barra amarela de admin e nenhum toast de cliente.
- **Dado** que fechei um toast crítico clicando em `Fechar`, **quando** recarrego a página dentro da janela de cooldown `X`, **então** o toast não reaparece; **quando** recarrego após `X`, **então** ele volta enquanto a pendência existir.
- **Dado** que paguei uma campanha pendente diretamente em Meus Anúncios, **quando** retorno à plataforma, **então** a notificação de pagamento pendente/não aprovado não aparece mais no toast nem como pendência.
- **Dado** que o comercial aprovou uma campanha para começar amanhã, **então** a notificação de início dispara imediatamente com a copy de amanhã (sem esperar 3 dias antes).
- **Dado** que pagamento e arte foram aprovados para uma campanha daqui a 20 dias, **então** a confirmação aparece na aba lateral imediatamente, independente da janela de datas.
