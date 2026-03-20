Fiche d'Analyse — Smart Contract dApp Vote Présidentielle
Alan Ott, Téo Artmeier, Marthe Brau, Naël Meignant
Contrat : 0x291Ac3C6a92dF373dEa40fee62Ad39831B8A1DDC (Sepolia)
Application : https://dapp-vote-starter-vbd7.vercel.app/




--- 1.1 — Ce que vous voyez sans wallet ---

Question : Les résultats du vote s'affichent-ils avant connexion MetaMask ?
Réponse : Oui, les résultats sont visibles sans wallet. La blockchain est publique, donc le frontend peut lire les données du contrat sans authentification via un simple appel en lecture seule (ethers.js).

Question : Comment est-ce possible ? Quelle propriété de la blockchain explique cela ?
Réponse : C'est la propriété de transparence de la blockchain : toutes les données stockées on-chain sont accessibles publiquement. Le frontend utilise ethers.js pour interroger le contrat sans avoir besoin de signer quoi que ce soit.

Question : Éléments identifiés dans l'interface
Réponse : On retrouve l'adresse du contrat déployé, un lien vers Etherscan, le nombre de votes par candidat en temps réel, et parfois un historique des transactions récentes — tout lu directement depuis la blockchain Sepolia.

--- 1.2 — Connexion MetaMask ---

Question : Quelle info nouvelle après connexion ?
Réponse : Après connexion, l'interface affiche votre adresse Ethereum (ex: 0xABC...) et débloque le bouton de vote. On peut désormais envoyer des transactions signées au contrat.

Question : MetaMask a-t-il demandé un mot de passe ou login ?
Réponse : Non, MetaMask ne demande pas de login au sens Web2. Il utilise votre clé privée stockée localement pour signer les transactions, sans jamais l'envoyer à un serveur.

Question : Modèle d'authentification Web3 vs Web2 ?
Réponse : En Web2, on s'identifie avec un email/mot de passe envoyé à un serveur central qui vérifie l'identité. En Web3, l'identité est une paire clé privée/publique : on prouve qui on est en signant cryptographiquement, sans intermédiaire.




--- 2.1 — Envoyer un vote ---

Question : Adresse du contrat dans la popup MetaMask ?
Réponse : Oui, MetaMask affiche l'adresse du contrat destinataire : 0x291Ac3C6a92dF373dEa40fee62Ad39831B8A1DDC. C'est une sécurité importante pour vérifier qu'on interagit bien avec le bon contrat.

Question : Coût en gas estimé ?
Réponse : Environ 50 000 à 80 000 gas, ce qui correspond à une fraction de Sepolia ETH (réseau de test, donc sans valeur réelle). Sur le mainnet, cela représenterait quelques centimes à quelques euros selon le prix du gas.

Question : Pourquoi le vote coûte-t-il du gas ?
Réponse : Car voter modifie l'état de la blockchain (écriture dans le storage du contrat), ce qui nécessite une exécution sur l'EVM. Les validateurs qui exécutent et enregistrent cette opération sont rémunérés via le gas.

--- 2.2 — Analyser la transaction confirmée ---

Question : Hash de la transaction
Réponse : Le hash est un identifiant unique de 32 octets (ex: 0x2f19cc...) généré par hachage du contenu de la transaction. Il est immuable et permet de retrouver la transaction sur n'importe quel explorateur blockchain.

Question : gasUsed vs gasLimit ?
Réponse : Le gasLimit est le maximum de gas que l'utilisateur accepte de dépenser (ex: 80 000), et le gasUsed est ce qui a réellement été consommé lors de l'exécution (ex: 55 000). La différence est remboursée automatiquement.

--- 2.3 — Le cooldown de 3 minutes ---

Question : Que se passe-t-il si on revote immédiatement ?
Réponse : La transaction est rejetée avec une erreur "revert" : le smart contract vérifie que 3 minutes se sont écoulées depuis le dernier vote de cette adresse et refuse l'opération si ce n'est pas le cas.

Question : Restriction dans le frontend ou le smart contract ?
Réponse : La restriction est dans le smart contract lui-même, ce qu'on peut vérifier en lisant le code source sur Etherscan. Même en appelant le contrat directement sans passer par le frontend, le require() bloquera quand même.

Question : Variable et fonction concernées ?
Réponse : Un mapping lastVoteTime[address] stocke le timestamp du dernier vote de chaque adresse, et la fonction vote() contient un require(block.timestamp >= lastVoteTime[msg.sender] + 180) qui vérifie le délai de 3 minutes.




--- 3.1 — Transactions ---

Question : Nombre total de transactions ?
Réponse : Visible sur Etherscan en consultant l'adresse du contrat — chaque vote correspond à une transaction, plus la transaction initiale de déploiement qui est comptabilisée séparément.

Question : Date de la première transaction ?
Réponse : La première transaction est le déploiement du contrat par son créateur, dont la date est affichée sur Etherscan. C'est le point de départ immuable de toute l'histoire de ce contrat.

Question : Pourquoi la première est différente ?
Réponse : La première transaction est un déploiement : elle ne contient pas d'appel de fonction mais le bytecode compilé du contrat. La colonne "Method" affiche "Contract Creation" au lieu d'un nom de fonction comme "vote".

--- 3.2 — Events ---

