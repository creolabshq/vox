# Comment terminer la connexion OAuth de T3 Code sur un téléphone privé ?

17 décembre 2026 · [T3 Code `cde9d54`][rev] · Suite de [Par quels chemins un téléphone peut-il joindre T3 Code en sécurité ?][acces]

**Sur iPhone et Android, un [retour HTTPS associé à l’application][norme] peut en principe fonctionner sans serveur applicatif Vox ni publication sur un store.** Il faut un domaine contrôlé et une signature compatible. Sur iPhone, la [Personal Team gratuite][perso] ne donne pas accès à [Associated Domains][capacites]. Pour un [APK installé hors Play][horsplay], l’association dépend du [certificat qui a signé cet APK][dal].

**Sans domaine de retour**, T3 accepte la [boucle locale en HTTP][validation]. Le téléphone doit alors héberger un serveur temporaire qui risque de ne plus répondre si Vox est suspendu. Aucun des deux parcours n’a été validé de bout en bout. Cette enquête n’a impliqué aucune authentification ni aucun essai sur téléphone ou service réel.

## Du consentement au retour dans Vox

À distance, le téléphone joint [l’environnement T3 sur `/mcp`][t3] en [HTTPS, y compris via Tailscale][t3https]. L’**adresse de retour** indique au navigateur où remettre le code. Elle peut utiliser un autre domaine. Vox [échange ensuite le code avec T3][echange]. Le site de retour n’a besoin ni du jeton ni du [vérificateur secret que Vox génère pour cette tentative (PKCE)][pkce].

La [RFC 8252][retours] décrit trois familles de retours. Dans [la révision étudiée][validation] comme dans [v0.1.16][version], T3 exclut les schémas personnalisés, les fragments et les URL contenant un nom d’utilisateur ou un mot de passe. Il compare les URL HTTPS complètes après normalisation par `URL`. En HTTP, il accepte [`localhost`, `127.0.0.1` et `[::1]`][delai]. Entre inscription et autorisation, [seul le port HTTP peut varier][validation]. Les [tests publiés][cas] distinguent `localhost` de `127.0.0.1`.

La personne [approuve via T3 Connect, un navigateur autorisé ou un code d’appairage à usage unique][accord]. T3 renvoie [un code OAuth distinct du code d’appairage, ou `access_denied` en cas de refus][decision]. Les [deux retours][decision] incluent l’émetteur (`iss`) et le `state` fourni. La page [attend la réponse du serveur][attente], [filtre l’adresse][filtre-t3] puis appelle [`window.location.replace`][navigation]. **Toucher un lien ne suffit donc pas à démontrer que ce retour par script atteindra Vox.**

## HTTPS avec hébergement statique

Un site statique peut servir les fichiers d’association [Apple][aasa] et [Android][dal] en HTTPS, sans redirection. Si le lien s’ouvre sur le Web, le site peut recevoir [le code dans l’URL][query]. Même une page d’erreur peut laisser une trace dans l’[historique][historique]. Prévoir un chemin dédié, des journaux sans paramètres chez l’hébergeur, [aucun contenu tiers, `Referrer-Policy: no-referrer`][fuites] et [aucune redirection ouverte][securite].

