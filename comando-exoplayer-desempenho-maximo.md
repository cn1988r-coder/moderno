COMANDO DO PLAYER - EXOPLAYER DESEMPENHO MAXIMO
O que escrever la, para o agente do player

Quero o ExoPlayer com desempenho maximo, extrair ao maximo do ExoPlayer, com sobra. AndroidX Media3 ExoPlayer atual, para Android TV. So o agente do player mexe nisso.

BUFFER COM RESERVA, AUTOMATICO
1. Buffer na frente, com reserva de no minimo 120 segundos a frente do ponto que esta tocando, sempre que o conteudo permitir.
2. Configurar o LoadControl para isso: maxBufferMs de pelo menos 120000, minBufferMs alto o bastante para nao esvaziar, bufferForPlaybackMs curto para comecar rapido, bufferForPlaybackAfterRebufferMs curto para voltar rapido se parar.
3. A internet e de 200 mega dos dois lados, entao tem sobra para encher esse buffer sem pesar. Usar essa sobra, nao economizar buffer.
4. Buffer totalmente automatico. O cliente nao mexe em buffer, nao escolhe nada.

QUALIDADE TOTALMENTE AUTOMATICA
5. Nao precisa menu de SD, HD e Full HD. Nao criar escolha manual de qualidade para o cliente.
6. O ExoPlayer aplica tudo automatico: ele mede a internet na hora e sobe para a melhor qualidade que aguenta, e desce sozinho se a internet cair, sem travar.
7. Por que nao pode ser manual: se o cliente escolher Full HD na mao e a internet oscilar, trava. Se escolher SD, fica feio a toa, mesmo com 200 mega. No automatico, o ExoPlayer acerta sozinho, usa a sobra dos 200 mega, mantem os 120 segundos de reserva e o cliente so da play. Por isso nao dizer que e so o player comum: e o ExoPlayer configurado no maximo, com buffer grande e qualidade automatica.
8. Preferir sempre a maior qualidade disponivel que a TV e a internet aguentarem, sem travar. Decodificacao por hardware da TV, nada pesado por software.

INTERFACE CONTINUA IGUAL
9. Video em tela cheia atras. Controles padrao do ExoPlayer escondidos. Na tela, so o nosso retangulo chumbo embaixo, barra azul fina, nome e informacoes a esquerda, play azul bonito no centro, relogio com data e dia da semana a direita, sem marca no player.
10. Controle remoto: OK play e pause, esquerda e direita avancam e voltam, voltar sai. Nada de celular.

Fazer, testar com um video, mostrar o buffer enchendo ate a reserva e a qualidade subindo sozinha, e parar para eu aprovar. Se travar, entrar em loop ou ficar mais de 15 minutos sem mostrar progresso, parar e me avisar.

---
Documento "Comando ExoPlayer desempenho máximo", da Muse do WhatsApp, repassado pelo Carlos em 25 dez 2026, 07:20. Guardado na íntegra.
