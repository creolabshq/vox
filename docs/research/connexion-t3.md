# Par quels chemins un téléphone peut-il joindre T3 Code en sécurité ?

17 décembre 2026 · [T3 Code `cde9d54`][rev] · Étude documentaire, sans essai sur une installation.

**Pour un tiers, l’interface documentée est [MCP avec OAuth][mcp].** Un téléphone peut tenter `/mcp` sur une origine HTTPS connue, via T3 Connect ou [Tailscale Serve][mcp_proxy]. Atteindre le port [ne donne aucun droit sur les threads][droits]. Les sources ne documentent ni l’accès d’une application tierce au [catalogue Connect][conf] ni un SDK mobile public pour les [RPC des clients T3][prive].

## Trouver l’environnement

| Chemin | Découverte et transport | Limites |
| --- | --- | --- |
| T3 Connect | Les [clients T3 du même compte][connect] découvrent les hôtes liés. Le relais coordonne l’accès. HTTP et WebSocket passent par le [tunnel Cloudflare][tunnel]. | L’hôte doit rester éveillé et T3 actif. [TLS par segment][tls], sans garantie de chiffrement applicatif de bout en bout. |
| Tailscale | Sur le même réseau Tailscale, [MagicDNS][dns] résout les noms. [WireGuard][wire] chiffre entre appareils, même via relais. [`t3 serve --tailscale-serve`][ts-t3] publie le [service local][service] en HTTPS. | [Serve termine TLS sur l’hôte][proxy]. Le [nom du certificat][cert] devient public. `--lan` expose aussi le port au réseau local. [Funnel][serve] ouvrirait l’accès à Internet. |

Une [machine visible][visible] peut rester inaccessible ou ne pas héberger T3. Vérifier les [droits du téléphone sur le port][grants] et la [politique T3][policy], qui peut interdire tout accès distant. Après authentification, [`t3_environment_links`][liens], si disponible, liste uniquement les [environnements explicitement liés][peers] au serveur interrogé.

## Trois autorisations distinctes

**MCP tiers.** Copier [MCP URL dans Sharing & access][mcpurl]. OAuth exige HTTPS à distance, même sur Tailscale. La boucle locale désignerait le téléphone. [Approuver via Connect, un navigateur autorisé ou un code unique][mcp-auth]. Session de 30 jours révocable au même endroit. Lecture des projets et threads, lancement, envoi ou arrêt selon le mode accordé. Le [jeton MCP][audience] ne donne accès ni aux RPC ni aux tickets WebSocket.

Le [serveur OAuth][oauth] propose l’inscription dynamique, [impose PKCE S256][pkce], sans secret client ni renouvellement annoncé. Il accepte un retour HTTPS exact ou HTTP en boucle locale, sans schéma personnalisé. Le [code unique lié au client, au retour et à la ressource][exchange] donne un jeton Bearer. [`/mcp` refuse l’en-tête `Origin` avec un 403][origin].

**Connect interne.** Le [catalogue utilise Clerk][clerk]. [Relais et hôte s’authentifient mutuellement][trust]. Le client échange auprès de l’hôte un code lié à sa clé (DPoP). Chaque nouvelle [session d’une heure][hour] dépend du relais. L’[approbation des appareils][device] est facultative, avec un code valable dix minutes. Révoquer la clé invalide sessions et codes associés.

**Appairage direct des clients T3.** Le [code QR à usage unique][pair] de `t3 pair` [expire après cinq minutes par défaut][ttl]. L’[échange sur `/oauth/token`][pair-flow] donne un jeton Bearer ou [DPoP valable une heure et renouvelable jusqu’à 30 jours d’inactivité][session]. Sur HTTPS, [`/ws`][wsurl] utilise WSS, un [ticket court lié à la clé pour DPoP][ws] et des [droits par RPC][rpc]. [`--scope` limite les droits][revoke]. L’[accès complet par défaut équivaut à un shell][shell]. `orchestration:operate` suffit à lancer un agent en accès complet.

