# [Que permettent iOS et Android avec le micro, l’écran verrouillé et les notifications ?](https://github.com/creolabshq/vox/issues/5)

Vox · Recherche documentaire du 17 décembre 2026 · Application sans privilèges système · Aucun essai sur appareil

**Une session audio commencée au premier plan peut continuer écran verrouillé** sur [iOS][duplex] et [Android][micro-android]. Si le thread B demande une décision pendant la lecture vocale de A, [iOS][alerte] et [Android][fcm-v1] peuvent afficher une alerte. La recevoir ne suffit ni à rouvrir le micro ([Apple][dts-micro], [Google][usage]) ni à établir que la demande attend toujours une réponse ([APNs][livraison], [FCM][validite]).

## Du premier plan à l’écran verrouillé

### iOS

- **Micro et lecture.** L’application déclare `NSMicrophoneUsageDescription` et demande [l’accès au micro][micro-ios]. Sans accord, elle reçoit du silence. Avec une session `AVAudioSession` active et le mode d’arrière-plan `audio` dans `UIBackgroundModes`, [l’enregistrement][capture-ios] ou [la lecture][lecture-ios] peuvent continuer au verrouillage. [`playAndRecord`][duplex] autorise les deux, en alternance ou simultanément.
- **Nouvelle capture.** Selon [l’assistance aux développeurs d’Apple][dts-micro], les API audio générales bloquent l’activation du micro depuis l’arrière-plan. Apple documente notamment l’erreur [`cannotStartRecording`][blocage]. Le mécanisme spécifique [`AudioRecordingIntent`][intent-ios] exige une Live Activity pendant tout l’enregistrement.
- **Appel.** Un [appel entrant peut interrompre la session][appel-ios]. Si une autre application est déjà en communication, [activer `record` ou `playAndRecord` échoue][priorite-ios]. Une [suggestion de reprise][appel-ios] concerne la lecture. Le retour effectif du micro reste à vérifier.
- **Casque.** Le système [signale les changements d’entrée et de sortie][route-ios]. Au retrait du casque, Apple recommande une pause. `AVPlayer` la fait automatiquement. La réaction de la voix synthétisée reste à vérifier.

### Android

- **Micro et lecture.** Depuis Android 9, [sans interface visible ni service de premier plan, le micro fournit du silence][entree]. Un [service de premier plan avec notification][fgs] peut cumuler les types [`microphone`][micro-android] pour la capture avec l’autorisation `RECORD_AUDIO` et [`mediaPlayback`][lecture-android] pour la lecture. [Pour capturer le son avec ce service, les applications ciblant Android 11 ou plus doivent déclarer le type `microphone`][services]. Si elles ciblent Android 14 ou plus, elles doivent compléter `FOREGROUND_SERVICE` par les permissions des types utilisés (`FOREGROUND_SERVICE_MICROPHONE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`).
- **Démarrage.** Pour une application ciblant Android 12 ou plus, [lancer ce service depuis l’arrière-plan exige une exception][depart]. Si elle cible Android 14 ou plus, [le système vérifie aussi le droit d’utiliser le micro à cet instant][usage]. En règle générale, une activité doit être visible au lancement. [Un appui sur une notification][usage] fait partie des exceptions. La simple réception d’un [message prioritaire][depart] ne donne pas accès au micro.
- **Verrouillage.** Même avec [une autorisation à usage unique][ponctuelle], le service lancé pendant que l’activité est visible peut conserver l’accès au micro en arrière-plan jusqu’à son arrêt. Une révocation de cette autorisation termine le processus.
- **Lecture écran éteint.** Si l’application [cible Android 15 ou plus][focus], demander la priorité audio nécessite d’être au premier plan ou d’exécuter un service de premier plan. Sur [Android 17][audio-17], les API de lecture concernées exigent une activité visible ou un tel service autre que `shortService`. Pour les applications ciblant Android 17 (API 37), ce service doit aussi avoir les droits liés à une utilisation active, par exemple après un geste explicite. Sinon, la lecture peut échouer sans erreur signalée.
- **Appel et casque.** [L’appel garde la priorité sur le micro][appel-android]. L’application peut [recevoir du silence ou changer d’entrée][silence]. À partir d’Android 12, [désactiver le micro pour tout l’appareil][interrupteur] produit aussi du silence sur les modèles compatibles. Sur ces versions, [un appel entrant peut couper le son d’une lecture multimédia en cours][sortie] si l’application détient la priorité audio. Cette règle ne couvre pas une lecture commencée pendant l’appel. Une [déconnexion Bluetooth ou filaire][casque] peut transférer le son au haut-parleur.