| Téléphone et parcours | Qui reçoit le retour HTTPS ? | Ce qui peut empêcher la remise |
| --- | --- | --- |
| iPhone, session système | Dès **iOS 17.4**, [`ASWebAuthenticationSession`][session] remet l’URL à l’app appelante via [`.https(host:path:)`][ios-retour] si l’hôte associé et le chemin correspondent. | L’en-tête Apple `ASWebAuthenticationSessionCallback.h` du SDK iOS 27.3 précise le service `webcredentials`. [AppAuth-iOS confirme][appauth] qu’`applinks` seul ne suffit pas. |
| iPhone, lien universel | Le système peut [ouvrir l’app via `NSUserActivity`][universal] pour les chemins déclarés sous [`applinks`][aasa]. Ce mécanisme existe [depuis iOS 9][ent]. | Le lien peut [rester dans le navigateur][tn] selon les préférences de la personne, le domaine de départ ou le navigateur utilisé. |
| Android, Auth Tab | [AndroidX Browser 1.9.0 et Chrome 137][auth-tab] introduisent un retour direct à l’activité. Chrome [vérifie le domaine][authverifier] via [Digital Asset Links][chrome] et reconnaît l’hôte et le chemin. | La [vérification peut échouer ou expirer][resultat]. Si Auth Tab est indisponible, le [repli sur Custom Tabs][auth-tab] exige un filtre d’intent pour recevoir le retour. |
| Android, App Link | Dès [Android 6, API 23, avec services Google][applinks], une [activité exportée][filtre] peut recevoir le lien. Son filtre déclare `VIEW`, `DEFAULT`, `BROWSABLE`, `autoVerify`, l’hôte et les deux schémas HTTP et HTTPS. | La [vérification à l’installation][verification] est asynchrone. Dès [Android 12][navigateur], un lien web générique s’ouvre par défaut dans le navigateur si l’application n’est pas approuvée pour ce domaine. |

**Signature sur iPhone.** Le [profil gratuit expire après sept jours][perso]. [Associated Domains][capacites] exige une équipe du programme Apple Developer ou Enterprise. Activer la capacité sur l’App ID et dans le profil de signature. Sur un appareil enregistré, on peut installer une [version de développement][distribution] ou une [version ad hoc signée avec un certificat de distribution][adhoc]. Depuis [iOS 16][devmode], l’exécution depuis Xcode exige le mode développeur.

Dans [`/.well-known/apple-app-site-association`][aasa], inscrire l’identifiant `préfixeAppID.bundleID` dans `webcredentials.apps` pour la session ou dans `applinks.details` avec le chemin pour le lien universel. Déclarer [le service et l’hôte dans les droits de l’app][ent]. Depuis [iOS 14][tn], le CDN Apple doit normalement pouvoir lire ce fichier public. L’option [`?mode=developer`][ent] permet de lire le fichier directement sur un domaine privé joignable. Elle exige un profil de développement et une activation sur chaque appareil.

**Signature sur Android.** Google [exempte les installations par ADB de la vérification du développeur][adb]. L’[installation hors Play depuis un fichier][horsplay] exige l’autorisation de la source et peut être soumise à des [restrictions locales sur les applications non enregistrées][adb]. Pour les retours HTTPS, publier [`/.well-known/assetlinks.json`][dal] en `application/json` avec `delegate_permission/common.handle_all_urls`, le nom du paquet et l’empreinte SHA-256 du certificat qui a [signé l’APK installé][signature]. Les clés de débogage, de distribution privée et de Play App Signing peuvent différer.

## HTTP sur la boucle locale du téléphone

La boucle locale désigne l’appareil qui ouvre la page d’approbation. Pour ce parcours, Vox doit [réserver un port éphémère][boucle] avant d’ouvrir le navigateur du téléphone. Limiter l’écoute à la boucle locale, essayer IPv4 et IPv6, puis fermer le port au retour valide, à l’annulation ou à l’expiration. La [RFC 8252][locale] préfère les adresses IP littérales à `localhost`. [MCP][mcp-sec] parle de `localhost` ou HTTPS et [illustre aussi `127.0.0.1`][dcr-example]. Vérifier ce qu’accepte la bibliothèque cliente.

Une autre app peut [intercepter le code][protection]. PKCE l’empêche de l’échanger sans le vérificateur mais ne garantit pas sa livraison.

