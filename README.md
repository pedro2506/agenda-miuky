# Agenda Miuky

Aplicativo web progressivo (PWA) desenvolvido para o **controle interno do Hotel & Day Care Pet Miuky**. O sistema é de uso exclusivo dos donos do hotel e centraliza reservas, pets, tutores, calendário, disponibilidade e notificações em uma única interface.

> Este projeto foi criado para atender à operação interna do hotel. Ele não é uma plataforma pública de reservas e não recebe cadastros ou solicitações de clientes.

## Problema resolvido

A rotina de um hotel pet envolve acompanhar entradas, saídas, ocupação, dados dos pets e dos tutores, disponibilidade da agenda e alterações feitas em mais de um celular. O Agenda Miuky substitui controles dispersos por um sistema web instalável, sincronizado e acessível pelo celular.

## Principais funcionalidades

- **Home operacional:** visão do dia, pets presentes, criação de reserva e registro de saída.
- **Reservas:** hospedagem e day care com pet, tutor, porte, entrada, saída, valores, observações e saída em aberto quando necessário.
- **Cadastro de pets:** registros reutilizáveis e vinculados aos respectivos tutores.
- **Cadastro de tutores:** dados centralizados para uso nas reservas.
- **Calendário:** visualização da ocupação e da movimentação por dia.
- **Disponibilidade:** organização dos períodos de atendimento na agenda.
- **Sincronização entre aparelhos:** alterações salvas aparecem para o outro aparelho ao atualizar o aplicativo.
- **Instalação como aplicativo:** manifesto e service worker permitem adicionar o sistema à tela inicial do celular.
- **Autenticação:** acesso protegido por e-mail e senha.
- **Notificações push:** avisos instantâneos e programados diretamente nos celulares autorizados.

## Notificações

O sistema utiliza **Web Push** para manter os aparelhos autorizados alinhados sem depender de consulta manual constante ao aplicativo.

### Avisos instantâneos

Quando uma ação é realizada em um aparelho, o outro recebe uma notificação:

- nova reserva;
- reserva editada;
- saída registrada.

Como o acesso é compartilhado, o sistema identifica o aparelho de origem pelo endpoint da inscrição push. Dessa forma, quem realizou a alteração não recebe o próprio aviso, enquanto o outro aparelho é notificado.

Ao tocar em um aviso instantâneo, o aplicativo abre diretamente na reserva correspondente.

### Avisos programados

Um serviço separado executa tarefas agendadas e envia notificações nos horários definidos para a rotina do hotel:

| Horário | Finalidade |
| --- | --- |
| 7h30 | Resumo da manhã com entradas, saídas e ocupação |
| 11h30 | Lembrete próximo ao encerramento da diária |
| 12h | Registro de ocorrência quando a retirada ainda não foi confirmada |
| 16h30 | Lembrete próximo ao período adicional noturno |
| 17h | Registro de ocorrência do adicional noturno quando aplicável |

Ao tocar em um aviso programado, o aplicativo abre diretamente na área de reservas.

Reservas com retirada já registrada são desconsideradas nos lembretes e nas ocorrências posteriores.

### Estado da ativação

Ao reabrir ou atualizar o aplicativo, o sistema verifica a permissão e a inscrição push existentes, ressincroniza o aparelho e mantém o estado de notificações ativadas sem exigir uma nova configuração manual.

## Regras de negócio contempladas

- Atendimento voltado exclusivamente para cães.
- Controle de ocupação por porte.
- Hospedagem e day care como tipos distintos de serviço.
- Contagem de diárias incluindo entrada e saída.
- Registro de valores combinados e condições especiais por reserva.
- Diferenciação entre saída prevista e retirada efetivamente registrada.
- Tratamento de permanência após o horário regular por meio de ocorrências operacionais.
- Organização da disponibilidade da agenda.
- Reservas com saída ainda não definida.

Os valores comerciais e demais parâmetros internos são tratados como configuração operacional do hotel e não são expostos neste documento.

## Arquitetura

```text
Aparelhos autorizados
          │
          ▼
Agenda Miuky (PWA)
Cloudflare Worker
          │
          ├──────────────► Supabase
          │                autenticação e banco de dados
          │
          └──────────────► Serviço de notificações
                           Cloudflare Worker separado
                                      │
                                      ├─ eventos instantâneos
                                      └─ tarefas agendadas
```

### Tecnologias utilizadas

- HTML, CSS e JavaScript;
- Progressive Web App (PWA);
- Service Worker;
- Web Push com VAPID;
- Supabase Auth;
- Supabase REST API;
- PostgreSQL por meio do Supabase;
- Cloudflare Workers;
- Cloudflare Cron Triggers.

## Modelo de dados

As principais entidades do sistema são:

