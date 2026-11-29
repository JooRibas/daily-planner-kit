# TESTS · Cenários de teste

Cenários em prosa para o agente implementar. Todos correm **contra o armazenamento falso em memória** atrás do adaptador
real (ou da mesma interface), nunca contra os dados reais. Com **relógio congelado** (injetável) no fuso horário
configurado. Objetivo: tudo verde **duas vezes seguidas** antes de cada porta.

## 1. Unitários

### 1.1 Relógio e calendário
1. Às 03:59 o dia lógico ainda é ontem; às 04:00, hoje.
2. Sexta → próximo dia útil = segunda e a etiqueta de Amanhã é «Segunda».
3. Com um feriado na segunda, o próximo dia útil da sexta é terça.
4. Um intervalo de dias livres salta-se como um feriado.
5. Mudança de hora (último domingo de março e de outubro na Europa): o dia lógico e a hora do job estão corretos.
6. Dia útil anterior de uma segunda = sexta (ou antes, se a sexta foi feriado).
7. Vários calendários: é feriado se o for em qualquer deles.
8. Outro fuso horário nas Definições move a mudança de dia e a hora do job.

### 1.2 Regras
9. Classificação: `day=today` → Hoje; `tomorrow` → Amanhã; blocked+follow_up → Delegadas; concluída sem coluna → oculta;
   o resto → Em espera.
10. Decidir: 3 dias em Em espera → sim; 2 → não; agendada → não; sem `waiting_since` usa `created`.
11. Decidir não conta feriados nem dias livres, mas conta fins de semana.
12. Ordem de Em espera: Decidir (mais dias em cima), `due` ascendente, sem data no fim, mais antigas em cima, agendadas no
    fim.
13. Mover para Em espera põe `waiting_since`; sair apaga-o; voltar a mover dentro não o muda.
14. Agendar para hoje → Hoje; para o futuro → sem coluna.
15. Delegar põe blocked, pessoa e seguimento; mover à mão uma delegada para fora de Hoje → `not_started`.
16. MIT única: pôr a MIT de uma data tira-a de outra tarefa com essa data; MIT de amanhã sobre uma delegada → `not_started`.
17. Concluir põe `completed_on` = dia lógico (também às 02:00 do dia seguinte); reabrir apaga-o.
18. Fechar o dia: pendentes de Hoje → Em espera (delegadas → Delegadas) com `postponed + 1`; concluídas não se tocam.

### 1.3 Job noturno
19. Cada passo a, b, c, d, e, f em separado com uma fotografia de tarefas preparada.
20. Passo a só se o dia não foi fechado; anota `carried`.
21. Passo c na segunda apanha o `due` de sábado e domingo; o vencido desde a quinta anterior **não** sobe.
22. Passo d na segunda apanha os seguimentos do fim de semana.
23. Passo f na sexta mete em Amanhã o agendado para segunda; não mete delegadas; mete as que têm `day = waiting`.
24. Passo r: `workday`, `weekly` (dia X), `monthly` (dia 31 num mês de 30 → dia 30; fevereiro); não duplica se a anterior
    continuar aberta; não duplica numa nova tentativa.
25. Passo h põe `completed_on` nas concluídas à mão (Notion/AppFlowy).
26. Idempotência: executar o job duas vezes deixa o mesmo.
27. Retoma: uma falha no passo c → a nova tentativa continua a partir de c.
28. Pôr-se em dia: arranque às 09:00 executa o dia; às 12:01 marca-o `expired`.
29. Primeira instalação: não executa no dia da instalação.
30. Fins de semana e feriados: não há job.
31. Novas tentativas: 5, 5, 5, 15, 15, 30, 30… min; 30 se o armazenamento responder 4xx.
32. `--rerun-today` refaz o dia depois das 12:00.

### 1.4 API
33. Sem autenticação → 403; token/JWT com `aud`, `iss` ou assinatura errados → 403; utilizador fora da lista → 403; sem
    conseguir descarregar chaves → 503.
34. POST sem `Content-Type: application/json` ou de outra origem → 403 (CSRF).
35. Validações: título > 500, nome > 100, data fora do intervalo, esforço inválido, `op` desconhecida, id de outra base → 400.
36. `close` com uma data que já não é o dia lógico → 409; com a data certa → move e guarda `closed`.
37. `close` relê cada tarefa antes de a mover (o armazenamento falso devolve uma consulta desatualizada).
38. `close/start` mete em Amanhã o que vence no próximo dia útil só uma vez por tarefa e dia.
39. `batch`: ações por ordem, uma que falha não impede as outras; uma criação com `tmp` e ações que a referenciam.
40. Criar não se repete após timeout/5xx; repete-se após 429.
41. Duas `mit` simultâneas para a mesma data → fica só uma.
42. Armazenamento em baixo → 502 e `/health` = `error`; `/livez` continua `ok`.
43. Cabeçalhos de segurança e `Cache-Control: no-store` em todas as respostas de `/api`.
44. Histórico: 4 e 2 semanas; fim de semana na sexta; MIT assinalada; Próximas com agendadas, delegadas (dia de volta),
    Amanhã e Pendente de hoje; «Arrastadas» com `postponed ≥ 3`.