- **iOS.** [L’écoute TCP][reseau-ios] seule ne demande pas l’autorisation de réseau local. Apple [documente des retours par schéma personnalisé ou HTTPS][callbacks]. La remise directe d’une URL HTTP locale à cette API n’est pas établie. Avec un navigateur séparé, [iOS peut suspendre Vox][fond-ios]. Une [note technique Apple archivée][socket] précise qu’une app suspendue ne traite plus les connexions entrantes.
- **Android.** [`INTERNET`][internet] autorise les sockets. [Auth Tab exclut HTTP][chrome]. Le parcours par navigateur ordinaire reste à éprouver. [Android 17][profil] bloque par défaut la boucle locale entre profils distincts. Le système peut [arrêter un processus en cache][fond-android].

## Échange et reprise après verrouillage

T3 propose l’[inscription dynamique][reg] d’un [client public sans secret partagé][meta]. [MCP 2026-07-28][dcr], l’une des [versions prises en charge par T3][versions], conserve cette méthode pour compatibilité et la déclare obsolète.

1. **Avant le consentement**, vérifier l’origine de l’environnement et ses [métadonnées][routes]. Utiliser un [navigateur externe ou une session système isolée][natif]. Lier à chaque tentative un [vérificateur aléatoire][pkce], un [`state` imprévisible][state], le client, le retour exact et l’[émetteur vérifié][mcp-validation]. T3 [impose PKCE S256][oauth-t3]. MCP exige [`resource` avec l’URL MCP][mcp] à l’autorisation et à l’échange, même si [T3 tolère son absence][ressource].
2. **Au retour**, contrôler [l’adresse exacte][switch] hors paramètres de réponse, le `state` à usage unique et [l’égalité exacte de `iss` avec l’émetteur attendu, même en cas d’erreur][iss]. En cas de refus ou de paramètre requis absent, répété ou incohérent, arrêter sans échange. Pour [éviter de confondre deux émetteurs][anti-confusion], la [RFC 8252][switch] demande aussi une adresse de retour distincte par serveur d’autorisation.
3. **Échanger le code dans les [60 secondes][delai] qui suivent son [émission par T3][emission].** Joindre le `code_verifier` et reprendre [le `client_id` et la chaîne `redirect_uri` de la demande d’autorisation][echange] à l’identique, **port compris**. T3 retire le code avant de vérifier la preuve PKCE. Ne pas le rejouer.
4. **Après succès**, transmettre le jeton Bearer [dans l’en-tête `Authorization`][mcp-token] au seul [service MCP autorisé][audience]. La [session de 30 jours est révocable][accord]. La lecture seule permet de consulter les threads. Envoyer un message exige un [droit supérieur][accord]. Aucun [renouvellement par `refresh_token`][meta] n’est annoncé.

