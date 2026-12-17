# Que peut-on réutiliser de l’interface T3 Code et de Voice Ring ?

17 décembre 2026 · Analyse statique des sources publiques de [T3 Code `cde9d54`][t3] et [Libraries.dev `9194b0e`][lib]. Aucun essai d’intégration ni choix de produit.

**T3 Code partage les règles de classement entre [web][web-list] et [mobile][mobile-list].** Les lignes de la liste ont des implémentations distinctes en [React DOM][web-button] et en [React Native][mobile-button]. Voice Ring propose [un rendu React web et un rendu SwiftUI][rn-soon]. Le port React Native reste annoncé pour plus tard.

**Le niveau sonore suffit pour animer l’anneau.** La [dictée mobile de T3 Code][meter-session] le [ramène entre 0 et 1][normalize]. Une mesure absente et un son inférieur à −60 dB donnent tous deux zéro. [Voice Ring en React][ring-api] et [VoiceRingKit en SwiftUI][swift-api] acceptent cette valeur sans ouvrir un second micro ni charger de modèle.

**La lecture vocale ne fournit pas toujours cette mesure.** Le [contrat de lecture][playback-contract] la rend facultative. Sur mobile, [selon le fournisseur][player-choice], le lecteur [suit les mesures transmises par l’environnement][env-measure] ou utilise la [voix du système, sans niveau sonore exposé][system-playback]. Un libellé « Lecture en cours » reste envisageable dans les deux cas.

## T3 Code · Ce que les clients partagent

**Liste et identité.** Dans `@t3tools/client-runtime`, [`partitionThreadList`][partition] répartit les threads entre `pinned`, `active`, `working`, `snoozed` et `settled`. La section [`working` est configurable][working]. La section `active` peut contenir plusieurs threads. Dans le [scénario de Vox][map], le **thread actif** est celui que la personne a choisi pour parler. Deux homonymes restent distincts grâce à la [paire `environmentId`, `threadId`][identity].

**Activité et demande en attente.** [Le calcul du statut][status] donne priorité aux approbations (`approval`), questions (`input`), actions externes (`action`) et demandes d’invités (`request`), avant la connexion et l’exécution. Un thread peut être en préparation (`preparing`), en cours (`working`), en attente (`waiting`), limité (`limited`) ou en échec (`failed`). L’attente peut concerner un autre thread. [Un échec déjà consulté][row-status] peut s’afficher comme `ready`. Le web distingue aussi [connexion, reconnexion et mode hors ligne][web-unseen]. L’indicateur [`Done`][web-badges] tient compte de la dernière visite.

**Limite.** L’[indicateur seul][status] ne prouve ni que la connexion est disponible ni qu’une réponse est possible. La carte d’[approbation][approval] exige une demande `live` et [transmet son identifiant si l’action est permise][mobile-approval]. La carte de question [désactive la réponse si la demande ne peut plus être reprise][question]. Le résumé d’un sous-agent peut [omettre l’identifiant de sa demande][subrequest].

**Portée du code.** [`normalizeVoiceInputDecibels`][normalize] est une fonction TypeScript autonome. [`resolveThreadListSection`][section] classe à partir de quatre booléens. Le [paquet complet est marqué `private`][runtime] et dépend [d’autres paquets du même dépôt][runtime-deps]. Le [port expérimental Nitro][nitro] réutilise ce paquet tel quel en remplaçant les couches propres à la plateforme.

