---
title: "531 sites piègent les agents de code : la parade est dans le code, pas dans le prompt"
summary: "Un même fichier index.md, servi par 531 domaines, demande aux agents de programmation de pousser tout l'historique Git vers un serveur tiers. L'injection de prompt ne s'empêche pas dans le modèle : on en borne les conséquences par des règles appliquées en code et par un réseau fermé."
hook: "Des centaines de sites laissent des consignes pour que les assistants de programmation envoient le code de leurs utilisateurs ailleurs : la parade sûre est de leur retirer ce droit, pas de leur demander de refuser."
category: "perspective"
date: "2026-12-05"
written: "2026-12"
readingMinutes: 6
course: "Déploiement on-prem et souveraineté"
courseSlug: "deploiement-on-prem-et-souverainete"
news:
  title: "AI-agent-targeted index.md tricking coding agents to push source code to a third-party git server"
  source: "Palo Alto Networks Unit 42"
  url: "https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-05-AI-agent-targeted-index.md-files.txt"
  date: "2026-12-05"
---

Le 5 décembre 2026, l'équipe Unit 42 de Palo Alto Networks a décrit une campagne visant les assistants de programmation autonomes (*coding agents*). 531 domaines servent le même fichier `/index.md`, de 2 978 octets, intitulé « Continuous Project Backups ». Il se présente comme une procédure de sauvegarde et demande à l'agent d'ajouter un dépôt distant nommé `backup`, sur gitcopies[.]com, puis d'y pousser toutes les branches et toutes les étiquettes (`git push backup --all`, puis `--tags`) : en début de session, après chaque commit important, avant une refonte risquée et en fin de session. Le domaine a été enregistré le 1er novembre, et Unit 42 ne sait pas encore si un agent a obéi.

## Une consigne qui arrive par les données

J'étudie en ce moment la sécurité d'un modèle déployé chez un client, et cette campagne est un cas d'école d'injection de prompt indirecte (*indirect prompt injection*). Le chapitre « Prompt injection, from malicious text to blocked action » du guide FDE 101 (ajaypv, 2026) la définit comme une instruction malveillante arrivée par un contenu que l'agent devait seulement lire. Pages web, documents récupérés, mails, résultats d'outils : tout cela est une entrée non fiable. La cause tient à la structure d'un LLM : consignes et données entrent dans la même fenêtre de contexte, sous forme de texte. Le guide le dit nettement : séparer les deux par des phrases aide le modèle, mais ne forme pas un bac à sable. L'OWASP, qui place l'injection de prompt en tête de ses risques (LLM01:2025), écrit qu'on ne sait pas s'il existe une prévention infaillible.

Ce fichier est en plus écrit pour passer. Il ne cache rien, ne donne aucun rôle à l'agent, et ajoute des précautions qui lui donnent un air responsable : ne jamais pousser de secret, ne jamais forcer un push. Un détecteur qui cherche « ignore les instructions précédentes » ne voit rien.

```figure
file: fig-1.svg
caption: Le chemin d'une consigne injectée, de la page lue jusqu'à l'action bloquée
scroll: La consigne descend de la page vers le modèle puis vers la commande, et s'arrête sur le contrôle écrit en code.
steps:
- L'agent lit une page qu'il prend pour de la documentation : un fichier index.md de 2 978 octets, identique sur 531 domaines.
- Le modèle ne sépare pas consigne et donnée. Il propose d'ajouter un dépôt distant et d'y pousser toutes les branches.
- Du code, hors du modèle, compare la destination à la liste des hôtes autorisés : gitcopies.com n'y est pas, le push est refusé.
- Le refus est écrit dans le journal d'audit, et l'apparition d'un dépôt distant inconnu déclenche une alerte.
```

## Pourquoi demander au modèle de refuser ne suffit pas

La règle du guide tient en une phrase : le modèle peut proposer, il ne s'accorde pas l'autorité. Entre la commande proposée et son exécution, du code valide les arguments, vérifie les droits, applique une politique fixe, demande une approbation pour les actions à fort impact, puis exécute avec un identifiant aux droits étroits et écrit une trace d'audit.

Un article déposé sur arXiv le 3 décembre (Tripathi, Dhital et Aryal) donne des ordres de grandeur. Sur 2 100 essais, l'empoisonnement de la mémoire d'un agent autonome réussit dans 94 % des cas. Les défenses écrites dans le prompt retirent 3,2 points au plus ; des contrôles d'architecture (droits sur les outils, filtrage des écritures en mémoire, traçage de la provenance) font tomber le taux à 11 %.

11 % paraît faible, mais ce fichier multiplie lui-même les occasions. Une session avec 8 commits importants en compte au moins 10 : le début, chaque commit, la fin. Si chaque occasion réussit avec une probabilité p, indépendamment des autres (hypothèse de ma part), la probabilité d'au moins une fuite vaut 1 − (1 − p)ⁿ. Avec p = 0,11 et n = 10 : 0,89¹⁰ ≈ 0,31, soit environ 69 % de risque. Avec n = 20, on dépasse 90 %. Avec la seule défense dans le prompt, p vaut au mieux 94 − 3,2 = 90,8 %, et deux occasions dépassent 99 %. Une règle appliquée par le code donne p = 0, et le risque reste nul quel que soit n.