45. Definições: fuso inválido, país inexistente, intervalo > 92 dias → 400; ficheiro corrompido → valores por omissão.

### 1.5 Privacidade
46. `/api/events` descarta campos fora da lista e valores demasiado longos; `ev` inválido ignora-se; > 200 eventos → 400.
47. Nenhum log contém títulos, notas, nomes nem tokens (capturar logs num teste que cria, edita e delega uma tarefa com um
    título sentinela e procurá-lo).
48. Retenção: ficheiros de eventos com mais de 6 meses são apagados.

### 1.6 Adaptador
49. Tradução ida e volta de cada tipo de campo (select, data, texto, número, relação).
50. Filtros suportados e ordem.
51. 429 com `Retry-After` respeitado; 5xx com nova tentativa; erro comum `StoreError`.
52. (AppFlowy) arquivar em vez de apagar; relação só ao criar. (SQLite) migrações desde zero e desde a versão anterior.

## 2. E2E (navegador real)

Com Playwright em dois perfis: **iPhone** (WebKit, 390×844, tátil) e **PC** (Chromium, 1280×800). A app arranca em modo
de teste com o armazenamento falso, umas rotas de controlo só de teste (`/_ctl/seed`, `/_ctl/fail`, `/_ctl/pages`) e
chaves de autenticação de teste. Capturas de ecrã de cada cenário em ambos os perfis.

1. Abrir Hoje: MIT, Programadas, Resto, secções recolhíveis com os seus resumos.
2. Adicionar rápido com Enter → aparece em Em espera; o campo fica vazio e com foco. Botão «Hoje» → aparece em Hoje.
3. Concluir com a caixa e anular em 2 s → nada chega ao armazenamento.
4. Concluir e esperar → chega; recarregar → continua concluída.
5. Mover pelo menu para Amanhã; o separador Amanhã mostra-a.
6. Arrastar de Em espera para Hoje (PC com rato; iPhone mantendo premido).
7. Botão «Hoje» num cartão de Em espera.
8. Decidir: tarefa com 4 dias → sinal; «Fazer» passa-a para Amanhã.
9. Agendar para daqui a 3 dias → sai de Em espera e aparece em «Delegadas e agendadas».
10. Delegar → secção com a pessoa e a data.
11. MIT: escolher uma, escolher outra para a mesma data → só uma.
12. Editar título e data → o cartão não muda de coluna.
13. Apagar pede um segundo toque; depois dele, desaparece e o armazenamento tem-na arquivada.
14. Ação sobre uma tarefa acabada de criar antes de existir no armazenamento → aplica-se à real.
15. Falha do armazenamento (`/_ctl/fail`) → o cartão volta e aparece um aviso de uma linha.
16. Esconder a página com alterações pendentes → chega um lote ordenado; ao voltar, o estado coincide.
17. Recarga periódica sem perder o escrito no campo.
18. Fechar o dia completo (telemóvel em 3 passos; PC em três colunas): pendente para Em espera, MIT de amanhã, ecrã final.
19. Fechar com o dia lógico já mudado → aviso e volta a Hoje.
20. «Para começar» aparece com Hoje vazio e desaparece ao passar uma tarefa para Hoje; não aparece com o dia fechado.
21. Aviso «Não fechaste o dia anterior»: Trazer para Hoje / Deixá-las em Em espera (lembrado).
22. Inbox → tarefa: cria em Em espera ligada; a nota fica.
23. Histórico: 4 ↔ 2 semanas (lembrado); Próximas; no telemóvel, Próximas em cima.
24. Definições: mudar fuso, acrescentar calendário e dias livres, repetitiva; refletem-se no quadro.
25. Atalhos H, M, N, C, I no PC; não atuam enquanto se escreve.
26. Acessibilidade: navegação só com teclado, foco visível, foco devolvido após cada ação, região viva anuncia, sem erros
    do axe-core.
27. Tema claro/escuro e contraste da paleta escolhida.
28. iPhone: aviso «Tem-na como app» e «Entendido» esconde-o para sempre.
29. Registo de uso: o lote enviado para `/api/events` não contém o título sentinela nem ids.
30. Sem erros na consola do navegador e sem pedidos a domínios externos (CSP).

## 3. Teste manual (piloto)

Nos dispositivos reais do utilizador: iniciar sessão, instalar no ecrã principal, arrastar no iPhone real, um ciclo
completo de fechar o dia e verificar na manhã seguinte que o job moveu o esperado.
