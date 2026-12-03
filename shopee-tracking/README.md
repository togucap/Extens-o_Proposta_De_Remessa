# Shopee – Status Tracking

Extensão do Google Chrome para a tela **Retornos e Pedidos cancelados** do Shopee Seller Center
(`https://seller.shopee.com.br/portal/sale/returnrefundcancel`).

Os dados vêm do arquivo **`Payload_Tracking`** (JSON) gerado a partir da planilha e salvo numa
pasta do Google Drive. **A extensão não acessa a planilha**, só esse arquivo. Por isso ela pode ser
compartilhada sem compartilhar a planilha.

## O que ela faz

1. Lê o **ID do Pedido** de cada bloco da lista (`.order-id .id-content`).
2. Procura esse ID no arquivo `Payload_Tracking`.
3. Mostra um balão ao lado do ID do pedido:

| Balão | Significado |
|---|---|
| **Tracking: _status_** (azul) | ID encontrado: mostra o `status` |
| **Encontrado, sem Status tracking** (amarelo) | ID está no arquivo, mas o status está vazio |
| **Não encontrado** (cinza) | ID não está no arquivo |
| **⚠ Erro ao ler o tracking** (vermelho) | Sem acesso ao arquivo (passe o mouse para ver o motivo) |

- Funciona ao trocar de aba (Todos, Em devolução, Canceladas…) e de página, sem recarregar.
- **Clicar em um balão** abre um pop-up com os detalhes do pedido (sem abrir o pedido na Shopee).

## Pop-up de detalhes

| Campo | Origem (campo do JSON) |
|---|---|
| Status tracking | `status` |
| Data Ocorrência | `dataOcorrencia` |
| Cidade última interação | `cidade` |
| Data Prevista Entrega | `dataPrevista` |
| Método de retorno | **JadLog** quando `autorizacao` começa com `13`; nos demais casos **Correios** |
| Assistência | `assistencia`: **Sim** ou **Não** |

- O rodapé mostra **"Dados gerados em dd/mm às hh:mm"** (campo `geradoEm` do arquivo).
- Fecha no **×**, com **Esc** ou clicando fora.
- O botão **↻ Atualizar dados** baixa o arquivo de novo na hora.

## Arquivo `Payload_Tracking`

Modelo em [`modelo-tracking.json`](modelo-tracking.json). Campos que a extensão usa:

```json
{
  "versao": 1,
  "geradoEm": "2026-11-19T13:43:02-03:00",
  "pedidos": {
    "<ID do pedido>": {
      "status": "", "dataOcorrencia": "", "cidade": "", "dataPrevista": "",
      "autorizacao": "", "assistencia": "Sim | Não"
    }
  }
}
```

Campos extras (ex.: `parceiro`, `totalPedidos`) são ignorados. O ID é comparado sem diferenciar
maiúsculas/minúsculas e sem espaços nas pontas.

### Como a extensão encontra o arquivo

1. Lista a pasta do Drive `PASTA_ID` e procura o arquivo chamado `Payload_Tracking`
   (também aceita `Payload_Tracking.json` / `.txt` e Google Docs com esse nome).
2. Guarda o ID do arquivo encontrado. Se o arquivo for recriado (ID novo), ela procura na pasta de novo.
3. Usa o **login do Google que está no Chrome**. Se houver mais de uma conta logada, ela tenta
   cada uma (até 4) e lembra qual funcionou.

### Compartilhamento (quem usa a extensão)

- Compartilhe a **pasta** (ou o arquivo) como **"Qualquer pessoa da organização com o link" → Leitor**,
  ou com um grupo da empresa.
- Cada usuário precisa estar **logado no Chrome com a conta Google da empresa**.
- A **planilha continua restrita** e não precisa ser compartilhada.
- Recomendado: o script que gera o JSON **atualiza o mesmo arquivo** (em vez de apagar e criar outro)
  e não deixa dois arquivos `Payload_Tracking` na pasta.

## Verificar todas as páginas

Logo abaixo das abas aparece a barra **🔎 Verificar todas as páginas**. Ao clicar, na **aba que
estiver aberta** (ex.: Todos):

