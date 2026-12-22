# Agenda Miuky

Aplicativo web (PWA) para a operação do **Hotel & Day Care Pet Miuky**. Ele centraliza reservas, pets, tutores, calendário, bloqueios e notificações nos celulares da equipe.

Site publicado: https://agenda-miuky.t3pedropaulo.workers.dev

## O que o app faz

- **Home:** visão do dia, pets no hotel agora, nova reserva, registro de saída e ativação das notificações do celular.
- **Reservas:** criação e edição de hospedagem e day care, com pet, tutor, porte, entrada, saída, valores e observações.
- **Pets e tutores:** cadastros separados e reutilizáveis nas reservas.
- **Calendário:** ocupação e movimentação por dia.
- **Bloqueios:** registro de períodos bloqueados na agenda.
- **Sincronização:** uma reserva criada ou alterada em um celular aparece para o outro ao atualizar o app.
- **Instalação como app:** manifesto e service worker permitem instalar o Agenda Miuky na tela inicial do celular.

## Notificações

As notificações usam **Web Push** e funcionam nos celulares de Pedro e Agda.

### Avisos instantâneos

Quando um deles faz uma ação, o outro celular recebe o aviso:

- reserva nova;
- reserva editada;
- saída registrada.

Como os dois usam o mesmo login no app, o sistema identifica o celular que fez a ação pelo endpoint da inscrição push. Assim, quem fez a alteração não recebe o próprio aviso e o outro aparelho é avisado.

Ao tocar em um aviso instantâneo, o app abre **direto na reserva avisada**, sem cair na Home.

O botão de notificações também reconhece uma permissão já concedida. Ao reabrir ou atualizar o app, ele ressincroniza o celular e volta a mostrar **“Notificações ativadas neste celular ✓”**, sem exigir um novo clique.

### Avisos por horário

Um robô separado envia os avisos agendados para os dois celulares, no horário de Brasília:

| Horário | Aviso |
| --- | --- |
| 7h30 | Resumo da manhã: entradas, saídas e quantos pets estão na casa |
| 11h30 | Lembrete de que a diária termina às 12h |
| 12h | Ocorrência de meia diária por pet, se a retirada ainda não foi registrada |
| 16h30 | Lembrete de que depois das 17h entra o adicional noturno |
| 17h | Ocorrência do adicional noturno, se a retirada ainda não foi registrada |

Ao tocar em um aviso por horário, o app abre direto na aba **Reservas**.

Reservas cuja saída já foi registrada não geram lembrete nem ocorrência depois da retirada.

> O aviso de cancelamento já foi previsto no robô, mas ainda depende da criação do fluxo de cancelar reserva dentro do app.

## Regras operacionais registradas

- Atendimento somente para cães.
- Capacidade: **15 vagas para porte P** na casa e **8 vagas nas baias para portes M e G juntos**.
- Hospedagem: **R$ 50,00/dia para P** e **R$ 55,00/dia para M/G**.
- Day care: **R$ 40,00/dia para P** e **R$ 44,00/dia para M/G**.
- A contagem de diárias inclui o dia da entrada e o dia da saída.
- A entrada normalmente acontece às **8h**.
- A última diária inclui retirada até **12h**.
- Retirada depois das 12h e até 17h cobra **meia diária por pet**: R$ 25,00 para P e R$ 27,50 para M/G.
- Retirada depois das 17h cobra **adicional noturno de R$ 30,00**, independente do porte.
- Valores combinados e diárias especiais podem ser registrados na própria reserva, sem alterar a tabela geral.

## Arquitetura

```text
Celulares de Pedro e Agda
          │
          ▼
Agenda Miuky (PWA)
Cloudflare Worker: agenda-miuky
          │
          ├──────────────► Supabase
          │                Auth + banco de dados
          │
          └──────────────► Robô de notificações
                           Cloudflare Worker: agenda-miuky-notificacoes
                                      │
                                      ├─ avisos instantâneos
                                      └─ cron dos avisos por horário
```

### Tecnologias

- HTML, CSS e JavaScript puro;
- PWA com `manifest.json` e `sw.js`;
- Supabase Auth e REST;
- Cloudflare Workers para o site e para o robô de notificações;
- Web Push com VAPID;
- Cron Triggers do Cloudflare para os avisos agendados.