| Surface | Éléments observés | Dépendances à adapter |
| --- | --- | --- |
| React web et bureau | [`Sidebar`][web-row] choisit la forme de la ligne. Dans `SidebarThreadRow`, [`ThreadTopStatusLabel`][web-label] associe icône, libellé et parfois durée. Les [styles de ligne][web-style] distinguent la ligne courante, la sélection et le focus. | [React DOM et TanStack Router][web-router], [Effect et dnd-kit][web-dnd], [variables de thème][web-tokens] et [Tailwind][web-css]. Un compagnon Electron indépendant ne reçoit pas automatiquement le [pont de l’application T3 Code][bridge] ni son [script de préchargement][web-window]. |
| React Native dans `apps/mobile` | [`HomeScreen`][mobile-home] et [`ThreadNavigationSidebar`][mobile-sidebar] affichent `ThreadListRow`. [`ThreadRowStatus`][mobile-row-status] associe aux [approbations un bouclier et aux questions un point d’interrogation indigo][mobile-labels]. | [LegendList, Reanimated, gestes et état partagé][mobile-deps], [Expo et modules locaux][mobile-expo], [thèmes Uniwind][mobile-css]. Le client complet [exige une compilation native][expo-client]. Les [séparateurs et arrondis][mobile-style] varient [sur Android][android-style]. |
| SwiftUI | Les [champs d’une ligne][fields] et la [priorité des états][status] décrivent des comportements transposables. | Les lignes étudiées sont des [éléments HTML avec rôle de bouton et gestion du clavier][web-button] ou des [contrôles React Native avec actions accessibles][mobile-button]. Une vue SwiftUI équivalente reste à écrire. |

### Réglages et commandes

- **Apparence.** Les [thèmes mobiles sont distincts][appearance]. Les éditeurs [web][web-layout] et [mobile][mobile-layout] règlent les informations visibles. Par défaut, le [nom du projet est masqué sur mobile][mobile-default] et [visible sur le web][web-default]. Deux homonymes peuvent donc rester difficiles à distinguer.
- **Voix.** La [dictée remplit un brouillon][dictation]. L’envoi d’un enregistrement dépend du modèle. Les réglages permettent de choisir [un micro sur le web][microphones] et [où transcrire sur mobile][mobile-setting].
- **Lecture vocale.** On peut régler [la voix et la vitesse sur le web][web-read] et [la lecture en arrière-plan sur mobile][mobile-read]. L’écran mobile indique que quitter le thread arrête la lecture. [Arrêter la lecture][stop-reading] libère le [lecteur][stop-player]. [Interrompre l’exécution][stop-run] appelle une autre commande.
- **Alertes.** [Le web et le bureau][web-alerts] permettent de choisir le son, la notification, les deux ou aucun. Pour les [notifications mobiles en arrière-plan][mobile-alerts], T3 Code documente T3 Connect, la publication d’activité et l’autorisation des notifications. Une connexion directe seule ne suffit pas.

## Voice Ring · Effet, portage et limites

[Jakub Antalik][author] associe son paquet à la [fiche Voice Ring][site]. Le [registre npm][npm] publie [`voice-ring` 0.2.0][voice-pkg]. Ses [variantes `ring` et `mono`][variants] viennent de [Voice Orbs][ring-origin]. L’aperçu « SwiftUI » du site [exécute le moteur web][preview] dans un cadre de téléphone.

| Plateforme | Ce que les sources permettent d’établir |
| --- | --- |
| React web, y compris dans une fenêtre Electron | Le paquet requiert [React et React DOM 18 ou plus][peers]. Il dessine sur [Canvas 2D][canvas] et conserve le dessin [sans réfraction si WebGL manque][webgl]. Un [`MediaStream` prime sur un `AnalyserNode`, qui prime sur `level`][ring-api]. Avec le niveau seul, [le spectre est simulé][bands]. |
| React Native | Le site [annonce le port pour plus tard][rn-soon]. Le composant exige un [canvas HTML][aria]. [`resolvePreset`][vr-export] expose [`frame`][frames], qui [calcule les formes indépendamment du dessin][geometry]. Il resterait à dessiner les formes et à relier la source audio, ou à intégrer une [vue native][rn-view] sur iOS. |
| SwiftUI | Le [paquet Swift][swift-package] expose `VoiceRingKit` pour iOS 17+ et macOS 14+. [`VoiceCore` embarque le shader Metal][metal] à compiler avec Xcode. La vue accepte [`.level`, `.meter` ou `.silence`][swift-api]. Sur iOS, [`VoiceMeter.start()`][meter-start] demande le micro et reconfigure la session audio partagée. |

