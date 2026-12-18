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

**Demande en attente**

Question ou demande de décision d’un agent qui attend encore une intervention dans son **thread** d’origine.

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