## Suspension, fermeture et arrêt forcé

| Situation | Effet documenté |
| --- | --- |
| iOS suspend le processus | iOS [désactive la session audio][veille-ios]. L’application reçoit le signal d’interruption à sa reprise. |
| La personne force la fermeture sur iOS | Le système [ne relance plus automatiquement l’application sur notification distante][relance] avant réouverture ou redémarrage du téléphone. [L’affichage d’une alerte par iOS][alerte] peut se faire sans exécuter l’application. |
| Android met le processus en cache | Le système peut [limiter son exécution ou le supprimer][processus]. Depuis Android 14, si [tous les processus de l’application sont gelés][gel], leurs connexions TCP sont fermées. Une liaison directe peut donc disparaître. |
| La personne retire la tâche des applications récentes sur Android | [`stopWithTask`][recents] détermine si ce geste arrête automatiquement le service. |
| La personne touche « Arrêter » dans le gestionnaire des tâches Android | Depuis Android 13, [cette commande][arret] retire toute l’application de la mémoire et coupe la lecture sans avertir l’application. |
| La personne force l’arrêt dans les réglages Android | L’application [reste arrêtée jusqu’à une interaction de la personne][force]. Depuis Android 15, le système annule aussi ses `PendingIntent`. [Firebase demande de la rouvrir][fcm-stop] et [recense des messages perdus][perte-fcm] après des tentatives infructueuses. |

## Parler et écouter en français hors ligne

### Reconnaissance

- **iOS.** [`SFSpeechRecognizer`][sf] dépend de la langue et de la disponibilité du service. Apple prévoit [une autorisation distincte de celle du micro][sf-autorisation]. La clé `NSSpeechRecognitionUsageDescription` reste obligatoire même en local. La propriété [`requiresOnDeviceRecognition`][sf-local] ne peut imposer le traitement local que si `supportsOnDeviceRecognition` vaut `true`. La [fiche de l’API][sf] invite à prévoir une limite d’une minute par requête. [À la WWDC 2019][sf-serveur], Apple exclut le traitement local des limites du serveur sur la durée et le nombre de requêtes. Cela ne garantit pas une écoute continue.
- **Depuis iOS 26.** [`SpeechAnalyzer`][analyzer] peut transcrire de longues conversations. Apple confirme que [la transcription s’effectue entièrement sur l’appareil][transcription-locale] et que [les modules de transcription n’envoient pas la voix à ses serveurs][sf-autorisation]. La présentation montre [quatre variantes régionales du français pour `SpeechTranscriber`][transcripteur] sans les nommer sur la diapositive. [`isAvailable`, `supportedLocales` et `installedLocales`][langues-ios] distinguent la compatibilité de l’appareil, les variantes prises en charge et celles déjà installées. Le [modèle peut nécessiter un téléchargement][modeles] avant de fonctionner hors ligne.
- **Android.** [`SpeechRecognizer`][asr] peut transmettre le son à un serveur et Google déconseille l’usage continu. Le moteur peut ignorer [`EXTRA_PREFER_OFFLINE`][preference]. Depuis l’API 31, [`isOnDeviceRecognitionAvailable`][local-support] vérifie la présence d’un moteur local et [`createOnDeviceSpeechRecognizer`][local] le sélectionne. Dès l’API 33, si le moteur répond à la requête, [`RecognitionSupport`][langues] distingue les langues installées, à télécharger, en attente et disponibles en ligne.
- **ML Kit.** [La liste des langues de cette autre API Google][mlkit] inclut `fr-FR` en mode Basic (bêta pour cette langue) et en mode Advanced sur certains appareils. Elle ne décrit pas les langues installées du moteur Android. [AICore peut refuser un traitement en arrière-plan][aicore], même avec un service de premier plan si l’interface est masquée.

### Synthèse et lecture vocale