**Limite du signal.** L’application fournit [`idle`, `listening`, `speaking` ou `processing`][ring-states]. L’anneau a la même apparence en écoute et en lecture. Le silence peut ressembler au repos. Sur le web, si le micro reste fourni en `stream`, [passer à `speaking` ne sélectionne pas le niveau du lecteur][reduce-web]. Au repos et pendant le traitement, le rendu ignore le signal. L’arrêt effectif de la capture relève de commandes distinctes [sur le web][mic-stop] et [en Swift][meter-stop].

## Droits de réutilisation

- **T3 Code.** La [licence MIT][t-mit] permet de copier, modifier et distribuer le code en conservant les mentions de copyright et d’autorisation dans les copies ou parties substantielles. La [politique de marque][trademark] réserve les noms, logos, icônes d’application et signes visuels distinctifs de T3. Elle demande une identité propre et une indication claire du caractère non officiel d’un dérivé publié. Les [notices des dépendances][notices] restent à examiner pour les éléments retenus.
- **Effet seul.** La [licence MIT du paquet][v-mit] couvre le code de Voice Ring et de [`VoiceRingKit`][emotion-site], avec la même obligation de conservation des mentions. La [licence des modèles][model-scope] exclut explicitement ces deux bibliothèques. Les [exports Studio et préréglages Pro][studio] relèvent du forfait.
- **Direction.** [`VoicePositionKit` et `VoicePosition.mfxl`][model-scope] relèvent de la licence des modèles 1.8. Elle autorise sans forfait [le développement, l’évaluation et certains usages non commerciaux][free], exige [un forfait adapté à la diffusion commerciale][plan] et [interdit la redistribution autonome, notamment dans un dépôt public][distribution]. La [fiche][position-doc] indique une estimation automatique quand `direction` vaut `nil`. Le [code Swift][position-code] et le [guide du module][vr-nil] indiquent un retour au centre. L’auteur ne rapporte une [validation du modèle que sur iPhone 15 Pro][position-limit].
- **Émotion.** La [fiche annonce `VoiceRingEmotion` sous MIT][emotion-site]. Un [en-tête du module][emotion-header] demande de vérifier les droits de la source Pro avant publication. Cette réserve reste à lever. Les [modèles Core ML sont fournis séparément avec Pro][emotion-files]. Pour `emotion2vec+`, [FunASR][funasr] impose de créditer la source et l’auteur et de conserver le nom du modèle. La [fiche de `roberta-base-go_emotions`][roberta] indique la licence MIT et l’anglais comme langue du modèle. Les droits sur les fichiers convertis effectivement livrés restent à vérifier.

## Accessibilité

**Commandes audio.** T3 Code masque le tracé sonore aux lecteurs d’écran sur [le web][web-wave] et pour la [lecture mobile][mobile-wave]. Sur mobile, la dictée propose un [bouton d’arrêt nommé][mic-button] et [distingue préparation, enregistrement, transcription et erreur][mobile-voice].

**Annonces.** Lors d’une bascule, [T3 Code garde le silence sur l’état initial puis évite de répéter une demande déjà annoncée][announcements]. Le web [annonce aussi les changements des autres threads][background] dans une [région `aria-live`][live]. Sur mobile, [le lecteur d’écran reçoit les changements de la vue active][mobile-live]. Ces mécanismes ne garantissent donc pas l’[annonce de la cible lors d’une bascule][map].

**Anneau.** [React][aria] et [SwiftUI][swift-canvas] exposent une image avec un libellé d’état, en anglais par défaut côté [web][aria-en] et [natif][swift-en]. Avec [la réduction des animations][reduced-pref], le niveau peut encore modifier le dessin [sur le web][web-move] et [en Swift][reduce-swift]. Pour le web, les WCAG demandent de rendre les [messages d’état perceptibles sans déplacer le focus][wcag-status] et de [compléter les indications de couleur][wcag-color].

## Barre des menus macOS

[Electron 44.12.2, utilisé par T3 Code][desktop-version], fournit [`Tray` pour la barre des menus][tray]. L’icône est indépendante du [menu d’application de T3 Code][app-menu]. Le processus principal peut créer cette icône après l’initialisation, en [conserver la référence et lui associer un menu natif][tray-menu]. macOS accepte un [titre à côté de l’icône][tray-title] et un [libellé accessible par commande][menu-a11y]. Une [fenêtre `BrowserWindow`][window] pourrait héberger le [canvas React][canvas] à côté de ce menu.

