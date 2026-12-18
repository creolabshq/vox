# Vox

Vox permet à une personne de parler aux agents de plusieurs threads T3 Code et de passer de l’un à l’autre sans mélanger leurs échanges.

## Language

**Thread**

Conversation de travail de T3 Code qui garde son propre contexte au fil des **exécutions**. Deux threads peuvent porter le même titre.

**Exécution**

Travail qu’un agent effectue dans un **thread**. Il peut se poursuivre pendant que la personne écoute un autre thread.

**Thread actif**

**Thread** actuellement choisi pour la conversation vocale. Un agent peut travailler dans un autre thread au même moment.

**Coordinateur**

Interlocuteur de Vox qui distingue les **commandes** des **dictées**. Il identifie le **thread** visé et, le cas échéant, la **demande en attente** à laquelle la personne répond.

**Commande**

Consigne adressée au **coordinateur** pour piloter Vox, par exemple demander une **bascule**, couper la **lecture vocale** ou interrompre une **exécution**.

**Bascule**

Changement de **thread actif** demandé ou accepté par la personne. Chaque **thread** conserve son contexte.

**Proposition de bascule**

Invitation du **coordinateur** à passer à un **thread** précis. L’accepter change le **thread actif** sans répondre à une **demande en attente**.

**Annonce groupée**

Annonce du **coordinateur** qui signale plusieurs **threads** sans lire leurs questions. Elle peut inclure une seule **proposition de bascule**.

**Demande en attente**

Question ou demande de décision d’un agent qui attend encore une intervention dans son **thread** d’origine. Vox dit que le **thread** « attend » seulement si T3 Code confirme que la demande est toujours ouverte.

**Rattrapage**

Bilan des **demandes en attente** que Vox a pu vérifier au retour dans l’application ou après une coupure. Chaque **thread** y compte une seule fois, même si plusieurs de ses demandes restent ouvertes.

**Question structurée**

Question d’un agent qui précise la forme de réponse attendue dans une **demande en attente** identifiable. T3 Code rattache la réponse à cette question.

**Approbation d’outil**

**Demande en attente** dans T3 Code qui invite la personne à autoriser ou à refuser l’utilisation d’un outil par un agent.

**Confirmation**

Accord donné au **coordinateur** pour effectuer une seule fois l’action annoncée, sur la cible qu’il vient de préciser.

**Autorisation des fournisseurs**

Accord donné en configurant un fournisseur pour la voix ou le **coordinateur**. Il vaut pour tous les **threads** et couvre la transmission des seules données nécessaires aux usages choisis.

**Dictée**

Message oral destiné à l’agent d’un **thread**. Une dictée est libre quand elle ne répond à aucune **demande en attente**.

**Lecture vocale**

Restitution à voix haute d’un message. Couper la lecture laisse l’**exécution** en cours.

**Mode audio**

Manière, commune à tous les **threads**, dont la personne et Vox se partagent la parole : **mode tour par tour** ou **mode fluide**. Une **bascule** ne le change pas.

**Mode tour par tour**

**Mode audio** par défaut. Pendant la **lecture vocale**, Vox n’entend que la coupure et la réponse à une **proposition de bascule**. Une **dictée** n’y part qu’à une **fin de prise de parole** signalée explicitement, à la voix ou d’un appui, jamais sur un silence.

**Mode fluide**

**Mode audio** où la personne peut parler par-dessus la **lecture vocale**. Une **dictée** y part à la **fin de prise de parole** détectée.

**Fin de prise de parole**

Moment où Vox tient une prise de parole de la personne pour terminée. Pour une **dictée**, elle déclenche l’envoi. On évite « fin de tour », qui se confond avec la fin d’une **exécution**.