- `reservas` — serviços, períodos, valores, observações e retirada;
- `pets` — cadastro dos animais atendidos;
- `tutores` — cadastro dos responsáveis;
- registros de disponibilidade da agenda;
- `push_subscriptions` — inscrições de notificação dos aparelhos autorizados.

Uma view de ocupação apoia a consulta dos pets presentes no dia.

A reserva possui um campo específico para registrar a retirada real. Essa separação entre previsão e ocorrência permite que os avisos programados considerem apenas pets que ainda permanecem no hotel.

## Fluxo das notificações instantâneas

1. Uma reserva é criada, editada ou tem sua saída registrada.
2. A alteração é salva no banco de dados.
3. O aplicativo envia o evento ao serviço de notificações.
4. O serviço valida a sessão do usuário.
5. O aparelho que originou a ação é identificado e excluído da lista de destinatários.
6. Os demais aparelhos autorizados recebem a notificação.
7. O destino da reserva acompanha o aviso, permitindo abertura direta ao tocar na notificação.
8. Inscrições push expiradas ou inválidas são removidas automaticamente.

A notificação é uma etapa posterior ao salvamento. Portanto, uma eventual falha no envio do aviso não impede o registro da reserva.

## Fluxo dos avisos programados

1. O agendador dispara o serviço no horário configurado.
2. O serviço identifica a tarefa correspondente ao agendamento recebido.
3. As reservas são consultadas no banco de dados.
4. Pets com retirada já registrada são ignorados quando a regra exige.
5. O conteúdo do resumo, lembrete ou ocorrência é montado.
6. A notificação é enviada aos aparelhos autorizados.
7. O toque no aviso direciona o usuário para a área de reservas.

## Segurança e privacidade

- O aplicativo é restrito ao uso interno dos donos do hotel.
- O acesso exige autenticação.
- As inscrições push utilizam controle de acesso no banco de dados.
- O serviço de notificações valida a sessão antes de aceitar eventos instantâneos.
- Chaves privadas e credenciais administrativas ficam armazenadas como segredos no ambiente de execução.
- Nenhum segredo é versionado neste repositório.
- Dados pessoais, contatos e informações operacionais dos clientes não fazem parte da documentação pública do projeto.

## Estrutura do repositório

- `index.html` — interface, estilos e lógica principal do aplicativo;
- `sw.js` — cache do PWA, recebimento de notificações e navegação a partir dos avisos;
- `manifest.json` — configurações de instalação do aplicativo;
- `icon-192.png` e `icon-512.png` — ícones utilizados pelo PWA.

O serviço responsável pelo disparo das notificações é executado em um Worker separado e não está incluído nos arquivos deste repositório.

## Configuração do ambiente

O serviço de notificações depende das seguintes variáveis e segredos configurados no ambiente de execução:

- `SUPABASE_URL`;
- `SUPABASE_PUBLISHABLE_KEY`;
- `SUPABASE_SERVICE_KEY` — segredo;
- `VAPID_PUBLIC_KEY`;
- `VAPID_PRIVATE_KEY` — segredo;
- `VAPID_SUBJECT`.

Os valores reais não devem ser registrados no código-fonte ou neste documento.

## Implantação

O aplicativo é publicado por meio do Cloudflare Workers. Após uma nova versão ser enviada ao repositório, a publicação deve ser conferida no ambiente antes de ser considerada concluída.

Como o aplicativo utiliza service worker, a primeira abertura após uma atualização pode apresentar temporariamente a versão armazenada em cache enquanto a nova é baixada. Fechar, reabrir ou atualizar o aplicativo conclui a transição.

## Execução local

Sirva a pasta do projeto com um servidor HTTP local e abra o endereço no navegador.

Para validar instalação, service worker e notificações push, utilize um ambiente HTTPS e um navegador compatível com PWA e Web Push. O funcionamento completo também depende da configuração do Supabase e do serviço separado de notificações.

## Validações realizadas

- Ativação das notificações em aparelhos autorizados;
- envio de aviso instantâneo após edição de reserva;
- recebimento do aviso pelo outro aparelho;
- teste nos dois sentidos entre os aparelhos;
- persistência visual do estado de notificações ativadas ao reabrir o aplicativo;
- abertura direta da reserva ao tocar na notificação;
- conferência da versão do service worker no ambiente publicado;
- sincronização das reservas entre aparelhos após atualização.

## Evoluções previstas

- Fluxo de cancelamento de reserva dentro do aplicativo;
- aviso instantâneo de cancelamento;
- acompanhamento contínuo dos avisos programados em operação real;
- versionamento do serviço de notificações junto ao projeto;
- atualização da interface em tempo real, sem depender de recarregamento manual.

## Uso interno

O Agenda Miuky é uma ferramenta de controle interno do Hotel & Day Care Pet Miuky, destinada exclusivamente aos donos do hotel. O repositório documenta a solução técnica desenvolvida para essa operação, sem disponibilizar acesso público ao sistema ou aos seus dados.