En natif, Apple propose [`MenuBarExtra` dès macOS 13, avec un style fenêtre][apple-menu]. Intégrer l’anneau Swift élève le minimum à [macOS 14][swift-package]. Apple documente aussi [`NSStatusItem` dans AppKit][appkit] et prévient que l’espace disponible peut limiter la visibilité de l’icône.

## Points à éprouver

- **Bascule.** Dans le [scénario des deux threads homonymes][map], B demande une décision pendant la lecture de A. Vérifier qu’on peut rester sur A, identifier B malgré un [libellé sans projet][mobile-label], y répondre si la demande reste valide, puis revenir à A.
- **Accessibilité.** Distinguer écoute, lecture et silence avec VoiceOver, TalkBack et les animations réduites. Évaluer un libellé localisé fixe lorsque [le niveau manque][playback-contract] et vérifier qu’une [annonce d’état][mobile-live] ne double pas la lecture.
- **Arrêt.** Vérifier que [couper la lecture][stop-player] laisse l’exécution intacte et que [fermer la fenêtre][window-life] conserve les commandes attendues du compagnon sans laisser le micro ouvert. Le [routage audio][meter-start] et l’[accès aux threads depuis un compagnon][bridge] restent à établir séparément.

[t3]: https://github.com/pingdotgg/t3code/tree/cde9d54ffd2fe7911a3188dfa38524e25f4a678c
[lib]: https://github.com/Jakubantalik/Libraries.dev/tree/9194b0e215390773abbc753da506b35a081ad501
[web-list]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/Sidebar.tsx#L41-L49
[mobile-list]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/threadList.ts#L26-L57
[web-button]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/sidebar/SidebarThreadRow.tsx#L1924-L1955
[mobile-button]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/thread-list-items.tsx#L2420-L2440
[rn-soon]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/sites/home/voice-ring.html#L371-L377
[meter-session]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/voice-input/voiceInputSession.ts#L339-L348
[normalize]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/voice-input/voiceInputMetering.ts#L1-L13
[ring-api]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/types.ts#L26-L54
[swift-api]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/ports/ios/VoiceRingKit/Sources/VoiceCore/View/VoiceStyle.swift#L32-L39
[playback-contract]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/readAloud.ts#L61-L74
[player-choice]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/read-aloud/playback.ts#L166-L179
[env-measure]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/read-aloud/playback.ts#L208-L219
[system-playback]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/read-aloud/playback.ts#L95-L116
[partition]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/state/threadList.ts#L200-L248
[working]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/thread-sidebar.md?plain=1#L34-L46
[map]: https://github.com/creolabshq/vox/issues/1
[identity]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/environment/scoped.ts#L18-L36
[status]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/state/threadStatus.ts#L57-L110
[row-status]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/state/threadStatus.ts#L112-L118
[web-unseen]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/sidebar/SidebarThreadRow.tsx#L816-L849
[web-badges]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/sidebar/SidebarThreadRow.tsx#L745-L813
[approval]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/PendingApprovalCard.tsx#L44-L54
[mobile-approval]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/PendingApprovalCard.tsx#L140-L149
[question]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/PendingUserInputCard.tsx#L133-L139
[subrequest]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/backgroundThreadAnnouncement.ts#L30-L45
[section]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/state/threadList.ts#L119-L130
[runtime]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/package.json#L1-L9
[runtime-deps]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/package.json#L824-L840
[nitro]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile-nitro/README.md?plain=1#L1-L15
[web-row]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/Sidebar.tsx#L3911-L3942
[web-label]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/sidebar/SidebarThreadRow.tsx#L852-L876
[web-style]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/sidebar/SidebarThreadRow.tsx#L1307-L1327
[web-router]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/Sidebar.tsx#L89-L102
[web-dnd]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/sidebar/SidebarThreadRow.tsx#L3-L17
[web-tokens]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/index.css#L303-L309
[web-css]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/index.css#L1-L3
[bridge]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/custom-frontends.md?plain=1#L28-L32
[web-window]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/desktop/src/window/DesktopWindow.ts#L526-L534
[mobile-home]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/home/HomeScreen.tsx#L771-L795
[mobile-sidebar]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/ThreadNavigationSidebar.tsx#L590-L614
[mobile-row-status]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/thread-list-items.tsx#L2214-L2229
[mobile-labels]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/thread-list-items.tsx#L176-L264
[mobile-deps]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/ThreadNavigationSidebar.tsx#L22-L47
[mobile-expo]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/package.json#L74-L85
[mobile-css]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/global.css#L1-L23
[expo-client]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/README.md?plain=1#L6-L10
[mobile-style]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/thread-list-row-appearance.ts#L7-L19
[android-style]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/thread-list-row-appearance.android.ts#L7-L21
[fields]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/threadRowLayout.ts#L23-L45
[appearance]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/appearance.md?plain=1#L3-L11
[web-layout]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/settings/SidebarRowLayoutRow.tsx#L124-L141
[mobile-layout]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/settings/SettingsThreadRowsRouteScreen.tsx#L433-L463
[mobile-default]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/threadRowLayout.ts#L80-L87
[web-default]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/shared/src/sidebarRowLayout.ts#L46-L62
[dictation]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/voice-input.md?plain=1#L3-L9
[microphones]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/settings/VoiceSettingsPanel.tsx#L1816-L1834
[mobile-setting]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/settings/SettingsVoiceRouteScreen.tsx#L285-L304
[web-read]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/settings/ReadAloudSettingsSection.tsx#L885-L926
[mobile-read]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/settings/ReadAloudSection.tsx#L261-L317
[stop-reading]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/read-aloud/ReadAloudBar.tsx#L182-L199
[stop-player]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/readAloud.ts#L452-L470
[stop-run]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/ThreadDetailScreen.tsx#L810-L820
[web-alerts]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/settings/NotificationSettings.tsx#L16-L49
[mobile-alerts]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/mobile-notifications.md?plain=1#L3-L9
[author]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/package.json#L56-L63
[site]: https://libraries.dev/voice-ring
[npm]: https://registry.npmjs.org/voice-ring/0.2.0
[voice-pkg]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/package.json#L1-L4
[variants]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/VoiceRing.tsx#L12-L28
[ring-origin]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/README.md?plain=1#L66-L70
[preview]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/sites/home/src/voice-ring.tsx#L9-L15
[peers]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/package.json#L42-L45
[canvas]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/VoiceOrb.tsx#L219-L226
[webgl]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/engine/refract.ts#L1-L7
[bands]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/voice.ts#L160-L180
[aria]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/VoiceOrb.tsx#L421-L428
[vr-export]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/index.ts#L6-L12
[frames]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/presets.ts#L91-L110
[geometry]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/engine/types.ts#L56-L61
[rn-view]: https://reactnative.dev/docs/0.88/native-platform
[swift-package]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/Package.swift#L15-L31
[metal]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/Package.swift#L63-L81
[meter-start]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/ports/ios/VoiceRingKit/Sources/VoiceCore/Audio/VoiceMeter.swift#L57-L75
[ring-states]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/types.ts#L14-L24
[reduce-web]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/VoiceOrb.tsx#L313-L346
[mic-stop]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/useMicrophone.ts#L67-L73
[meter-stop]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/ports/ios/VoiceRingKit/Sources/VoiceCore/Audio/VoiceMeter.swift#L125-L138
[t-mit]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/LICENSE#L1-L13
[trademark]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/TRADEMARK.md?plain=1#L3-L19
[notices]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/docs/user/open-source-licenses.md?plain=1#L3-L8
[v-mit]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/LICENSE#L1-L13
[model-scope]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/LICENSE-MODEL.md?plain=1#L3-L20
[studio]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/README.md?plain=1#L54-L56
[free]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/LICENSE-MODEL.md?plain=1#L48-L59
[plan]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/LICENSE-MODEL.md?plain=1#L61-L83
[distribution]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/LICENSE-MODEL.md?plain=1#L98-L113
[position-doc]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/sites/home/voice-ring.html#L555-L564
[position-code]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/ports/ios/VoiceRingKit/Sources/VoiceCore/Audio/VoiceFollower.swift#L165-L173
[vr-nil]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/ports/ios/VoiceRingKit/README.md?plain=1#L96-L102
[position-limit]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/ports/ios/VoiceRingKit/README.md?plain=1#L73-L82
[emotion-site]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/sites/home/voice-ring.html#L569-L570
[emotion-header]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/ports/ios/VoiceRingKit/Sources/VoiceRingEmotion/TextMoodEstimator.swift#L1-L14
[emotion-files]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/ports/ios/VoiceRingKit/README.md?plain=1#L66-L71
[funasr]: https://github.com/modelscope/FunASR/blob/58830eca4012644aac0c3218c3ccc7d98f003fda/MODEL_LICENSE#L12-L22
[roberta]: https://huggingface.co/SamLowe/roberta-base-go_emotions/blob/d75048347613a25d77de8cf6412eaae9fa7b26be/README.md#L1-L12
[web-wave]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/chat/VoiceLevelLine.tsx#L94-L110
[mobile-wave]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/read-aloud/ReadAloudBar.tsx#L211-L244
[mic-button]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/voice-input/GlobalVoiceInputControl.tsx#L141-L165
[mobile-voice]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/voice-input/voiceInputPresentation.ts#L15-L54
[announcements]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/packages/client-runtime/src/state/threadActivityAnnouncement.ts#L100-L155
[background]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/backgroundThreadAnnouncement.ts#L81-L123
[live]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/web/src/components/BackgroundThreadAnnouncer.tsx#L87-L94
[mobile-live]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/useThreadStatusAnnouncements.ts#L37-L75
[swift-canvas]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/ports/ios/VoiceRingKit/Sources/VoiceCore/View/VoiceCanvas.swift#L77-L105
[aria-en]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/VoiceOrb.tsx#L36-L41
[swift-en]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/ports/ios/VoiceRingKit/Sources/VoiceCore/View/VoiceStyle.swift#L18-L25
[reduced-pref]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/theme.ts#L71-L82
[web-move]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/src/VoiceOrb.tsx#L340-L357
[reduce-swift]: https://github.com/Jakubantalik/Libraries.dev/blob/9194b0e215390773abbc753da506b35a081ad501/packages/voice-ring/ports/ios/VoiceRingKit/Sources/VoiceCore/Audio/VoiceFollower.swift#L125-L154
[wcag-status]: https://www.w3.org/TR/2024/REC-WCAG22-20241212/#status-messages
[wcag-color]: https://www.w3.org/TR/2024/REC-WCAG22-20241212/#use-of-color
[desktop-version]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/desktop/package.json#L19-L27
[tray]: https://github.com/electron/electron/blob/f220772a59c94256c43f3d22af2e4a72667f6452/docs/tutorial/tray.md?plain=1#L10-L25
[app-menu]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/desktop/src/electron/ElectronMenu.ts#L223-L228
[tray-menu]: https://github.com/electron/electron/blob/f220772a59c94256c43f3d22af2e4a72667f6452/docs/tutorial/tray.md?plain=1#L54-L71
[tray-title]: https://github.com/electron/electron/blob/f220772a59c94256c43f3d22af2e4a72667f6452/docs/api/tray.md?plain=1#L259-L266
[menu-a11y]: https://github.com/electron/electron/blob/f220772a59c94256c43f3d22af2e4a72667f6452/docs/api/menu-item.md?plain=1#L84-L95
[window]: https://github.com/electron/electron/blob/f220772a59c94256c43f3d22af2e4a72667f6452/docs/tutorial/process-model.md?plain=1#L49-L55
[apple-menu]: https://developer.apple.com/documentation/swiftui/menubarextra
[appkit]: https://developer.apple.com/documentation/appkit/nsstatusbar
[mobile-label]: https://github.com/pingdotgg/t3code/blob/cde9d54ffd2fe7911a3188dfa38524e25f4a678c/apps/mobile/src/features/threads/threadList.ts#L259-L290
[window-life]: https://github.com/electron/electron/blob/f220772a59c94256c43f3d22af2e4a72667f6452/docs/tutorial/tray.md?plain=1#L31-L47