- **iOS.** [`AVSpeechSynthesizer` génère la parole sur l’appareil][tts-ios]. Pour l’accessibilité, Apple [liste le français de Belgique, du Canada et de France][langues-voix]. [`speechVoices()`][voix-ios] donne les voix du téléphone et leur variante régionale. Le synthétiseur peut [utiliser la session audio de l’application ou une session gérée par le système][session-tts].
- **Android.** Google [liste le français de France et du Canada][fr-google] pour son moteur dans TalkBack. Le [moteur varie selon l’appareil][fr-google-voix]. Pour chaque [voix proposée][voix], [`isNetworkConnectionRequired()`][reseau] indique le besoin de réseau. Si [des données manquent][installation], le moteur peut échouer ou employer une autre voix. [`speak()`][parle] met le texte en file sans confirmer que la personne l’a entendu.

**Limites pour Vox.** Une voix française installée ne garantit pas la reconnaissance locale de `fr-CH` ([iOS][langues-ios], [Android][langues]). Même si les deux fonctions restent disponibles hors ligne, [la liaison au thread peut être coupée][gel]. Les commandes d’arrêt [iOS][stop-ios] et [Android][stop-android] coupent la lecture vocale et vident la file des phrases. Elles n’indiquent rien sur l’état de l’exécution dans le thread.

## Signaler une demande en attente

Une [alerte locale programmée sur iOS][local-ios] peut rappeler un événement connu. Pour une nouvelle demande distante, [Apple Push Notification service (APNs)][envoi] et [Firebase Cloud Messaging (FCM)][expediteur] exigent un expéditeur capable de détecter l’événement puis de le transmettre. **Déduction pour Vox.** Un service sur une machine de confiance pourrait assurer ce rôle s’il avait accès aux événements et aux droits d’envoi.

### iOS et APNs

- **Installation privée.** Une [Personal Team][distribution] gratuite permet des essais sur ses appareils, avec des profils valables sept jours. [Apple autorise les modes d’arrière-plan][droits] sur ces profils et réserve les notifications push aux membres de l’Apple Developer Program ou de l’Apple Developer Enterprise Program. La [distribution ad hoc sur appareils enregistrés][adhoc] existe sans mise en ligne sur l’App Store.
- **Envoi et affichage.** Après activation de [Push Notifications pour l’App ID][inscription] et attribution du droit [`aps-environment`][acces-ios], l’application transmet à l’expéditeur un jeton qui la désigne sur cet appareil. Le serveur [s’authentifie auprès d’APNs][envoi] par jeton ou certificat. Les alertes et les sons nécessitent [l’autorisation de la personne][alerte]. Avec une autorisation provisoire, la notification reste silencieuse et invisible sur l’écran verrouillé.
- **Délais et réveil.** [APNs peut réordonner ou perdre des notifications][livraison] et n’en conserve qu’une par identifiant d’application pour un appareil indisponible. Une [mise à jour silencieuse][silencieux] requiert le mode `remote-notification` et `content-available`. Elle peut être différée ou abandonnée. Si elle arrive, elle laisse au plus 30 secondes de traitement.

### Android et FCM

- **Installation privée.** Sur téléphone, [le client FCM][fcm] requiert Android 7 ou ultérieur, le Play Store installé et des services Google Play compatibles. Selon le mode d’inscription, l’application communique au [service d’envoi authentifié auprès de Firebase][expediteur] un jeton FCM ou [l’identifiant de son installation][enregistrement]. FCM n’exige pas une publication sur Google Play. [La vérification du développeur][hors-play] dépend du circuit et de la région. Pour une publication Google Play ciblant Android 14 ou plus, [Play Console exige une déclaration des types de services de premier plan][play].
- **Affichage.** La personne règle les [canaux depuis Android 8][canaux] et la [visibilité sur l’écran verrouillé][verrou]. Depuis Android 13, [`POST_NOTIFICATIONS`][permission] conditionne les alertes ordinaires. Un refus n’empêche pas de lancer un service de premier plan, qui doit toujours fournir sa notification. Hors exemption, seul le gestionnaire des tâches signale alors ce service.
- **Livraison.** Avec [`AndroidConfig` v1][fcm-v1], une notification reçue en arrière-plan va au volet système. Les données jointes arrivent à l’ouverture. Un message de données seul ne laisse que quelques secondes de traitement. Le [mode de veille Doze][priorite] peut retarder les messages ordinaires. [Un message peut expirer][validite]. La [préversion v2][fcm-v2] permet aux services Google Play d’afficher une alerte sans exécuter le code de l’application.