1. A extensão vai para a **página 1** e percorre **todas as páginas** da paginação
   (1, 2, 3 … 34), clicando em "próxima página". **Não troca de aba.**
2. Cada pedido é consultado no `Payload_Tracking` e **todos** entram na fila
   ("Encontrado" e "Não encontrado").
3. No fim, volta para a página 1 e **envia a fila para a base na hora**.
   A verificação completa envia **todos** os pedidos que encontrar, mesmo os já enviados
   antes — use-a para refazer a base (ex.: depois de apagar o `Retorno_Extensao_Shopee`).

- A barra mostra o progresso (página X de Y, pedidos lidos, não encontrados) e o resultado da
  última verificação completa.
- O botão vira **⏹ Parar verificação** durante a varredura; o que já foi lido continua na fila.
- Há uma pausa de 0,8 s entre páginas (`PAUSA_ENTRE_PAGINAS_MS`) para não sobrecarregar a Shopee
  (34 páginas levam cerca de 2 a 3 minutos, conforme a velocidade da Shopee).
- Não mexa na tela da Shopee enquanto a verificação roda (ela clica na paginação).

### Leitura dos detalhes de cada pedido

Durante a **verificação completa**, para **cada pedido** a extensão busca a
`DataProtocoloAbertura`:

1. **Consulta direta (padrão, rápida):** faz a mesma consulta que a página do pedido faz —
   `POST /api/v4/seller_center/return/get_progress_bar` com
   `{ "language": "pt-BR", "return_id": "<número do link>", "platform_type": "sc" }` — e usa o
   `timestamp` da etapa `id 10001` ("Comprador solicitou Devolução/ Reembolso"), convertido para
   `dd/mm/aaaa` no horário de Brasília. O `SPC_CDS` é lido da sessão de quem está usando
   (não fica no código). 3 consultas ao mesmo tempo (`API_SIMULTANEAS`).
2. **Reserva (lenta):** se a consulta falhar para um pedido, a extensão abre o link do pedido numa
   página oculta e lê a data na tela. Depois de 3 falhas seguidas da consulta direta, usa só a
   página oculta até o fim da verificação.

- Cada pedido é lido **uma vez**: a data fica guardada no Chrome (a data de abertura não muda).
  Nas próximas verificações só os pedidos novos são consultados.
- A barra mostra "lendo detalhes dos pedidos X de Y".
- Se a data não puder ser lida, o pedido é enviado sem ela e lido de novo na próxima verificação.
- Para desligar essa etapa: `DETALHES_ATIVO: false`; para usar só a página oculta:
  `DETALHES_VIA_API: false` (no `content.js`).

## Retorno para a base (todos os pedidos)

**Todos os pedidos** da tela são informados à base automaticamente — os que estão no
`Payload_Tracking` (`"situacao": "Encontrado"`, com o `statusTracking`) e os que não estão
(`"situacao": "Não encontrado"`):

1. Ao consultar a tela, a extensão coloca na **fila** os pedidos ainda não informados (ou que mudaram).
2. **A cada 10 minutos** (`RETORNO_INTERVALO_MINUTOS`) a fila é enviada ao App da Web
   [`apps-script/retorno-extensao`](../apps-script/retorno-extensao/), que grava o JSON
   **`Retorno_Extensao_Shopee`** na pasta do Drive. O botão **↻ Atualizar dados** também envia a fila na hora.
3. **Cada pedido é enviado uma vez.** Ele só é reenviado se a situação mudar ou depois de
   7 dias (`RETORNO_REENVIO_DIAS`), evitando atualizações repetidas quando vários usuários veem
   os mesmos pedidos.
4. Se um pedido informado como "Não encontrado" depois **aparecer na base**, ele é reenviado com
   `"situacao": "Encontrado"` e o `statusTracking` (o registro é atualizado no arquivo).
5. Se o envio falhar, os pedidos **continuam na fila** e são tentados no próximo ciclo.

Cada pedido enviado:

