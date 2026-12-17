# CarPlay et Android Auto admettent-ils ce type d’assistant vocal ?

Recherche documentaire du 17 décembre 2026 pour [Vox · Piloter plusieurs threads T3 Code à la voix depuis son téléphone](https://github.com/creolabshq/vox/issues/1).

**CarPlay prévoit [une catégorie pour les assistants vocaux][p5], sous réserve de [l’accord d’Apple][p14]. Android Auto ne publie [aucune catégorie][categories] pour piloter des agents de développement.** En Bluetooth seul, [A2DP][a2dp] peut acheminer la lecture vocale vers les haut-parleurs sans garantir l’accès au [micro mains libres][bt].

## CarPlay

Les pages indiquées sont celles du [*CarPlay Developer Guide* du 13 octobre 2026][p5], couverture comprise.

- **Catégorie.** Pour le dialogue avec le coordinateur, Vox pourrait demander la catégorie [*Voice-based conversational*][p5]. Le droit [`com.apple.developer.carplay-voice-based-conversation`][entitlement] existe depuis iOS 26.4 ([p. 15][p15]). Les catégories voisines visent la [lecture de contenus][p6], la [messagerie courte, les appels VoIP ou les tâches qui aident à conduire][p7].
- **Interaction.** La voix doit primer dès l’ouverture. L’app répond aux demandes et effectue des actions. Apple limite la session audio aux échanges vocaux actifs et recommande de ne pas afficher les réponses en texte ou en images ([p. 9][p9]). Les parcours doivent [être pertinents en conduite et fonctionner sans toucher à l’iPhone ni afficher le contenu des messages][p6], [même si l’iPhone est verrouillé](https://developer.apple.com/design/human-interface-guidelines/carplay#iPhone-interactions). **Il reste à confirmer qu’Apple accepterait la bascule entre threads et la validation d’actions de développement.**
- **Admission et distribution.** CarPlay [étend l’app iPhone][p13]. Il faut demander le droit de la catégorie, accepter le *CarPlay Entitlement Addendum* et, après examen par Apple, intégrer le droit accordé au profil de provisionnement, même pour le simulateur ([p. 14][p14]). La soumission à l’App Store passe par [App Store Connect][p68]. Pour [TestFlight, § 2.2](https://developer.apple.com/app-store/review/guidelines/#beta-testing), Apple attend une app destinée à une diffusion publique.

**Micro quand CarPlay est actif.** Apple demande de désactiver l’enregistrement, sauf pour la saisie vocale des apps CarPlay de navigation ou de conversation ([p. 31][p31]). Ces apps doivent afficher [`CPVoiceControlTemplate`](https://developer.apple.com/documentation/carplay/cpvoicecontroltemplate) [pendant toute l’interaction vocale][p28]. Le guide [limite la navigation dans l’interface à trois niveaux pour la catégorie conversationnelle et étend ce modèle à d’autres catégories sous iOS 27][p16]. Cette extension ne modifie pas explicitement la règle de capture. Une app ordinaire restée sur l’iPhone ne peut donc pas compter sur le micro du téléphone ou de la voiture comme solution de repli.

## Android Auto

**Catégories.** Android Auto [projette l’interface d’une app du téléphone](https://developer.android.com/training/cars#auto). [PC-1](https://developer.android.com/docs/quality-guidelines/car-app-quality#PC-1) limite toutes les apps aux fonctions des [catégories admises][categories]. Les [médias](https://developer.android.com/training/cars#media) permettent de parcourir et de lire des contenus audio. La [commande d’objets connectés](https://developer.android.com/docs/quality-guidelines/car-app-quality#IT-1) vise notamment des actions simples sur des appareils. Aucun de ces usages ne couvre explicitement le dialogue avec un agent de développement.

- **Messagerie.** [MF-4](https://developer.android.com/docs/quality-guidelines/car-app-quality#MF-4) impose des échanges courts. [MF-5](https://developer.android.com/docs/quality-guidelines/car-app-quality#MF-5), propre à la messagerie, exige un service entre pairs et exclut les simples services d’alertes. Google décrit des [échanges entre utilisateurs](https://developer.android.com/training/cars/communication/notification-messaging#concepts) sans préciser si un agent logiciel compte comme pair. La seule alerte d’une demande en attente ne remplit donc pas cette condition.
- **Distribution.** Les [notifications de messagerie](https://developer.android.com/training/cars#notitfication-messaging), publiables en production, permettent la lecture vocale et renvoient [la transcription d’une réponse dictée](https://developer.android.com/training/cars/communication/notification-messaging#workflow). La [messagerie par modèles](https://developer.android.com/training/cars#templated-messaging), qui [exige aussi les notifications](https://developer.android.com/training/cars/communication/templated-messaging#support-notification-messaging), et les [appels](https://developer.android.com/training/cars#calling) se limitent aux tests internes et fermés. Si l’une de ces deux interfaces exige de consulter le téléphone, [VI-1](https://developer.android.com/docs/quality-guidelines/car-app-quality#VI-1) impose un message invitant à attendre de pouvoir le faire en sécurité.
- **Examen.** Google Play [inscrit automatiquement l’app déclarant Android Auto](https://developer.android.com/training/cars/distribute#opt-in-auto). Le [contrôle spécifique aux voitures](https://developer.android.com/training/cars/distribute#understand-review) est absent en partage ou test interne, non bloquant en test fermé et bloquant en test ouvert et en production. En véhicule, [une source de confiance](https://developer.android.com/training/cars/testing#real-vehicles) est requise pour les apps utilisant la bibliothèque Android for Cars.

**Micro du véhicule.** Google décrit [un assistant intégré à une app](https://developers.google.com/cars/design/create-apps/apps-for-drivers/plan-communications#voice). Il recommande d’identifier clairement cet assistant, de laisser la personne déclencher ou arrêter la saisie et de cesser d’enregistrer dès qu’elle finit de parler. `CarAudioRecord` exige [l’autorisation `RECORD_AUDIO`](https://developer.android.com/training/cars/apps/library/car-microphone#declare-record) et la [priorité audio](https://developer.android.com/training/cars/apps/library/car-microphone#audio-focus). La capture doit cesser si l’app perd cette priorité. Cette possibilité technique ne crée pas de catégorie supplémentaire au sens de [PC-1](https://developer.android.com/docs/quality-guidelines/car-app-quality#PC-1).

## Téléphone connecté au véhicule

**Commandes mains libres.** Dans CarPlay, un appui prolongé sur le bouton de commande vocale du volant active [Siri](https://support.apple.com/fr-fr/guide/iphone/iph0aa8c80e6/ios#iph28bcf002b). Dans Android Auto, il active [Gemini ou l’Assistant Google](https://support.google.com/androidauto/answer/6348083?hl=fr). Ces guides ne documentent aucun accès direct à Vox par ce bouton ou par mot d’éveil.

**iPhone hors CarPlay.** [`playAndRecord`](https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/playandrecord) permet de parler et d’écouter simultanément ou à tour de rôle. La lecture en arrière-plan requiert le mode `audio`. [A2DP][a2dp] ne transporte que la sortie. [`allowBluetoothHFP`](https://developer.apple.com/documentation/avfaudio/avaudiosession/categoryoptions-swift.struct/allowbluetoothhfp) ajoute les micros mains libres compatibles aux entrées possibles. Le [routage effectif](https://developer.apple.com/documentation/avfaudio/responding-to-audio-route-changes) reste à vérifier.

**Autorisation du micro sous iOS.** Avec ou sans CarPlay, Apple demande [un motif d’accès au micro et un consentement explicite](https://developer.apple.com/documentation/avfaudio/avaudioapplication/requestrecordpermission%28completionhandler%3A%29) ainsi qu’[un indicateur visuel ou sonore pendant la capture](https://developer.apple.com/app-store/review/guidelines/#2.5.14).

**Téléphone Android.** Les [profils de diffusion A2DP et mains libres HFP][bt] sont distincts. Pour les communications, [`setCommunicationDevice`](https://developer.android.com/reference/android/media/AudioManager#setCommunicationDevice(android.media.AudioDeviceInfo)) permet de demander une sortie disponible. Android choisit l’entrée associée. Une autre app peut [rendre la capture muette ou changer le micro](https://developer.android.com/media/platform/sharing-audio-input#configuration-changes).

Pour continuer à capter la voix en arrière-plan, Android prévoit [`RECORD_AUDIO` et un service de premier plan de type `microphone`](https://developer.android.com/develop/background-work/services/fgs/service-types#microphone), à lancer depuis une activité visible [sauf exceptions](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start#wiu-restrictions). [Google Play](https://support.google.com/googleplay/android-developer/answer/13392821?hl=fr#declare) cite les commandes d’assistant sans sauvegarde audio et exige la déclaration du service pour les apps ciblant Android 14 ou plus.

## Interruption et reprise

- **iOS.** [Apple distingue](https://developer.apple.com/design/human-interface-guidelines/carplay#Audio) un appel, après lequel une lecture en cours peut reprendre, d’une nouvelle liste de lecture lancée par Siri, qui la remplace. [`AVAudioSession`](https://developer.apple.com/documentation/avfaudio/handling-audio-interruptions) signale les interruptions sous iOS 26 et fournit une recommandation de reprise sous iOS 27. La [reconnexion de l’interface CarPlay][p33] et les [changements d’entrée et de sortie audio](https://developer.apple.com/documentation/avfaudio/responding-to-audio-route-changes) sont des événements distincts.
- **Android.** [Demander la priorité audio](https://developer.android.com/media/optimize/audio-focus#audio-focus-12) en ciblant Android 15 ou plus exige que l’app ou un service soit au premier plan. Après une [perte temporaire](https://developer.android.com/media/optimize/audio-focus#audio-focus-change), la lecture peut reprendre au retour de la priorité. Après une perte définitive, la personne doit la relancer. La déconnexion [annule le choix du périphérique](https://developer.android.com/reference/android/media/AudioManager#setCommunicationDevice(android.media.AudioDeviceInfo)) et [peut renvoyer la lecture sur le haut-parleur du téléphone](https://developer.android.com/media/platform/output#becoming-noisy). [`CarConnection`](https://developer.android.com/training/cars/apps/library/connection-api) renseigne sur la projection, sans garantir le retour du micro.

## À éprouver à l’arrêt

Cette étude ne comporte ni essai sur appareil ni demande d’admission. Elle ne permet pas de conclure qu’un usage au volant serait sûr.

1. Téléphone verrouillé, en Bluetooth seul puis avec projection autorisée, quel micro capte la voix et quel haut-parleur diffuse la réponse ? Peut-on lancer et couper l’échange sans toucher au téléphone ?
2. Après un appel, une intervention de l’assistant système ou une reconnexion, quelles conditions permettent de reprendre l’écoute et la capture ? Une réponse risque-t-elle d’être diffusée sur le haut-parleur du téléphone à la déconnexion ?
3. Pendant la lecture vocale d’une réponse du thread A, le thread B, de même titre, attend une décision. Si la liaison se coupe pendant la bascule, peut-on identifier le thread actif et répondre une seule fois à la demande de B, sans interrompre l’exécution de A ?

[p5]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=5
[p6]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=6
[p7]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=7
[p9]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=9
[p13]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=13
[p14]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=14
[p15]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=15
[p16]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=16
[p28]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=28
[p31]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=31
[p33]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=33
[p68]: https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf#page=68
[entitlement]: https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.carplay-voice-based-conversation
[a2dp]: https://developer.apple.com/documentation/avfaudio/avaudiosession/categoryoptions-swift.struct/allowbluetootha2dp
[categories]: https://developer.android.com/training/cars#supported-app-categories
[bt]: https://developer.android.com/develop/connectivity/bluetooth/profiles
