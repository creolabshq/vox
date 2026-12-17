# Quelles opérations un client externe peut-il réellement demander à T3 Code ?

17 décembre 2026 · Lecture des sources [`cde9d54`](https://github.com/pingdotgg/t3code/commit/cde9d54ffd2fe7911a3188dfa38524e25f4a678c) et du tag [v0.1.16](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16) (`64fe9a6`). Aucun essai sur une installation.

**MCP permet de [piloter plusieurs threads][public] et de [répondre aux questions structurées][questions-tag].** Le [flux public][evenements] signale les approbations d’outil. Aucun outil MCP identifié ne permet de les accepter ou de les refuser. Le [texte se relit par pages][lecture].

## Accès et opérations

Le [guide officiel](https://t3.codes/docs/outside-agents) documente `/mcp` en HTTPS ou sur `localhost`, avec OAuth révocable (30 jours), en lecture seule ou avec un plafond de permissions. Les assistants cloud nécessitent T3 Connect. Le serveur impose [PKCE S256 et un retour HTTPS ou HTTP sur l’interface de bouclage][oauth]. Sur `/mcp`, il [refuse les requêtes portant un en-tête `Origin`][origine] (403). Tester sur téléphone la connexion, la révocation et le [refus au-dessus du plafond][plafond].

La v0.1.16 contient déjà les outils de [gestion des threads][outils-tag], de [création][creation-tag] et de [réponse][questions-tag]. Les détails ci-dessous viennent de `cde9d54`. Vérifier les outils exposés sur la version déployée.

| Opération | Appel et limite | Essai isolé |
| --- | --- | --- |
| Lister et ouvrir | [`t3_project_list`][projets] → `projects[].id` → [`projectId`][id-projet] de [`t3_thread_list`][threads], ou `allProjects: true`. Paginer avec `cursor` et `nextCursor`. Adresser le `threadId` dans son [environnement][cible] (`environmentId` si lié). Le [`link`][ouvrir] ouvre l’application ou le navigateur. | Rouvrir deux homonymes de projets différents après pagination. |
| Lire l’état | [`orchestrator_capabilities`][catalogue] liste modèles et [contraintes][contraintes]. [`t3_thread_read`][detail] donne `providerInstanceId`, `model`, `status`, `activeRunId` et `latestRunId`. [`recentRuns`][recents] distingue [modèle demandé et `executedModel` éventuel][runs]. | Changer le modèle du prochain tour avec [`t3_thread_configure`][configuration] pendant un tour actif. |
| Créer | [`t3_thread_launch`][creation] exige `title` et, pour un tiers, `projectId` ou `scratch: true`. `modelSelection` facultatif. Conserver le `threadId` et le `runId` (nul sans message ni pièce jointe). | Créer à vide puis avec message. Simuler une réponse perdue. |
| Envoyer | [`t3_thread_send`][envoi] cible `threadId` avec `message`, sans précondition sur `runId`. [`auto`][modes] démarre, oriente le tour actif ou met en file. `queue` demande un nouveau tour, `steer` vise le tour actif, `restart` interrompt puis relance [si possible][pilotage]. Pour un [sous-agent `readOnly`][enfant], écrire au parent. | Envoyer pendant un outil puis en fin de tour. Comparer `messageId`, `runId` et `delivery` à [`t3_queue`][file]. |
| Attendre et interrompre | Fournir `threadId` et `runId`. Sans `runId`, [`t3_thread_wait`][attendre] vise le dernier tour ([`timedOut`, 45 s maximum][suivi]) et [`t3_thread_interrupt`][arret] le tour actif. [Cibler un tour en file l’annule][annulation]. Relire après `interrupt_requested`. `stop: true` ignore `runId`, suspend la file et arrête aussi les délégations et suivis de PR. | Vérifier qu’un ancien `runId` épargne le tour suivant. Couper le son sans appeler MCP. |
| Reprendre | Un [envoi][envoi] sans `freshContext` poursuit le thread. Aucune reprise MCP identifiée pour un tour précis sans message. En interne, [Reprendre][continuer] utilise `manualContinuationOfRunId` sur le [dernier tour interrompu ou limité][conditions], puis [`queue.resume`][relance] si nécessaire. | Comparer nouvel envoi et reprise native avec un message en file. |

Si l’arrêt échoue, [`t3_thread_force_stop`][force] exige un [`runId` précis][arret] et peut tuer le processus de l’agent.

## Questions et approbations

Pour relier une réponse au bon échange, conserver l’environnement, le `threadId` et, quand il existe, le `requestId` de la demande présentée. Avec [`t3_pending_request`][reponse], `list` et `read` sont des lectures. `respond` est une écriture. Elle est [refusée aux clients en lecture seule][lecture-seule] et soumise [aux droits sur le thread cible][droits-cible].

[`waiting`][attente] peut signaler une tâche de fond. [`waitingForInput`][signal] et [`pendingRequestCount`][compte] ne suffisent pas à identifier la demande. Une [entrée d’activité][entree] fournit `itemId`, sans champ `requestId`.

- **Texte libre.** Si [`assistant_message`][texte] pose une question sans demande associée, la réponse passe par [`t3_thread_send`][envoi]. Cet envoi ne lie pas le message à une question précise.
- **Demande structurée.** [`t3_pending_request`][questions] avec `action: list` et `threadId` retourne les `requestIds` de type `user_input` en attente. Appeler [`read` puis `respond`][reponse] avec les mêmes `threadId` et `requestId`. Indexer `answers` par `questions[].id`, avec le texte autorisé, [`value` ou à défaut `label`][choix], ou un tableau pour un choix multiple. `minSelections` est [absent de v0.1.16][questions-tag]. Une [question bloquante][live] dépend de la session d’origine. Une [réponse asynchrone][async] rejoint le tour actif ou la file.
- **Approbation d’outil.** [`thread.needs_input`][evenements] porte `threadId`, `requestId` et `kind`, sans `runId`. Pour `approval`, le client peut consulter le [motif dans `activity`][motif] et rouvrir le [lien][ouvrir] dans T3 Code. Le type d’événement [`user_input` recouvre aussi `mcp-elicitation`][classement]. Une telle sollicitation [ne passe pas le filtre de `read`][filtre]. L’application utilise [`runtime-request.respond`][decision] avec `commandId`, `threadId`, `requestId` et [`decision`][decisions] (`accept`, `decline`… selon les options) ou `answers`. Son [WebSocket][auth] exige une autorisation distincte.
- **Concurrence.** Le serveur [sérialise les commandes par thread][serie] et [refuse une demande absente, traitée ou non reprenable][perimee]. Après [`thread.input_resolved`][evenements] (`resolved`, `expired`, `cancelled`), `invalid_request` ou coupure, relire la demande exacte sans reporter la réponse sur une autre. `respond` renvoie `sequence` et [génère une nouvelle commande à chaque appel][reponse]. Vérifier la suite du tour car [la livraison peut échouer après enregistrement][remise].

La [CLI locale][cli] tente de répondre à une question unique compatible avec `t3 thread send`. En MCP, [orienter un tour bloqué][bloquee] peut échouer avec [`thread_not_sendable`][non-envoyable]. Tester deux réponses simultanées, une question expirée puis remplacée et une approbation sur un outil factice.

## Rejeu des commandes et du flux

- **Écritures.** Pour [créer][cle-lancement], [envoyer][cle-envoi] ou [interrompre][cle-interruption], réserver un `clientRequestId` par intention. Rejouer à l’identique dans la [même session OAuth][session]. Avec la [même clé][cle], le [serveur vérifie le thread mais ne compare pas le texte][recu]. Après réauthentification, relire avant tout nouvel envoi.
- **Jalons MCP.** Vérifier [`io.modelcontextprotocol/events` (protocole `2026-07-28`)][extension] via `events/list`. Avant l’inventaire, ouvrir `events/stream` ou appeler [`events/poll` avec `Mcp-Name` égal au type demandé][entete]. Un [curseur nul][hub] part du présent. Conserver `cursor` par [type et filtre][filtres], dédoublonner par [`eventId`][doublons]. Sur [`truncated`][lacune] (redémarrage, dépassement des 1 000 jalons en mémoire), relister les threads et relire état et demandes. [`thread.run_settled`][fin] fournit `runId` et `outcome` pour un tour démarré.
- **Questions.** Dans `t3_thread_read`, [`pendingQuestionRequestIds`][live-tag] couvre seulement les questions bloquantes. [`t3_thread_wait` en v0.1.16][wait-tag] l’omet. Dans `cde9d54`, le [réveil sur question][reveil] est [réservé aux pairs liés][pairs]. Sans événements, relire le thread et interroger `t3_pending_request`.
- **Texte.** Dans [`t3_thread_read`][lecture] (`messages` ou `activity`), commencer à `afterPosition: -1` puis passer `nextPosition` à `afterPosition`. La position [ignore les mises à jour du même élément][position]. Le relire par `itemId`, avec `textOffset: nextTextOffset` si tronqué. En interne, [`orchestration.subscribeThread`][rpc-thread] expose des [fragments de texte][ws]. [`afterSequence`][sequence] reprend à `snapshotSequence` puis à la dernière séquence appliquée, avec [nouvel instantané][snapshot] si nécessaire.

**Essai isolé.** Sur deux threads homonymes A et B, interrompre la connexion pendant la lecture d’un long message de A. Répondre à la demande de B sur un autre appareil puis redémarrer le serveur de test. Au retour sur A, vérifier que la réponse destinée à B n’a été ni rejouée ni réaffectée. Comparer texte final, état et demandes restantes. La [reprise automatique][auto] exclut les threads en attente d’une réponse ou approbation.

## Réutilisation des agents et facturation

L’[autorisation MCP][auth] est indépendante de la connexion de l’agent sur l’hôte. L’[import partiel dans l’application][import] conserve l’[identifiant natif][curseur] des conversations Claude Code et Codex. [`t3_thread_import`][transfert] sert aux transferts entre environnements liés. Aucune prise de contrôle d’un processus CLI existant n’est établie.

- [Claude Code](https://t3.codes/docs/providers-claude) réutilise la connexion locale, abonnement ou Console. Changer d’instance dans le thread exige le même `CLAUDE_CONFIG_DIR` pour la [reprise native][claude]. [Anthropic](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan) distingue limites d’abonnement et crédits API.
- [Codex](https://t3.codes/docs/providers-codex) utilise la connexion du CLI (ChatGPT ou clé API) ou une connexion ChatGPT gérée par T3. Entre instances CLI, la [reprise][codex] suppose un `CODEX_HOME` partagé. [OpenAI](https://learn.chatgpt.com/docs/auth) applique le tarif API aux connexions par clé.
- **Gemini.** [Antigravity](https://t3.codes/docs/providers-antigravity) possède sa propre connexion (Google, Enterprise, clé Gemini ou Vertex AI). [Gemini CLI](https://geminicli.com/docs/cli/acp-mode/) via [ACP](https://t3.codes/docs/providers-acp) reste à tester avec [`session/load` ou `session/resume`][gemini]. Depuis le 18 juin 2026, [la connexion Google à Gemini CLI est désactivée](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals) pour les particuliers, y compris AI Pro et Ultra. Vérifier séparément les droits entreprise ou API.

**Limite de preuve.** [Usage](https://t3.codes/docs/usage#understand-your-usage) estime un équivalent API. Le modèle affiché ne prouve aucune inclusion au forfait. Par instance, tester une conversation jetable après reconnexion, vérifier le compte et le mode d’authentification, puis confronter la consommation au relevé du fournisseur. Vérifier séparément les coûts de la voix.

[public]: https://github.com/pingdotgg/t3code/blob/64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff/docs/user/outside-agents.md#L27-L41
[questions-tag]: https://github.com/pingdotgg/t3code/blob/64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff/apps/server/src/mcp/toolkits/thread/tools.ts#L132-L164
[evenements]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/milestones.ts#L32-L78
[lecture]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/orchestrator/tools.ts#L259-L268
[oauth]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L94-L119
[origine]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/McpHttpServer.ts#L495-L501
[plafond]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/threadAccess.ts#L239-L256
[outils-tag]: https://github.com/pingdotgg/t3code/blob/64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff/apps/server/src/mcp/toolkits/orchestrator/tools.ts#L246-L341
[creation-tag]: https://github.com/pingdotgg/t3code/blob/64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff/apps/server/src/mcp/toolkits/project/tools.ts#L138-L193
[projets]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/project/tools.ts#L61-L75
[id-projet]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/project.ts#L181-L189
[threads]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/orchestratorMcp.ts#L415-L428
[cible]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/orchestratorMcp.ts#L389-L399
[ouvrir]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/McpInvocationContext.ts#L189-L204
[catalogue]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/orchestratorMcp.ts#L734-L776
[contraintes]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L553-L577
[detail]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L1192-L1206
[recents]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L4126-L4145
[runs]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L1251-L1275
[configuration]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/outside-agents.md#L55-L59
[creation]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/project/tools.ts#L163-L217
[envoi]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/orchestratorMcp.ts#L629-L660
[modes]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/orchestrator/tools.ts#L291-L302
[pilotage]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/ThreadManagementService.ts#L975-L1028
[enfant]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/orchestratorMcp.ts#L249-L258
[file]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/thread/tools.ts#L104-L125
[attendre]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/orchestrator/tools.ts#L304-L321
[suivi]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/orchestratorMcp.ts#L663-L697
[arret]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/orchestratorMcp.ts#L699-L731
[annulation]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/ThreadManagementService.ts#L1742-L1782
[continuer]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/state/resumeThread.ts#L45-L82
[conditions]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/Orchestrator.ts#L8336-L8355
[relance]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/operations/commands.ts#L1282-L1294
[force]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/orchestrator/tools.ts#L330-L341
[attente]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L1099-L1106
[signal]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/orchestratorMcp.ts#L483-L502
[compte]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L1233-L1239
[entree]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/orchestratorMcp.ts#L588-L613
[texte]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L1307-L1318
[questions]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/thread/tools.ts#L133-L169
[reponse]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/thread/handlers.ts#L353-L392
[choix]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/cli/thread.ts#L1186-L1208
[live]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/RuntimeRequestService.ts#L89-L122
[async]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/Orchestrator.ts#L13462-L13510
[motif]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L1361-L1364
[classement]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/milestones/OrchestrationMilestones.ts#L25-L37
[filtre]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/thread/handlers.ts#L143-L168
[decision]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/operations/commands.ts#L1127-L1154
[decisions]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/providerPolicy.ts#L58-L77
[auth]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/internals/04_environment-auth.md#L53-L60
[serie]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/Orchestrator.ts#L19259-L19265
[perimee]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/Orchestrator.ts#L13082-L13111
[remise]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/Orchestrator.ts#L13527-L13550
[cli]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/cli/thread.ts#L1215-L1253
[bloquee]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/Orchestrator.ts#L7663-L7682
[non-envoyable]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L4263-L4271
[cle-lancement]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/project/handlers.ts#L341-L349
[cle-envoi]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L4227-L4248
[cle-interruption]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L4426-L4438
[session]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L637-L653
[cle]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L927-L942
[recu]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/Orchestrator.ts#L18811-L18855
[lecture-seule]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/McpToolAccess.ts#L124-L141
[droits-cible]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/McpToolAccess.ts#L236-L257
[extension]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/patches/effect@4.2.0.patch#L2340-L2353
[entete]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/milestones/MilestoneEvents.test.ts#L378-L386
[hub]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/milestones/MilestoneHub.ts#L16-L33
[filtres]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/milestones/MilestoneEvents.ts#L33-L57
[doublons]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/milestones/MilestoneEvents.ts#L95-L104
[lacune]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/milestones/MilestoneHub.ts#L102-L139
[fin]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/milestones/OrchestrationMilestones.ts#L135-L155
[live-tag]: https://github.com/pingdotgg/t3code/blob/64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff/packages/contracts/src/orchestratorMcp.ts#L548-L552
[wait-tag]: https://github.com/pingdotgg/t3code/blob/64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff/packages/contracts/src/orchestratorMcp.ts#L672-L683
[reveil]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/ThreadManagementService.ts#L1461-L1474
[pairs]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/McpHttpServer.ts#L479-L485
[position]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/ProjectionStore.ts#L11068-L11080
[rpc-thread]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/orchestrationV2.ts#L4411-L4432
[ws]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/ws.ts#L1502-L1531
[sequence]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/orchestrationV2.ts#L4723-L4764
[snapshot]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/ws.ts#L1686-L1716
[auto]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/updating.md#L22-L27
[import]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/welcome-page.md#L34-L47
[curseur]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/project/AgentSessionImporter.ts#L244-L272
[transfert]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/project/tools.ts#L234-L252
[claude]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/Adapters/ClaudeAdapter.ts#L15492-L15511
[codex]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/Adapters/CodexAdapter.ts#L9763-L9772
[gemini]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/provider-acp/src/server/AcpSessionRuntime.ts#L2396-L2427