Une [route Tailscale apprise via Connect][routes] dépend encore de Connect. **Pair directly** l’en affranchit si Connect fonctionne lors de l’appairage et si [`sessionKeyPairing` et `accessTokenRenewal`][features] sont disponibles. Changer de compte ou se déconnecter retire ces routes du client. [Retirer l’appareil du réseau][remove], [délier Connect et révoquer liens ou sessions][revoke] sont des opérations distinctes.

## Conditions de repli déduites des sources

1. **Avant tout secret**, confirmer l’origine HTTPS sur l’hôte. Vérifier certificat, nom, port, [émetteur et ressource OAuth][oauth]. Lire sans jeton [`/.well-known/t3/environment`][descriptor]. [Arrêter avant l’échange][paircheck] si l’[`environmentId`][details] diffère de celui attendu. Cet identifiant [stable entre routes][identity] ne prouve pas seul l’identité. Refuser les redirections imprévues et toute rétrogradation HTTP. Garder les secrets hors des [journaux][defense] et les réserver à leur origine.
2. **Panne de transport** — [espacer les tentatives][backoff]. Basculer uniquement vers une route vérifiée, autorisée séparément pour la même cible, sans élargir les droits ni envoyer en parallèle. Le [401 initial sans jeton][challenge] peut ouvrir OAuth. Un délai expiré ne prouve pas l’autorisation. En cas de [refus][failure], [révocation][blocked], approbation en attente ou incompatibilité, suspendre l’action sans changer de chemin.
3. **Accusé perdu** — [relire l’état][events] par environnement et `threadId`, jamais par titre. MCP garde seulement 1 000 événements en mémoire. [Éviter toute répétition automatique][retry]. Pour [`t3_thread_send`][send], conserver un `clientRequestId` unique par envoi. Le [reçu][receipt] dépend d’un [identifiant de commande][key] propre à la [session MCP][namespace]. Après réautorisation, la même clé peut produire un doublon. Si l’effet reste incertain, ne rien renvoyer.
4. **Question en attente** — [`t3_pending_request`][question] répond aux questions mais ne peut approuver une permission. [Relire la demande][pending] par `threadId` et `requestId`. [`respond` crée un nouvel identifiant à chaque appel][respond].

## Compatibilité et points ouverts

La [version `v0.1.16`][tag] permet de [copier l’URL MCP][tag-doc], mais [`t3 mcp url`][url] manque dans [sa CLI][tag-cli]. La révision étudiée affiche pourtant [le même numéro][manifest]. Vérifier les [versions MCP proposées][mcp-versions] (`2025-06-18` et `2026-07-28`) indépendamment du [protocole RPC][compat] interne [version 2][proto].

Si le retour OAuth mobile est impraticable, un service sur l’hôte de confiance pourrait adapter MCP ou [`t3 thread`, utilisable localement sans OAuth][cli]. Il lui faudrait une authentification révocable, des droits limités par la politique T3 et un suivi des commandes. `t3 thread send` peut répondre à une question en attente.

### Vérifications futures en environnement isolé

- Sur iOS et Android, essayer les retours OAuth HTTPS et en boucle locale sur les deux routes et révisions. Comparer les outils accessibles en lecture seule et en écriture.
- Simuler redirection, remplacement d’hôte et révocation en cours de session. Vérifier qu’aucun secret ni ordre ne part ailleurs.
- Couper la connexion après acceptation, puis changer de route et de session. Vérifier un seul envoi et une seule réponse dans le bon thread parmi deux homonymes.