### Banco de dados

O Supabase guarda os dados operacionais nas tabelas:

- `reservas`;
- `pets`;
- `tutores`;
- `bloqueios`;
- `push_subscriptions`, com as inscrições de notificação de cada celular.

A view `v_ocupacao_hoje` apoia a visão de ocupação.

A tabela `reservas` também possui `retirado_em`, que diferencia a **saída prevista** da **retirada real**. É essa marca que impede lembretes e ocorrências depois que o pet já foi embora.

## Estrutura deste repositório

- `index.html` — aplicativo completo em um único arquivo: telas, estilos e lógica;
- `sw.js` — cache do PWA, recebimento das notificações e abertura da reserva ou aba indicada pelo aviso;
- `manifest.json` — dados de instalação do PWA;
- `icon-192.png` e `icon-512.png` — ícones do aplicativo.

O código do robô `agenda-miuky-notificacoes` roda em um Worker separado no Cloudflare e não faz parte dos arquivos publicados deste repositório.

## Configuração das notificações

O robô usa estas variáveis e segredos no Cloudflare. Os valores reais não ficam no repositório:

- `SUPABASE_URL`;
- `SUPABASE_PUBLISHABLE_KEY`;
- `SUPABASE_SERVICE_KEY` — segredo;
- `VAPID_PUBLIC_KEY`;
- `VAPID_PRIVATE_KEY` — segredo;
- `VAPID_SUBJECT`.

Os cinco cron triggers do robô são cadastrados em UTC e correspondem a 7h30, 11h30, 12h, 16h30 e 17h no horário de Brasília.

## Publicação

Depois de um push neste repositório, confira o site ao vivo antes de considerar a versão publicada. Na operação atual, pode ser necessário abrir o projeto `agenda-miuky` no Cloudflare e clicar em **“compilar novamente”** para o site pegar a versão nova.

Quando o service worker muda, a primeira abertura no celular pode ainda mostrar a versão guardada enquanto a nova é baixada. Fechar, reabrir ou atualizar o app resolve.

## Como executar localmente

Sirva a pasta com um servidor local, por exemplo o Live Server, e abra o endereço no navegador. Para testar instalação e notificações, use o site publicado em HTTPS e um navegador compatível com PWA e Web Push.

## Como as notificações funcionam por dentro

### Ativação em um celular

1. A pessoa entra no Agenda Miuky e toca em **“Ativar notificações neste celular”** na Home.
2. O navegador pede permissão para mostrar notificações.
3. Com a permissão concedida, o service worker cria uma inscrição Web Push usando a chave pública VAPID.
4. O app grava ou atualiza essa inscrição em `push_subscriptions`, usando o endpoint como identificador único do aparelho.
5. O botão passa a mostrar **“Notificações ativadas neste celular ✓”**.
6. Nas próximas aberturas, o app confere a permissão e a inscrição existentes, ressincroniza o aparelho com o banco e mantém o botão no estado ativado.

### Aviso instantâneo

1. Pedro ou Agda cria uma reserva, edita uma reserva ou registra uma saída.
2. Depois de salvar no Supabase, o app chama `POST /api/notificar` no Worker `agenda-miuky-notificacoes`.
3. A chamada leva o token da sessão, o tipo do evento, o identificador da reserva e o endpoint do celular que fez a ação.
4. O robô valida o usuário no Supabase Auth.
5. O robô busca as inscrições em `push_subscriptions` e exclui somente o endpoint de origem.
6. Os demais celulares recebem o Web Push, mesmo usando o mesmo login.
7. O payload leva o destino da reserva; ao tocar, o service worker abre ou foca o app e a tela daquela reserva aparece direto.
8. Se um serviço de push responder que uma inscrição expirou ou não existe mais, o robô remove essa inscrição do banco.

Se a chamada ao robô falhar, a reserva continua salva: o aviso é uma etapa posterior e não bloqueia o uso do app.

### Aviso por horário