Question : Nom de l'event ?
Réponse : L'event s'appelle probablement Voted — il est émis à chaque appel réussi de la fonction vote() et permet aux applications externes de suivre les votes en temps réel.

Question : Paramètres ?
Réponse : L'event contient deux paramètres : l'adresse du votant (voter, de type address) et l'identifiant du candidat choisi (candidateId, de type uint). Ils sont enregistrés dans les logs de la transaction.

Question : Pourquoi un event plutôt qu'une variable ?
Réponse : Les events sont stockés dans les logs de la blockchain, ce qui coûte beaucoup moins de gas que d'écrire dans le storage. Ils permettent aussi aux frontends d'être notifiés en temps réel via ethers.js sans interroger le contrat en permanence.

--- 3.3 — Contract ---

Question : Code source visible ?
Réponse : Oui, si le contrat est vérifié sur Etherscan, le code Solidity source est lisible dans l'onglet "Contract". La vérification consiste à soumettre le code source pour prouver qu'il correspond bien au bytecode déployé.

Question : Ligne qui vérifie le cooldown ?
Réponse : La ligne ressemble à : require(block.timestamp >= lastVoteTime[msg.sender] + 180, "Cooldown actif"); — block.timestamp est le timestamp du bloc actuel fourni par l'EVM, et 180 correspond aux 3 minutes en secondes.

Question : Si le require échoue ?
Réponse : La transaction est revertée : toutes les modifications d'état sont annulées et un message d'erreur est renvoyé. Le gas consommé jusqu'à l'échec du require est quand même perdu, car les validateurs ont quand même travaillé.

--- 3.4 — Bloc via le Blockchain Explorer ---

Transaction analysée : 0x2f19cc6f16335b18e85a0935677d4afd42fc9768f2df93003bbffc8dae40d7b2
Bloc 10 476 097 — Mar-19-2026 10:00:48 AM +UTC

Question : Qu'est-ce que le parentHash ?
Réponse : Le parentHash est l'empreinte cryptographique (hash) du bloc précédent, incluse dans l'en-tête de chaque bloc. C'est ce qui "chaîne" les blocs entre eux : modifier un bloc ancien changerait son hash, ce qui invaliderait tous les blocs suivants.

Question : Le bloc précédent contient-il un vote ?
Réponse : Pas nécessairement — un bloc Ethereum peut contenir n'importe quel type de transaction, et les blocs sont produits toutes les 12 secondes. Il faut consulter le bloc 10 476 096 sur Etherscan pour vérifier si une transaction vers ce contrat s'y trouve.




--- 4.1 — Propriétés exploitées ---

Question : Quelles propriétés blockchain sont réellement exploitées ?
Réponse : Les trois propriétés principales exploitées sont : l'immuabilité (un vote enregistré ne peut jamais être effacé ou modifié), la transparence (n'importe qui peut vérifier les résultats sur Etherscan), et la désintermédiation (aucun serveur central ne gère les votes).

--- 4.2 — Limites ---

Question : Le vote est-il anonyme ?
Réponse : Non, chaque vote est lié à une adresse Ethereum publique et traçable sur Etherscan. Si une adresse est associée à une identité réelle (via un exchange KYC par exemple), le vote de cette personne est entièrement visible.

Question : Peut-on contourner le cooldown ?
Réponse : Oui, il suffit de créer un nouveau wallet Ethereum (gratuit et instantané) pour voter à nouveau immédiatement, car le cooldown est par adresse. C'est la limite principale de ce système anti-spam.

Question : Quelqu'un pourrait-il déployer une autre interface sur le même contrat ?
Réponse : Oui, le contrat est public sur Sepolia et n'importe qui peut créer un frontend différent qui appelle les mêmes fonctions. Cela montre que dans une dApp, le "contrôle" se situe dans le contrat et non dans l'interface.

--- 4.3 — Verdict final ---

Question : Ce système est-il bien conçu techniquement ?
Réponse : Techniquement, le contrat est bien conçu pour ce qu'il vise : les votes sont immuables, vérifiables, et le cooldown empêche le spam basique. L'usage de la blockchain est justifié pour garantir la transparence des résultats sans avoir besoin de faire confiance à un administrateur.

Question : Quelles améliorations seraient possibles ?
Réponse : L'absence d'anonymat et la facilité de contourner le cooldown avec plusieurs wallets sont les deux limites majeures. Pour un vrai vote démocratique, il faudrait un système de preuve d'identité on-chain (comme zkProof) et une whitelist d'adresses autorisées.


Fiche de synthèse

Question : Qu'est-ce qu'un smart contract ?
Réponse : C'est un programme déployé sur une blockchain qui s'exécute automatiquement selon des règles écrites en code, sans intermédiaire, et dont le code et l'état sont publics et immuables une fois déployés.

Question : Différence frontend (Vercel) vs smart contract (Sepolia) ?
Réponse : Le frontend (Vercel) est l'interface visuelle hébergée sur un serveur web classique, modifiable à tout moment par son propriétaire. Le smart contract (Sepolia) est la logique métier immuable qui tourne sur la blockchain décentralisée, indépendamment de toute interface.

Question : Question que cette analyse nous a donné envie de poser
Réponse : Comment pourrait-on rendre un vote blockchain réellement anonyme tout en empêchant le double vote, sans compromettre la transparence des résultats — et existe-t-il déjà des projets qui y parviennent ?