**Téléphone verrouillé.** Sur iOS, le trousseau peut réserver l’accès au jeton et au vérificateur à [cet appareil déverrouillé (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`)][cle-ios]. Sur Android, une clé Keystore avec [`setUnlockedDeviceRequired(true)` dès l’API 28][cle-android] peut réserver le déchiffrement à l’appareil déverrouillé. Google signale des anomalies sur Android 12 à 14 corrigées dans Android 15. Ces protections du stockage ne retirent pas les secrets déjà en mémoire et ne garantissent pas le réveil de Vox.

**Précaution proposée pour Vox.** Commencer et terminer la connexion au premier plan, téléphone déverrouillé. Après une interruption ou une [recréation de l’activité Android][reprise], ne poursuivre que si la tentative est identifiable, intacte et encore valide. Sinon, l’effacer et proposer de recommencer.

## Autres possibilités et limites

- Le [flux pour appareils de la RFC 8628][device] ne figure pas parmi les [flux MCP acceptés][grant]. T3 prévoit la [recopie d’une URL locale][copie] lorsqu’il est lui-même client d’un autre serveur. Cela ne prouve ni sa disponibilité ni sa sûreté sur téléphone. Une page web se heurte aussi au [rejet de l’en-tête `Origin` par `/mcp`][origin].
- **Service sur la machine de confiance.** Si le retour direct est impraticable, ce service pourrait ouvrir le navigateur sur cette machine et recevoir lui-même le retour local comme client MCP. Il pourrait aussi utiliser [`t3 thread` localement sans OAuth][cli]. Ce service traiterait les demandes au nom du téléphone. Il faudrait chiffrer la liaison et donner au téléphone une autorisation limitée et révocable. Le [repli][acces] ne doit contourner aucun refus.

## Essais à mener avant de choisir

En environnement isolé, relever pour chaque téléphone la signature, le système, le navigateur, la révision de T3 et la route HTTPS (T3 Connect ou Tailscale).

- Sur une installation neuve, comparer l’ouverture manuelle du lien au consentement complet. Vérifier l’association, le retour à Vox et la lecture d’un thread. Refaire avec certificat incorrect, association absente et navigateur sans Auth Tab.
- Sur la boucle locale, essayer IPv4 et IPv6. Vérifier que le port n’est accessible que depuis le téléphone et se ferme en fin de tentative.
- Pour chaque parcours, verrouiller avant et après émission, suspendre ou arrêter Vox, reprendre avant et après 60 secondes. Vérifier que l’état restauré correspond à la tentative et qu’un seul échange peut aboutir. Rechercher toute fuite dans les traces, l’historique ou la lecture vocale.
- Simuler refus, `state` ou `iss` incorrect, retour rejoué, changement d’origine et révocation. Vérifier l’arrêt sans envoi de secret ni d’ordre à un autre hôte. Si un service local est envisagé, vérifier séparément les droits et la révocation du téléphone.

[rev]: https://github.com/pingdotgg/t3code/commit/cde9d54ffd2fe7911a3188dfa38524e25f4a678c
[acces]: https://github.com/creolabshq/vox/blob/47ebfa6520dc20b2eb175190e4ea45ddb3abf46f/docs/research/connexion-t3.md
[norme]: https://www.rfc-editor.org/rfc/rfc8252.html#section-7.2
[perso]: https://developer.apple.com/help/account/basics/about-your-developer-account/
[capacites]: https://developer.apple.com/help/account/reference/supported-capabilities-ios/
[horsplay]: https://developer.android.com/distribute/marketing-tools/alternative-distribution
[dal]: https://developer.android.com/training/app-links/configure-assetlinks
[validation]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L110-L135
[t3]: https://t3.codes/docs/outside-agents
[t3https]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/outside-agents.md#L7-L12
[echange]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L538-L602
[pkce]: https://www.rfc-editor.org/rfc/rfc7636.html#section-4.1
[retours]: https://www.rfc-editor.org/rfc/rfc8252.html#section-7
[version]: https://github.com/pingdotgg/t3code/blob/64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff/apps/server/src/auth/McpOAuth.ts#L110-L135
[delai]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L55-L67
[cas]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.test.ts#L894-L904
[accord]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/outside-agents.md#L26-L34
[decision]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L484-L536
[attente]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/auth/ConnectAgentSurface.tsx#L210-L225
[filtre-t3]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/auth/ConnectAgentSurface.logic.ts#L50-L65
[navigation]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/auth/ConnectAgentSurface.tsx#L53-L57
[aasa]: https://developer.apple.com/documentation/xcode/supporting-associated-domains
[query]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L245-L264
[historique]: https://www.rfc-editor.org/rfc/rfc9700.html#section-4.3.1
[fuites]: https://www.rfc-editor.org/rfc/rfc9700.html#section-4.2.4
[securite]: https://www.rfc-editor.org/rfc/rfc9700.html#section-2.1
[session]: https://developer.apple.com/documentation/authenticationservices/aswebauthenticationsession
[ios-retour]: https://developer.apple.com/documentation/authenticationservices/aswebauthenticationsession/callback/https(host:path:)
[appauth]: https://github.com/openid/AppAuth-iOS/blob/4f9e72bbebe597420d014e4a24ea154bc45adb77/README.md#L48-L53
[universal]: https://developer.apple.com/documentation/xcode/supporting-universal-links-in-your-app
[ent]: https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.associated-domains
[tn]: https://developer.apple.com/documentation/technotes/tn3155-debugging-universal-links
[auth-tab]: https://developer.android.com/identity/passkeys/architecture#auth-tab
[authverifier]: https://chromium.googlesource.com/chromium/src/+/61f76b0a54a9c2d682ff449c4d5252e607b5c2d6/chrome/android/java/src/org/chromium/chrome/browser/browserservices/ui/controller/AuthTabVerifier.java#123
[chrome]: https://developer.chrome.com/docs/android/custom-tabs/guide-auth-tab
[resultat]: https://developer.android.com/reference/androidx/browser/auth/AuthTabIntent
[applinks]: https://developer.android.com/training/app-links/about
[filtre]: https://developer.android.com/training/app-links/add-applinks
[verification]: https://developer.android.com/training/app-links/verify-applinks
[navigateur]: https://developer.android.com/training/app-links/create-deeplinks
[distribution]: https://developer.apple.com/documentation/xcode/distributing-apps-to-your-development-devices
[adhoc]: https://developer.apple.com/help/account/provisioning-profiles/create-an-ad-hoc-provisioning-profile/
[devmode]: https://developer.apple.com/news/?id=r1sz7dke
[adb]: https://developer.android.com/developer-verification/guides/faq
[signature]: https://developer.android.com/studio/publish/app-signing
[boucle]: https://www.rfc-editor.org/rfc/rfc8252.html#section-7.3
[locale]: https://www.rfc-editor.org/rfc/rfc8252.html#section-8.3
[mcp-sec]: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations#communication-security
[dcr-example]: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration#example-metadata-document
[protection]: https://www.rfc-editor.org/rfc/rfc8252.html#section-8.1
[reseau-ios]: https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy
[callbacks]: https://developer.apple.com/documentation/authenticationservices/aswebauthenticationsession/callback
[fond-ios]: https://developer.apple.com/documentation/uikit/extending-your-app-s-background-execution-time
[socket]: https://developer.apple.com/library/archive/technotes/tn2277/_index.html
[internet]: https://developer.android.com/reference/android/Manifest.permission#INTERNET
[profil]: https://developer.android.com/about/versions/17/behavior-changes-all#block-cross-profile-loopback
[fond-android]: https://developer.android.com/guide/components/activities/process-lifecycle
[reg]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L335-L357
[meta]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L76-L108
[dcr]: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration#dynamic-client-registration
[versions]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/McpHttpServer.ts#L208-L210
[routes]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/contracts/src/environmentHttp.ts#L715-L738
[natif]: https://www.rfc-editor.org/rfc/rfc8252.html#section-6
[state]: https://www.rfc-editor.org/rfc/rfc8252.html#section-8.9
[mcp-validation]: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization#authorization-response-validation
[oauth-t3]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L391-L429
[mcp]: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization#resource-parameter-implementation
[ressource]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L137-L148
[switch]: https://www.rfc-editor.org/rfc/rfc8252.html#section-8.10
[iss]: https://www.rfc-editor.org/rfc/rfc9207.html#section-2.4
[anti-confusion]: https://www.rfc-editor.org/rfc/rfc9700.html#section-4.4.2
[emission]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L450-L471
[mcp-token]: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization#access-token-usage
[audience]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/internals/04_environment-auth.md#L53-L59
[cle-ios]: https://developer.apple.com/documentation/security/ksecattraccessiblewhenunlockedthisdeviceonly
[cle-android]: https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder#setUnlockedDeviceRequired(boolean)
[reprise]: https://developer.android.com/training/basics/intents/result
[device]: https://www.rfc-editor.org/rfc/rfc8628.html#section-3
[grant]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/auth/McpOAuth.ts#L538-L553
[copie]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/McpClientOAuth.ts#L500-L517
[origin]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/server/src/mcp/McpHttpServer.ts#L495-L501
[cli]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/outside-agents.md#L44-L54