```json
{
  "pedido": "2610300TGNX7GR",
  "situacao": "Encontrado",
  "statusTracking": "Em trânsito",
  "statusSolicitacao": "Em análise pela Shopee",
  "prazo": "Vence em 6 horas",
  "venceAprox": "2026-11-25T21:30:00-03:00",
  "contestacao": "Prazo final",
  "link": "https://seller.shopee.com.br/portal/sale/return/248397368137061",
  "DataProtocoloAbertura": "01/12/2026"
}
```

| Campo | Origem na tela da Shopee |
|---|---|
| `situacao` | **"Encontrado"** se o pedido está no `Payload_Tracking`; **"Não encontrado"** se não está |
| `statusTracking` | Status de tracking do `Payload_Tracking` (pedidos "Encontrado"); vazio nos "Não encontrado" |
| `statusSolicitacao` | Coluna **Status da solicitação** (só a 1ª linha, sem o texto de ajuda). Sempre enviado |
| `prazo` | Coluna **Ações**, apenas o texto **"Vence em …"** (ex.: "Vence em 6 horas", "Vence em 1 dias"). Vazio quando não há |
| `venceAprox` | Data/hora aproximada do vencimento, calculada no momento da leitura (`prazo` é relativo e fica desatualizado). Vazio quando não há prazo |
| `contestacao` | Coluna **Ações**: **"Prazo final"** quando há "Enviar evidência"; **"Prazo inicial"** quando há "Não foi possível coletar / Tive um problema com o produto coletado"; vazio nos demais casos |
| `link` | Link do pedido na Shopee (o mesmo do bloco do pedido / número do pedido): página da solicitação |
| `DataProtocoloAbertura` | **Detalhes do pedido** (o `link`): data da etapa "Comprador solicitou Devolução/ Reembolso", no formato `dd/mm/aaaa` (sem horário). Vazio até ser lida |

Um pedido só é reenviado quando muda a situação, o status de tracking, o Status da solicitação, a contestação, o link, quando o prazo
aparece/some ou muda de unidade (dias → horas). "Vence em 6 horas" → "5 horas" **não** gera reenvio.
No pop-up de um pedido "Não encontrado" aparece **"📤 Na fila para informar à base"** ou
**"📤 Informado à base em dd/mm, hh:mm"** (e o erro do último envio, se houver).

> A extensão só conhece os pedidos das páginas que os usuários abrem na Shopee.

## Quando o arquivo é baixado

- O arquivo é baixado **uma vez** e reaproveitado por **5 minutos** (`CACHE_MINUTOS`).
  Recarregar a tela, trocar de aba ou de página dentro desse tempo **não** baixa de novo.
- Depois de 5 minutos, a próxima vez que a tela precisar dos dados ela baixa de novo.
- O botão **↻ Atualizar dados** (no pop-up) baixa na hora.
- A cópia fica só na memória do Chrome e é apagada quando o navegador é fechado.

## Instalação ("Carregar sem compactação")

1. Baixe/clone o repositório.
2. Abra `chrome://extensions` e ative o **Modo do desenvolvedor**.
3. Clique em **Carregar sem compactação** e selecione a pasta **`shopee-tracking`**.
4. Abra (ou recarregue) a tela de Retornos e Pedidos cancelados da Shopee.

## Distribuição e atualização (Google Drive "Espelhar arquivos")

**Quem mantém a extensão:** deixa os arquivos desta pasta numa pasta do Drive (ex.: `Extensao_Shopee`,
com o `manifest.json` direto dentro dela) compartilhada como **Leitor**.

**Cada usuário (uma vez):**
1. Drive no navegador → **Compartilhados comigo** → botão direito na pasta → **Organizar →
   Adicionar atalho** → **Meu Drive**.
2. Ícone do Google Drive (perto do relógio) → ⚙️ **Configurações → Preferências** → seção
   **Google Drive** → **Espelhar arquivos** → Salvar. A pasta passa a existir no disco **C:**
   (`C:\Users\<nome>\Meu Drive\Extensao_Shopee`), não só no G:.
3. `chrome://extensions` → **Carregar sem compactação** → escolher a pasta no **C:**.

**Nova versão:**
1. Aumente `"version"` no `manifest.json` e substitua os arquivos na pasta do Drive (copie todos por
   cima, sem apagar e recriar a pasta).