1. O Cloudflare dispara o Worker pelo cron correspondente.
2. O robô identifica a tarefa pelo cron recebido, não apenas pelo relógio do momento da execução. Isso evita trocar a tarefa se houver um pequeno atraso.
3. Ele consulta as reservas no Supabase e ignora pets cuja retirada real já foi registrada em `retirado_em`.
4. Monta o resumo, lembrete ou ocorrência conforme o horário.
5. Envia o aviso para todos os celulares inscritos.
6. Ao tocar, o app abre na aba **Reservas**.

### Segurança

- O login do app é feito pelo Supabase Auth.
- A tabela `push_subscriptions` usa Row Level Security: um usuário autenticado só acessa os próprios registros.
- O robô valida o token recebido antes de aceitar um aviso instantâneo.
- As chaves privadas VAPID e a chave secreta do Supabase ficam somente como segredos criptografados no Cloudflare.
- Nenhum segredo deve ser colocado neste repositório, no `index.html` ou no `sw.js`.
- A chave pública VAPID pode ficar no app porque ela serve apenas para criar a inscrição push no navegador.

## Histórico da implantação das notificações

Em **22/12/2026**, as notificações foram implantadas e testadas em etapas:

1. Criação da tabela `push_subscriptions` no Supabase.
2. Criação da coluna `reservas.retirado_em` para marcar a retirada real.
3. Publicação do botão de ativação e dos eventos de reserva nova, edição e saída registrada.
4. Criação do Worker separado `agenda-miuky-notificacoes`.
5. Cadastro das variáveis públicas e dos segredos do Supabase e do VAPID.
6. Cadastro dos cinco cron triggers dos avisos por horário.
7. Ativação das notificações nos celulares de Pedro e Agda.
8. Correção para o login compartilhado: o aviso exclui o celular de origem pelo endpoint, não todos os aparelhos do mesmo usuário.
9. Correção do botão para reconhecer a permissão existente ao reabrir o app.
10. Correção do clique para abrir direto a reserva avisada, em vez da Home.

### Testes já realizados

- Pedro editou uma reserva e Agda recebeu o aviso instantâneo.
- Agda editou a mesma reserva e Pedro recebeu o aviso instantâneo.
- Depois de atualizar o app, o botão voltou sozinho para o estado **“Notificações ativadas neste celular ✓”**.
- Agda tocou em uma notificação nova e o app abriu direto na reserva avisada.
- A versão v7 do service worker foi conferida no site publicado.

### Validação ainda pendente

- Observar o primeiro resumo agendado das **7h30** chegando aos dois celulares.
- Observar os demais avisos por horário em situações reais de entrada, saída e atraso.
- Criar o fluxo de cancelamento de reserva no app para liberar o aviso de cancelamento já previsto no robô.

## Solução de problemas

### O botão voltou para “Ativar notificações”

Atualize ou reabra o app uma vez. Se a permissão já estiver concedida, ele deve ressincronizar e mostrar o estado ativado. Se continuar pedindo ativação, confira nas configurações do navegador se as notificações do site estão permitidas.

### A alteração foi salva, mas o outro celular não avisou

Confira, nesta ordem:

1. o outro celular está com as notificações ativadas no app;
2. a permissão de notificações do navegador continua concedida;
3. os dois celulares abriram a versão mais recente do app;
4. o Worker `agenda-miuky-notificacoes` está publicado;
5. as variáveis e os segredos do robô continuam cadastrados no Cloudflare.

### O clique abriu a Home

Isso indica versão antiga do app, do service worker ou do robô. Atualize o app nos dois celulares e confirme que o Worker de notificações está com a versão que envia o destino da reserva.

### O site não pegou a versão nova depois do push

Confira o `sw.js` publicado. Se a versão nova não estiver no ar, abra o projeto `agenda-miuky` no Cloudflare e clique em **“compilar novamente”**. Depois feche, reabra ou atualize o app no celular.

## Limitações atuais

- Ainda não existe botão ou fluxo de cancelar/excluir reserva no app.
- O código do robô de notificações está publicado em um Worker separado e não está versionado neste repositório.
- A sincronização entre celulares aparece ao atualizar o app; ela não é uma atualização em tempo real da tela já aberta.
- Os avisos por horário dependem dos cron triggers e das inscrições push continuarem ativos no Cloudflare e nos celulares.

## Autor

Pedro Miranda — projeto criado para a operação real do Hotel & Day Care Pet Miuky.
