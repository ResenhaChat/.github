# Roadmap

| Fase | Conteúdo | Status |
|---|---|---|
| 1 | Cadastro e login, canal Geral, mensagens em tempo real, presença, "digitando…", não lidas, perfil | ✅ Entregue |
| 1.5 | Visual próprio, app instalável (PWA), notificações push e locais | ✅ Entregue |
| 2 | Conversas privadas, grupos, canais públicos, papéis (dono/admin), avisos do sistema; fixar, silenciar e arquivar | ✅ Entregue |
| 3 | Foto de perfil e de grupo, fotos, vídeos, arquivos, áudio gravado e visualização única; limpeza de uploads órfãos | ✅ Entregue |
| 4 | Responder, editar, apagar para todos, reações, ticks de leitura, indicador de atividade (digitando, gravando áudio, enviando mídia), menções, busca, mensagens fixadas, prévia de links, link de convite para grupo; Enter envia e Shift+Enter quebra linha | Planejada |
| 5 | Privacidade (quem vê online, visto por último, foto, recado), bloqueio, sessões ativas | Planejada |
| 6 | Deploy automatizado no BTP e moderação | Planejada |
| 7 | Ligação de áudio e vídeo, chamadas em grupo e compartilhamento de tela | Planejada |

## Fase 4 em andamento
- Menções `@usuario` e `@todos` (só admins), com selo "@" e aviso mesmo em conversa silenciada; busca de mensagens na conversa e em todas, pulando até a mensagem.
- Mensagens fixadas no topo (até 3 por conversa) e prévia de links gerada pelo servidor, que pode ser recusada antes de enviar ou removida depois.
- Reações com emoji (uma por pessoa, seletor completo) e ticks de enviada, entregue e lida, com "Informações" da mensagem.
- Apagar para todos (quem enviou, ou dono/admin do grupo/canal) e encaminhar para até 5 conversas, com rótulo "Encaminhada".
- Responder com citação e editar mensagem (até 15 min após o envio, só quem enviou; texto ou legenda), pelo menu da mensagem (botão, clique direito ou toque longo).
- Indicador de atividade entregue: "digitando…", "gravando áudio" e "enviando mídia" no cabeçalho e na lista de conversas.
- Enter envia a mensagem e Shift+Enter quebra linha, também no celular (tecla "Enviar" no teclado virtual).
- Link de convite para grupo entregue: token com hash, validade, limite de usos, revogação, prévia disponível a qualquer usuário autenticado, entrada idempotente e retorno ao convite após o login.

## Correções recentes
- Celular: voltar a partir de um link direto de conversa (`#/c/<id>`) agora leva à lista de conversas; a seta da tela substitui a conversa no histórico.
- Sair de um grupo (inclusive como dono ou admin) ou ser removido fecha a conversa sem erro (evento `conversation.left`).
- Links no texto das mensagens ficam clicáveis.

Ideias: enquetes, figurinhas/GIF, mensagens temporárias, status do dia, "café?" (chamada rápida para pausa).