2. O Drive leva os arquivos para o C: de todos. A barra da extensão mostra
   **"🔔 Nova versão X disponível (você está na Y)"** com o botão **Abrir extensões**: o usuário
   clica em **↻** no cartão **Shopee - Status Tracking** e aperta **F5** na Shopee (reiniciar o
   Chrome também atualiza).
3. Se o ↻ for feito com a Shopee aberta, a página avisa *"A extensão foi atualizada. Recarregue a
   página (F5)"*.

A versão em uso aparece no canto da barra (ex.: `v2.10.0`). A checagem é feita ao abrir a tela e
a cada minuto, lendo o `manifest.json` do disco (não usa internet).

> Cuidado: o espelhamento vale para o **Meu Drive inteiro** (ocupa espaço no C:). Pastas dentro de
> **Drives compartilhados** não são espelhadas — mantenha a pasta da extensão no seu **Meu Drive**.

## Configuração

No início do `background.js`:

| Opção | Padrão | Descrição |
|---|---|---|
| `PASTA_ID` | `1Zk2F78ImtNqEDF_pULHe-74qwxaMH2xe` | Pasta do Drive onde está o arquivo |
| `NOME_ARQUIVO` | `Payload_Tracking` | Nome do arquivo na pasta |
| `ARQUIVO_ID` | `1OBbG1ufaCTdb5lSvcuViTQ1UJUvMdobX` | ID do arquivo (do link `.../file/d/<ID>/...`). Usado primeiro; se falhar, a extensão procura pelo nome na pasta |
| `CACHE_MINUTOS` | `5` | Tempo que o arquivo baixado é reaproveitado |
| `CONTAS_GOOGLE` | `[0, 1, 2, 3]` | Contas logadas no Chrome que são tentadas |
| `RETORNO_URL` | URL `/exec` do App da Web | Para onde os pedidos são enviados |
| `RETORNO_INTERVALO_MINUTOS` | `10` | Intervalo de envio da fila |
| `RETORNO_REENVIO_DIAS` | `7` | Prazo para reenviar um pedido já informado |
| `RETORNO_LOTE` | `400` | Pedidos por requisição |

No início do `content.js`: `CAMINHO_TELA` (tela onde a extensão age), os seletores dos blocos e da
paginação, e a varredura:

| Opção | Padrão | Descrição |
|---|---|---|
| `PAUSA_ENTRE_PAGINAS_MS` | `800` | Pausa entre uma página e outra |
| `ESPERA_CARREGAR_MS` | `15000` | Tempo máximo esperando uma página carregar |
| `MAX_PAGINAS` | `500` | Limite de segurança de páginas |
| `DETALHES_ATIVO` | `true` | Lê os detalhes de cada pedido (DataProtocoloAbertura) |
| `DETALHES_VIA_API` | `true` | Usa a consulta direta da Shopee (rápida); `false` = só página oculta |
| `API_SIMULTANEAS` | `3` | Consultas diretas ao mesmo tempo |
| `API_PAUSA_MS` | `150` | Pausa entre consultas |
| `DETALHES_SIMULTANEOS` | `2` | Páginas de pedido abertas ao mesmo tempo (reserva) |
| `DETALHES_TIMEOUT_MS` | `25000` | Tempo máximo para uma página de pedido carregar |
| `DETALHES_GUARDAR_DIAS` | `120` | Por quanto tempo a data lida fica guardada |

## Problemas

- Balão vermelho: clique nele e abra **Detalhes técnicos** no pop-up: aparece cada endereço
  tentado e o que o Google respondeu (ex.: página de login = conta sem acesso). O motivo também
  aparece passando o mouse. Normalmente é o Chrome sem
  login na conta da empresa, ou a pasta/arquivo não compartilhado com essa conta.
- Teste rápido de acesso: com a mesma conta, abra a pasta no Drive pelo link
  `https://drive.google.com/drive/folders/<PASTA_ID>`.
- Console da página (F12 → Console): mensagens iniciadas por `[Tracking Shopee]`.
- Detalhes da leitura do arquivo: `chrome://extensions` → na extensão, clique em
  **service worker** para abrir o console dela.