[rev]: https://github.com/pingdotgg/t3code/commit/cde9d54ffd2fe7911a3188dfa38524e25f4a678c
[mcp]: https://t3.codes/docs/outside-agents
[mcp_proxy]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/requestUrl.ts#L4-L14
[droits]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/SECURITY.md#L24-L31
[conf]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/operations/02_connect-setup.md#L33-L45
[prive]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/package.json#L1-L5
[connect]: https://t3.codes/docs/remote-access
[tunnel]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/faq.md#L64-L66
[tls]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/internals/06_t3-connect.md#L34-L42
[dns]: https://tailscale.com/docs/features/magicdns
[wire]: https://tailscale.com/docs/reference/connection-types
[ts-t3]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/remote-access.md#L50-L55
[service]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/background-service.md#L23-L25
[serve]: https://tailscale.com/docs/features/tailscale-serve
[proxy]: https://tailscale.com/docs/reference/tailscale-cli/serve
[cert]: https://tailscale.com/docs/how-to/set-up-https-certificates
[visible]: https://tailscale.com/docs/concepts/device-visibility
[grants]: https://tailscale.com/docs/features/access-control/grants
[policy]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/managed-policy.md#L104-L109
[liens]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/orchestrator/tools.ts#L357-L369
[peers]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/remote-access.md#L95-L103
[mcpurl]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/outside-agents.md#L3-L12
[mcp-auth]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/outside-agents.md#L26-L34
[audience]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/internals/04_environment-auth.md#L53-L59
[oauth]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L76-L135
[pkce]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L408-L421
[exchange]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L557-L602
[origin]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/McpHttpServer.ts#L495-L501
[clerk]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/relay/managedRelay.ts#L902-L916
[trust]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/internals/06_t3-connect.md#L16-L33
[hour]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/internals/06_t3-connect.md#L43-L49
[device]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/remote-access.md#L29-L31
[pair]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/remote-access.md#L37-L42
[ttl]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/cli/pair.ts#L505-L511
[pair-flow]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/connection/onboarding.ts#L185-L235
[session]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/EnvironmentAuth.ts#L88-L99
[wsurl]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/authorization/remote.ts#L276-L282
[ws]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/authorization/remote.ts#L353-L379
[rpc]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/internals/04_environment-auth.md#L23-L31
[revoke]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/remote-access.md#L133-L139
[shell]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/SECURITY.md#L14-L22
[routes]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/remote-access.md#L44-L48
[features]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/connection/onboarding.ts#L256-L264
[remove]: https://tailscale.com/docs/features/access-control/device-management/how-to/remove
[descriptor]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/environmentHttp.ts#L623-L627
[details]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/environment.ts#L273-L289
[paircheck]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/connection/onboarding.ts#L153-L165
[identity]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/internals/05_remote.md#L7-L18
[defense]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/SECURITY.md#L55-L65
[backoff]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/internals/09_connection-runtime.md#L7-L20
[challenge]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/McpHttpServer.ts#L135-L170
[failure]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/connection/errors.ts#L307-L360
[blocked]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/connection/errors.ts#L253-L290
[events]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/outside-agents.md#L36-L42
[retry]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/internals/09_connection-runtime.md#L70-L79
[send]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L4227-L4256
[receipt]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/orchestration-v2/Orchestrator.ts#L18883-L18896
[key]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/OrchestratorMcpService.ts#L927-L943
[namespace]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L637-L653
[question]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/thread/tools.ts#L151-L166
[pending]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/thread/handlers.ts#L143-L168
[respond]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/toolkits/thread/handlers.ts#L353-L390
[tag]: https://github.com/pingdotgg/t3code/releases/tag/v0.1.16
[tag-doc]: https://github.com/pingdotgg/t3code/blob/64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff/docs/user/outside-agents.md#L3-L11
[url]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/cli/connect.ts#L739-L762
[tag-cli]: https://github.com/pingdotgg/t3code/blob/64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff/apps/server/src/binCli.ts#L87-L130
[manifest]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/package.json#L1-L4
[mcp-versions]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/McpHttpServer.ts#L208-L210
[compat]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/connection/compatibility.ts#L14-L36
[proto]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/environment.ts#L15-L21
[cli]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/outside-agents.md#L44-L59