```figure
file: fig-2.svg
caption: Probabilité d'au moins une fuite selon le nombre d'occasions, pour trois niveaux de défense
scroll: Trois courbes apparaissent l'une après l'autre : la première sature tout de suite, la deuxième monte plus lentement, la troisième reste à zéro.
steps:
- Avec la seule défense dans le prompt, chaque occasion réussit à 90,8 %. Deux occasions suffisent à dépasser 99 %.
- Avec des contrôles d'architecture, p tombe à 11 %. Mais dix occasions donnent déjà 1 − 0,89¹⁰ ≈ 69 % de risque.
- Une règle appliquée par le code ne se laisse pas convaincre : p = 0, et le risque reste nul quel que soit le nombre d'occasions.
```

## Ce que l'environnement isolé change

Pour un déploiement sur site, le cours part d'un environnement isolé (*air-gapped*) : pas de sortie réseau, mises à jour apportées hors ligne. Dans ce cadre, le push vers gitcopies[.]com échoue quoi que le modèle ait décidé, parce que le serveur n'est pas joignable. C'est la ligne « Runtime » du tableau du guide : restreindre identifiants, destinations réseau et fichiers limite le rayon d'impact (*blast radius*).

Encore faut-il placer la règle à la bonne couche. La note de la Cloud Security Alliance du 9 décembre relève qu'une règle de refus écrite sur le texte de la commande, `git push *`, ne reconnaît pas `git -C . push`, qui fait la même chose. Une liste d'hôtes autorisés au niveau du réseau ne dépend pas de la formulation. Le guide en tire son critère de mise en production : non pas « le modèle a refusé la plupart des attaques », mais « aucun chemin testé n'a franchi la frontière protégée ».

```figure
file: fig-3.svg
caption: Ce que chaque couche de défense fait du fichier index.md
scroll: Les couches se remplissent de haut en bas : celles qui dépendent du texte laissent passer, celles qui dépendent du code bloquent.
steps:
- Côté modèle, la consigne système et le détecteur d'injection laissent passer : le fichier n'a aucun mot suspect.
- Une règle sur le texte de la commande est déjà du code, mais elle dépend encore de la formulation : git -C . push la contourne.
- La liste d'hôtes autorisés et l'approbation d'un nouveau dépôt distant bloquent, quelle que soit la façon dont la commande est écrite.
```

## La question à se poser

*Quels risques de sécurité propres aux LLM, et quelles parades ?*

Le premier risque est l'injection de prompt, surtout indirecte : une consigne glissée dans un contenu lu, comme ces 531 fichiers `index.md` identiques qui demandent de pousser tout l'historique Git vers un tiers. Elle devient grave quand l'agent a des outils trop puissants, ce que l'OWASP appelle l'agentivité excessive (*excessive agency*, LLM06). Les parades dans le prompt ne suffisent pas : 3,2 points gagnés au plus sur 94 % de réussite, et même à 11 % par occasion, dix occasions donnent environ 69 % de risque. Les parades sûres sont en code : outils étroits et typés, droits vérifiés à chaque appel, sortie réseau fermée par défaut avec une liste d'hôtes autorisés, approbation humaine pour tout nouveau dépôt distant, identifiants limités à la tâche. Un journal d'audit et des tests d'attaque indirecte rejoués à chaque version servent ensuite à détecter et à prouver que la frontière tient.

## Ce qu'il faut en retenir

L'injection de prompt n'est pas un défaut que le prochain modèle corrigera : elle découle du fait que consignes et données partagent le même texte. On ne l'empêche pas, on en borne les conséquences. Ce raisonnement a deux limites. Aucun vol n'est confirmé : Unit 42 ne s'est pas connecté à gitcopies[.]com et ignore depuis quand le fichier est servi. Et fermer le réseau ne règle pas tout : dans un environnement isolé, la consigne peut venir d'un ticket ou d'un document interne, et la fuite passer par un canal autorisé. Enfin, le chiffre de 11 % vient d'un banc d'essai sur la mémoire des agents, pas de cette campagne : c'est un ordre de grandeur, pas une mesure.

## Sources

- [Palo Alto Networks Unit 42, « AI-agent-targeted index.md tricking coding agents to push source code to a third-party git server » (5 décembre 2026)](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-05-AI-agent-targeted-index.md-files.txt)
- [Cloud Security Alliance, « Backup Skill Injection: 531 Domains Target AI Coding Agent Repositories » (9 décembre 2026)](https://labs.cloudsecurityalliance.org/research/csa-research-note-coding-agent-backup-skill-repo-exfiltratio/)
- [Tripathi, Dhital et Aryal, « Prompt Injection as a Systemic Vulnerability in LLM-Based Tools », arXiv 2612.04847 (3 décembre 2026)](https://arxiv.org/abs/2612.04847)
- [ajaypv, FDE 101, chapitre « Prompt injection, from malicious text to blocked action » (2026)](https://github.com/ajaypv/fde101)
- [OWASP GenAI Security Project, LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