## Revenir au bon thread

- **iOS.** [`thread-id` sert au regroupement visuel][identifiant]. Le contenu de la notification peut inclure un identifiant distinct que l’application récupère [quand la personne agit][action]. Une action peut [exiger le déverrouillage][auth].
- **Android.** [Un appui peut ouvrir une activité][appui]. Google [signale un risque de réponse à la mauvaise conversation][reponse] si deux actions partagent le même `PendingIntent`. Faire varier uniquement les données supplémentaires de l’intention ne suffit pas à les distinguer. [Ouvrir une activité ou répondre directement exige le déverrouillage][deverrouillage].

### Client officiel T3 Code

Constats limités à la révision [`cde9d54ffd2fe7911a3188dfa38524e25f4a678c`](https://github.com/pingdotgg/t3code/tree/cde9d54ffd2fe7911a3188dfa38524e25f4a678c).

- **Guide.** Pour les [alertes en arrière-plan][guide] (fin, échec, approbation ou question), T3 Code exige T3 Connect sur le téléphone et l’hôte, *Publish agent activity* sur l’hôte et *Device Notifications* sur le téléphone. Un accès direct ou via Tailscale ne suffit pas. Sur Android, [forcer l’arrêt coupe leur réception jusqu’à réouverture][alertes-t3].
- **Compilation.** Le [README du client mobile][clone] indique que T3 Connect est facultatif et désactivé dans un clone neuf. La [variante iOS Personal Team][perso] omet le droit aux notifications push.
- **Code.** Le client [traite aussi un appui au démarrage à froid][navigation]. Il [valide le chemin][lien] `/threads/{environmentId}/{threadId}` ou [le reconstruit depuis ces deux identifiants][route]. Ce chemin distingue deux threads homonymes. Il ne précise pas quelle demande du thread attend encore une réponse.
- **Écart à éprouver.** Le [guide][alertes-t3] indique que les alertes ordinaires sont silencieuses au premier plan. Le [gestionnaire mobile][filtre] les masque pour le thread affiché et demande leur présentation sinon. Le [code Android][filtre-android] compare lui aussi la cible au thread visible. Ces conditions ne suffisent pas à prédire si B sera audible pendant la lecture de A.

**Limite pour Vox.** Le client officiel [transmet au relais][relais] son identifiant d’application et son jeton de notification quand ils sont disponibles. Ni ce code ni [le guide][guide] n’établissent qu’une application tierce puisse recevoir ces alertes ou réutiliser cet enregistrement. Si [APNs][livraison] ou [FCM][validite] perd ou retarde une alerte, un repli possible serait de consulter les demandes en attente à la réouverture, sous réserve que la connexion le permette.

## Ce qui reste à éprouver sur téléphone

- Après verrouillage, peut-on écouter A, interrompre sa lecture et dicter le tour suivant après un silence ? Que deviennent le micro, l’écho et la sortie si un appel arrive ou si le casque se déconnecte ?
- Sans réseau, quelles variantes, notamment `fr-FR` et `fr-CH`, restent utilisables en reconnaissance puis en synthèse, avec et sans modèles préinstallés ? Quelle précision sur des noms de threads proches ?
- Si deux threads portent le même titre, un appui ramène-t-il à la bonne demande de B, application ouverte ou relancée ? Que se passe-t-il si l’alerte arrive en double ou après résolution, ou si la personne a refusé les notifications ? Que reçoit-elle après une suspension ou un arrêt forcé, avant et après la réouverture ?

[duplex]: https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/playandrecord
[micro-android]: https://developer.android.com/develop/background-work/services/fgs/service-types#microphone
[alerte]: https://developer.apple.com/documentation/usernotifications/asking-permission-to-use-notifications
[fcm-v1]: https://firebase.google.com/docs/cloud-messaging/android/receive-messages
[dts-micro]: https://developer.apple.com/forums/thread/816408?answerId=877245022
[usage]: https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start#wiu-restrictions
[livraison]: https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns
[validite]: https://firebase.google.com/docs/cloud-messaging/customize-messages/setting-message-lifespan#message-lifetime
[micro-ios]: https://developer.apple.com/documentation/avfaudio/avaudioapplication/requestrecordpermission(completionhandler:)
[capture-ios]: https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/record
[lecture-ios]: https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/playback
[blocage]: https://developer.apple.com/documentation/coreaudiotypes/avaudiosession/errorcode/cannotstartrecording
[intent-ios]: https://developer.apple.com/documentation/appintents/audiorecordingintent
[appel-ios]: https://developer.apple.com/documentation/avfaudio/handling-audio-interruptions
[priorite-ios]: https://developer.apple.com/documentation/avfaudio/avaudiosession/setactive(_:options:)
[route-ios]: https://developer.apple.com/documentation/avfaudio/responding-to-audio-route-changes
[entree]: https://developer.android.com/media/platform/sharing-audio-input#pre-q-behavior
[fgs]: https://developer.android.com/develop/background-work/services/fgs/launch#promote-service
[lecture-android]: https://developer.android.com/develop/background-work/services/fgs/service-types#media
[services]: https://developer.android.com/develop/background-work/services/fgs/changes
[depart]: https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start#background-start-restriction-exemptions
[ponctuelle]: https://developer.android.com/training/permissions/requesting#one-time
[focus]: https://developer.android.com/media/optimize/audio-focus#audio-focus-12
[audio-17]: https://developer.android.com/about/versions/17/changes/bg-audio
[appel-android]: https://developer.android.com/media/platform/sharing-audio-input#voice_call_ordinary_app
[silence]: https://developer.android.com/media/platform/sharing-audio-input#configuration-changes
[interrupteur]: https://developer.android.com/training/permissions/explaining-access#toggles
[sortie]: https://developer.android.com/media/optimize/audio-focus#mute_current_audio_playback_for_incoming_phone_calls
[casque]: https://developer.android.com/media/platform/output#becoming-noisy
[veille-ios]: https://developer.apple.com/documentation/avfaudio/avaudiosession/interruptionnotification
[relance]: https://developer.apple.com/documentation/uikit/uiapplicationdelegate/application(_:didreceiveremotenotification:fetchcompletionhandler:)
[processus]: https://developer.android.com/guide/components/activities/process-lifecycle
[gel]: https://source.android.com/docs/core/perf/cached-apps-freezer
[recents]: https://developer.android.com/guide/topics/manifest/service-element#stopWithTask
[arret]: https://developer.android.com/develop/background-work/services/fgs/handle-user-stopping
[force]: https://developer.android.com/about/versions/15/behavior-changes-all#enhanced-stop-states
[fcm-stop]: https://firebase.google.com/docs/cloud-messaging/flutter/receive-messages
[perte-fcm]: https://firebase.google.com/docs/reference/fcmdata/rest/v1beta1/projects.androidApps.deliveryData/list#MessageOutcomePercents
[sf]: https://developer.apple.com/documentation/speech/sfspeechrecognizer
[sf-autorisation]: https://developer.apple.com/documentation/speech/asking-permission-to-use-speech-recognition
[sf-local]: https://developer.apple.com/documentation/speech/sfspeechrecognitionrequest/requiresondevicerecognition
[sf-serveur]: https://developer.apple.com/videos/play/wwdc2019/256/?time=101
[analyzer]: https://developer.apple.com/videos/play/wwdc2025/277/?time=109
[transcription-locale]: https://developer.apple.com/videos/play/wwdc2025/277/?time=773
[transcripteur]: https://developer.apple.com/videos/play/wwdc2025/277/?time=502
[langues-ios]: https://developer.apple.com/documentation/speech/speechtranscriber
[modeles]: https://developer.apple.com/documentation/speech/assetinventory
[asr]: https://developer.android.com/reference/android/speech/SpeechRecognizer
[preference]: https://developer.android.com/reference/android/speech/RecognizerIntent#EXTRA_PREFER_OFFLINE
[local-support]: https://developer.android.com/reference/android/speech/SpeechRecognizer#isOnDeviceRecognitionAvailable(android.content.Context)
[local]: https://developer.android.com/reference/android/speech/SpeechRecognizer#createOnDeviceSpeechRecognizer(android.content.Context)
[langues]: https://developer.android.com/reference/android/speech/RecognitionSupport#getInstalledOnDeviceLanguages()
[mlkit]: https://developers.google.com/ml-kit/genai/speech-recognition/android#supported-languages
[aicore]: https://developers.google.com/ml-kit/genai#background-usage
[tts-ios]: https://developer.apple.com/documentation/avfoundation/speech-synthesis
[langues-voix]: https://www.apple.com/ios/feature-availability/#accessibility-voiceover
[voix-ios]: https://developer.apple.com/documentation/avfaudio/avspeechsynthesisvoice
[session-tts]: https://developer.apple.com/documentation/avfaudio/avspeechsynthesizer/usesapplicationaudiosession
[fr-google]: https://support.google.com/accessibility/android/answer/11101402?hl=fr
[fr-google-voix]: https://support.google.com/accessibility/android/answer/6006983?hl=fr
[voix]: https://developer.android.com/reference/android/speech/tts/TextToSpeech#getVoices()
[reseau]: https://developer.android.com/reference/android/speech/tts/Voice#isNetworkConnectionRequired()
[installation]: https://developer.android.com/reference/android/speech/tts/TextToSpeech.Engine#KEY_FEATURE_NOT_INSTALLED
[parle]: https://developer.android.com/reference/android/speech/tts/TextToSpeech#speak(java.lang.CharSequence,%20int,%20android.os.Bundle,%20java.lang.String)
[stop-ios]: https://developer.apple.com/documentation/avfaudio/avspeechsynthesizer/stopspeaking(at:)
[stop-android]: https://developer.android.com/reference/android/speech/tts/TextToSpeech#stop()
[local-ios]: https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app
[envoi]: https://developer.apple.com/documentation/usernotifications/setting-up-a-remote-notification-server
[expediteur]: https://firebase.google.com/docs/cloud-messaging/server-environment
[distribution]: https://developer.apple.com/help/account/basics/about-your-developer-account/
[droits]: https://developer.apple.com/help/account/reference/supported-capabilities-ios/
[adhoc]: https://developer.apple.com/help/account/devices/devices-overview/
[inscription]: https://developer.apple.com/documentation/usernotifications/registering-your-app-with-apns
[acces-ios]: https://developer.apple.com/documentation/bundleresources/entitlements/aps-environment
[silencieux]: https://developer.apple.com/documentation/usernotifications/pushing-background-updates-to-your-app
[fcm]: https://firebase.google.com/docs/cloud-messaging/android/get-started
[enregistrement]: https://firebase.google.com/docs/cloud-messaging/android/get-started#access-firebase-installation-id
[hors-play]: https://developer.android.com/developer-verification#timeline
[play]: https://support.google.com/googleplay/android-developer/answer/13392821?hl=fr
[canaux]: https://developer.android.com/develop/ui/compose/notifications#ManageChannels
[verrou]: https://developer.android.com/develop/ui/compose/notifications#lockscreenNotification
[permission]: https://developer.android.com/develop/ui/compose/notifications/notification-permission
[priorite]: https://firebase.google.com/docs/cloud-messaging/android-message-priority
[fcm-v2]: https://firebase.google.com/docs/cloud-messaging/send/v2-api#send-remotenotification-message
[identifiant]: https://developer.apple.com/documentation/usernotifications/generating-a-remote-notification
[action]: https://developer.apple.com/documentation/usernotifications/handling-notifications-and-notification-related-actions
[auth]: https://developer.apple.com/documentation/usernotifications/unnotificationactionoptions/authenticationrequired
[appui]: https://developer.android.com/develop/ui/compose/notifications/create-notification#tap
[reponse]: https://developer.android.com/develop/ui/compose/notifications/create-notification#add-reply-action
[deverrouillage]: https://developer.android.com/develop/ui/compose/notifications#ActionsRequireUnlockedDevice
[guide]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/mobile-notifications.md#L1-L9
[alertes-t3]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/mobile-notifications.md#L11-L20
[clone]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/README.md#L1-L21
[perso]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/README.md#L98-L100
[navigation]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/agent-awareness/notificationNavigation.ts#L18-L49
[lien]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/agent-awareness/notificationPayload.ts#L37-L74
[route]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/agent-awareness/notificationPayload.ts#L84-L118
[filtre]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/agent-awareness/foregroundNotificationBehavior.ts#L19-L28
[filtre-android]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/modules/t3-agent-notifications/android/src/main/java/expo/modules/t3agentnotifications/AgentNotifications.kt#L152-L177
[relais]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/agent-awareness/remoteRegistration.ts#L735-L788
