# Voix sur téléphone · OpenRouter, OpenAI, xAI et ElevenLabs

17 décembre 2026 · Sources publiques, sans essai ni dépense.

[Quels fournisseurs couvrent la transcription, la synthèse et le dialogue en temps réel ?](https://github.com/creolabshq/vox/issues/6) · [Vox · Piloter plusieurs threads T3 Code à la voix depuis son téléphone](https://github.com/creolabshq/vox/issues/1)

**Les quatre fournisseurs documentent la dictée, la lecture et le dialogue.** Pour dialoguer, un client peut échanger l’audio directement avec [OpenAI][oa-init], [xAI][xa-init] et [ElevenLabs][el-init] après autorisation par une machine de confiance. Avec [OpenRouter][or-rt], cette machine doit aussi relayer l’audio. Elle peut appartenir à l’utilisateur. La compatibilité de ces parcours avec chaque téléphone reste à tester. Dans les parcours privés examinés, une machine de confiance conserve la clé durable.

**Un seul fournisseur pour tous les threads paraît possible.** Les agents pourraient partager une voix et le coordinateur en employer une autre, selon le modèle. Chez [OpenAI Realtime][oa-rt], une fois le premier son produit, changer de voix nécessite une nouvelle session. Une [session peut mémoriser les échanges][oa-rt]. Vox doit donc isoler les contextes de A et B.

## Capacités documentées

La [transcription (STT)][oa-trans] reçoit le son et parfois des mots-clés. La [synthèse (TTS)][or-tts] reçoit le texte et la voix choisie. Le streaming permet de recevoir les premiers fragments avant la fin du traitement. Il ne gère pas à lui seul les tours de parole. En [dialogue bidirectionnel][or-rt], une session échange aussi les consignes, le contexte fourni et les résultats d’outils éventuels. Le modèle [peut reformuler le texte de l’agent][oa-cut].

| Fournisseur | Dictée et lecture en français | Dialogue et interruption |
| --- | --- | --- |
| OpenRouter | [Fichier → texte JSON][or-stt] ou [Scribe v3 Live][or-rt] avec [texte provisoire][el-stt]. [TTS en flux][or-tts]. Langues et voix selon le modèle, par exemple le préfixe `fr_` chez Voxtral. | [WebSocket alpha][or-rt] vers GPT Realtime, Grok Voice ou Eleven Realtime. Détection de parole (VAD), tours manuels et interruption selon le modèle. L’application doit vider sa file audio à l’interruption. L’alpha refuse la transcription d’entrée intégrée à GPT Realtime. |
| OpenAI | [`gpt-transcribe`][oa-file] sur fichier (`fr`), [`gpt-live-transcribe`][oa-stt] en direct avec texte provisoire puis final, sans VAD. [TTS en flux][oa-tts], voix optimisées pour l’anglais. **Arrêt de `tts-1`, `tts-1-hd` et `gpt-4o-mini-tts` le 6 janvier 2027**. La migration vers `gpt-realtime-2.1-mini` exige de passer de `/v1/audio/speech` à l’API Realtime. | [Realtime][oa-rt] en [français sur consigne][oa-fr]. Voix au choix, fixe après le premier son. [VAD par silence ou sémantique][oa-vad]. À l’interruption, WebRTC supprime le son non joué. En WebSocket, le client arrête la lecture et tronque la réponse. [GPT-Live][oa-live] écoute en parlant, avec [voix françaises][oa-voices]. [Arrêt immédiat non garanti][oa-cut]. |
| xAI / Grok | [STT][xa-stt] sur fichier ou WebSocket. Texte provisoire sur demande, fin de tour par silence ou `smart_turn`. [TTS][xa-tts] HTTP ou WebSocket par fragments de texte, annulation par `text.clear`. | [Grok Voice 3.0][xa-rt] en WebSocket, `fr`, mêmes voix que la TTS. `server_vad` détecte la fin du tour et interrompt la réponse à la reprise de parole. `force_message` lit un texte imposé, interruptible par défaut. |
| ElevenLabs | [Scribe v3][el-file] sur fichier. [v3 Live][el-stt] livre du texte provisoire. Le client valide les segments ou laisse le modèle détecter un silence ou une fin de tour. [Voix du catalogue][el-tts], [flux HTTP][el-http] ou [texte progressif par WebSocket][el-ws]. | [Eleven Realtime Mini et Max][el-rt] gèrent les tours et les interruptions en français. [WebSocket uniquement][el-init], déploiement progressif. [ElevenAgents][el-flow] permet de régler les délais et interruptions. |

## Accès privé et tarifs publics en dollars américains

Exemples hors options. Les tarifs voix ci-dessous sont indépendants du coût d’exécution des agents T3.

| Autorisation depuis le téléphone | Transcription | Synthèse | Dialogue |
| --- | --- | --- | --- |
| **OpenRouter** · HTTP direct avec [clé personnelle ou OAuth PKCE][or-auth]. La clé peut être plafonnée. Sans réglage, elle n’expire pas et débite les crédits de l’utilisateur. [WebSocket côté serveur][or-rt], accès conditionnel en région Global. | [GPT Transcribe](https://openrouter.ai/openai/gpt-transcribe) 0,000075/s | [Voxtral Mini](https://openrouter.ai/mistralai/voxtral-mini-tts-2603) 16 par million de caractères | [Durée de connexion ou jetons][or-rt] selon modèle |
| **OpenAI** · [Clé côté serveur][oa-key] pour fichiers et TTS. [Realtime WebRTC][oa-init] par jeton éphémère ou négociation serveur. [GPT-Live][oa-live] par négociation serveur. [Facture distincte de ChatGPT][oa-account]. | [Fichier](https://developers.openai.com/api/docs/models/gpt-transcribe) 0,0045/min, [direct][oa-prices] 0,017/min | [GPT-4o mini TTS](https://developers.openai.com/api/docs/models/gpt-4o-mini-tts) 0,60 par million de jetons texte entrants, 12 par million de jetons audio sortants | [Realtime 2.1 mini][oa-prices] 10 en entrée et 20 en sortie par million de jetons audio, texte en sus. GPT-Live 1.1 actif 0,05/min |
| **xAI** · [Compte Grok commun, facture API distincte][xa-account]. [Jeton éphémère obtenu côté serveur][xa-init] pour le dialogue. Relais serveur demandé pour les WebSockets [STT][xa-stt] et [TTS][xa-tts]. | [Fichier][xa-prices] 0,10/h, direct 0,20/h | [Grok TTS][xa-prices] 15 par million de caractères | [Avec VAD][xa-cost] 0,08/min de session plus 0,004 par message texte facturable |
| **ElevenLabs** · [Clé côté serveur][el-key] pour émettre les [jetons à usage unique][el-token] de 15 min (STT fichier ou direct, TTS WebSocket) et le [secret Realtime][el-init]. [Agent privé][el-agent] par URL signée WebSocket ou jeton WebRTC. | [Scribe v3][el-cost] 0,20/h, v3 Live 0,22/h | [v4 Turbo][el-cost] 0,04 pour 1 000 caractères | [Realtime][el-cost] 0,08/min connectée plus les jetons du modèle |

[OpenRouter][or-privacy] transmet les données au fournisseur retenu, dont les règles de conservation varient. Pour la surveillance des abus, [OpenAI][oa-data] indique zéro jour pour les fichiers à transcrire et 30 jours pour la TTS et Realtime. [xAI][xa-data] indique 30 jours par défaut pour l’audit des requêtes et réponses. [ElevenLabs][el-data] réserve le mode sans conservation à certains comptes Enterprise. [ElevenAgents][el-ret] conserve par défaut les conversations deux ans, durée réglable.

## T3 Code à la [révision `cde9d54`](https://github.com/pingdotgg/t3code/commit/cde9d54ffd2fe7911a3188dfa38524e25f4a678c)

- [La dictée mobile][t3-input] remplit le brouillon. Elle utilise l’appareil compatible par défaut ou un environnement connecté. Le [nettoyage facultatif][t3-clean] envoie à un modèle la transcription et le texte voisin du brouillon. L’envoi brut joint un WAV au thread pour l’agent compatible et le conserve sans transcription.
- Pour les [quatre fournisseurs][t3-models], l’environnement [reçoit l’enregistrement][t3-post] et [transmet un WAV avec la clé API configurée][t3-wav]. Il demande à [OpenRouter de ne pas conserver la dictée][t3-zdr]. La [clé obtenue par OAuth][t3-auth] reste sur l’environnement. Le client [voit si elle existe][t3-keys]. Le flux distinct [`/ws/voice`][t3-stream] renvoie du texte provisoire et final.
- La [lecture][t3-read], désactivée par défaut, propose voix système, modèle local, xAI, OpenRouter et ElevenLabs. Les anciens réglages OpenAI et ChatGPT deviennent inactifs. L’environnement [sert un flux MP3][t3-mp3] pour la synthèse distante. [Arrêter le lecteur][t3-stop] laisse l’agent travailler. Ces chemins n’établissent ni dialogue intégré ni [accès de Vox à la session T3][t3-scope].

## Vérifications futures

1. Basculer entre deux threads homonymes A → B → A en pleine lecture. Contrôler la cible, l’absence de son ou de contexte résiduel et la poursuite du travail de A.
2. Sur téléphone, mesurer les délais avant texte final, premier son et silence après interruption. Évaluer noms propres, pauses et fidélité de lecture en français dans le bruit.
3. Vérifier l’habilitation du compte, l’expiration des jetons et le repli dictée puis lecture. Mesurer séparément les coûts de voix et d’agent, silences compris. Les tarifs seuls ne permettent pas de classer les offres.

[or-stt]: https://openrouter.ai/docs/guides/overview/multimodal/stt
[or-tts]: https://openrouter.ai/docs/guides/overview/multimodal/tts
[or-rt]: https://openrouter.ai/docs/guides/overview/multimodal/realtime
[or-auth]: https://openrouter.ai/docs/guides/overview/auth/oauth
[or-privacy]: https://openrouter.ai/docs/guides/privacy/provider-logging
[oa-prices]: https://developers.openai.com/api/docs/pricing/
[oa-trans]: https://developers.openai.com/api/docs/guides/transcription
[oa-file]: https://developers.openai.com/api/docs/guides/speech-to-text
[oa-stt]: https://developers.openai.com/api/docs/guides/realtime-transcription
[oa-tts]: https://developers.openai.com/api/docs/guides/text-to-speech
[oa-rt]: https://developers.openai.com/api/docs/guides/realtime-conversations
[oa-vad]: https://developers.openai.com/api/docs/guides/realtime-vad
[oa-init]: https://developers.openai.com/api/docs/guides/voice-webrtc?voice-api=realtime
[oa-fr]: https://developers.openai.com/api/docs/guides/voice-prompting?voice-api=realtime
[oa-live]: https://developers.openai.com/api/docs/guides/live
[oa-voices]: https://developers.openai.com/blog/prompting-multilingual-voice-agents
[oa-cut]: https://developers.openai.com/api/docs/guides/live-prompting
[oa-key]: https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety
[oa-account]: https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform
[oa-data]: https://developers.openai.com/api/docs/guides/your-data
[xa-stt]: https://docs.grok.com/developers/model-capabilities/audio/speech-to-text
[xa-tts]: https://docs.grok.com/developers/model-capabilities/audio/text-to-speech
[xa-rt]: https://docs.grok.com/developers/model-capabilities/audio/speech-to-speech
[xa-init]: https://docs.grok.com/developers/model-capabilities/audio/ephemeral-tokens
[xa-account]: https://docs.grok.com/developers/faq/accounts
[xa-prices]: https://docs.grok.com/developers/model-capabilities/audio/voice
[xa-cost]: https://docs.grok.com/developers/models/speech-to-speech
[xa-data]: https://docs.grok.com/developers/faq/security
[el-file]: https://elevenlabs.io/docs/overview/capabilities/speech-to-text
[el-stt]: https://elevenlabs.io/docs/api-reference/speech-to-text/v-1-speech-to-text-realtime
[el-tts]: https://elevenlabs.io/docs/overview/capabilities/text-to-speech
[el-http]: https://elevenlabs.io/docs/api-reference/text-to-speech/stream
[el-ws]: https://elevenlabs.io/docs/api-reference/text-to-speech/v-1-text-to-speech-voice-id-stream-input
[el-rt]: https://elevenlabs.io/docs/overview/capabilities/eleven-realtime
[el-init]: https://elevenlabs.io/docs/eleven-agents/guides/openai-realtime-compatibility
[el-flow]: https://elevenlabs.io/docs/eleven-agents/customization/conversation-flow
[el-key]: https://elevenlabs.io/docs/api-reference/authentication
[el-token]: https://elevenlabs.io/docs/api-reference/tokens/create
[el-agent]: https://elevenlabs.io/docs/eleven-agents/libraries/react
[el-cost]: https://elevenlabs.io/pricing/api
[el-data]: https://elevenlabs.io/docs/eleven-api/resources/zero-retention-mode
[el-ret]: https://elevenlabs.io/docs/eleven-agents/customization/privacy/retention
[t3-input]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/voice-input.md#L3-L23
[t3-clean]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/voice-input.md#L45-L50
[t3-post]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/speech/http.ts#L374-L394
[t3-wav]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/speech/CloudSpeech.ts#L821-L835
[t3-models]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/speech/CloudSpeech.ts#L138-L143
[t3-zdr]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/speech/CloudSpeech.ts#L269-L275
[t3-auth]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/speech/OpenRouterSignIn.ts#L28-L31
[t3-keys]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/speech/CloudSpeech.ts#L362-L375
[t3-stream]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/speech.ts#L409-L445
[t3-read]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/readAloud.ts#L6-L70
[t3-mp3]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/voice-input/environment.ts#L489-L516
[t3-stop]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/readAloud.ts#L452-L470
[t3-scope]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/voice-input/voiceDestination.ts#L106-L124
