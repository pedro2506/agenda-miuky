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

## Autor

Pedro Miranda — projeto criado para a operação real do Hotel & Day Care Pet Miuky.
