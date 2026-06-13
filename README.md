# PSCR — TME 6, 7, 8 



---

## TME 6 — Processus, Signaux

### 1.1 Combat de signaux (Vador vs Luke)
- `attaque(pid_t adversaire)` :
  - installer handler `SIGUSR1` qui décrémente `volatile sig_atomic_t PV` (handler minimal, affichages dans la boucle principale)
  - `kill(adversaire, SIGUSR1)` — si échec (ESRCH) → adversaire déjà mort → `exit(0)`
  - `randsleep()`
- `defense()` :
  - `SIGUSR1` → `SIG_IGN`
  - `randsleep()`
- `combat(pid_t adversaire)` :
  - boucle défense → attaque tant que `PV > 0`, afficher PV à chaque tour
  - à `PV == 0` : message de défaite + `exit`
- **Q1** : assembler avec `fork` (parent = Vador, fils = Luke)
- **Q2** : expliquer la boucle `nanosleep`/`remain` (relance si interrompu par un signal, `EINTR`)
- **Q3** : Luke zombie → Vador continue à `kill` sans erreur → ajouter `waitpid(..., WNOHANG)` dans la boucle de Vador (dupliquer `combat` en `combatVador`/`combatLuke`)
- **Q4** : `defenseLuke()` :
  - handler "coup paré" via `sigaction`
  - `sigprocmask` (bloquer SIGUSR1)
  - `randsleep()`
  - `sigsuspend` pour tester réception
  - restaurer le masque (vide) avec `sigprocmask`
  - discuter équité du combat

### 1.2 Mini shell (fork/exec)
- **Q5** : `fork` + `execvp` + `waitpid` (père attend le fils), `perror` sur erreurs
- **Q6** : handler `SIGINT` → tue le fils en cours (pas le shell)
- **Q7** : trace dans le handler avec `write(STDOUT_FILENO, msg, strlen(msg))` (async-safe, pas `cout`)
- **Q8** : vérifier absence de zombies avec `ps`/`top`, notamment après Ctrl-C → corriger si besoin
- **Q9** : afficher le statut de sortie du fils (`WIFEXITED`/`WEXITSTATUS` ou `WIFSIGNALED`/`WTERMSIG`)
- **Q10** : commande interne `exit` (vs commande externe) + expliquer la différence builtin/externe

### 1.3 Pseudo wait avec signaux
- **Q11** : `wait_till_pid(pid_t pid)` avec `wait` + boucle (sans `waitpid`)
- **Q12** : `wait_till_pid(pid_t pid, int sec)` :
  - `SIGCHLD` + `SIGALRM`, attente via `sigsuspend`/masque
  - désarmer l'alarme (`alarm(0)`) si le fils meurt avant timeout
  - retourne `pid` si terminé, `0` si timeout, `-1` si erreur

---

## TME 7 — Fichiers, Tubes

### 1. Fork, exec, pipe
- **Q1** : programme `pipe` qui chaîne deux commandes (`cmd1 | cmd2`)
  - parser `argv` pour trouver `|`, construire 2 tableaux `const char*` terminés par `nullptr`
  - `pipe()`, `fork` x2, `dup2` pour rediriger stdout du 1er vers stdin du 2e
  - `execvp` dans chaque fils, fermer les fd inutiles
  - test : `pipe /bin/cat pipe.cpp | /bin/wc -l`

### 2. Sérialisation de graphe (format binaire)
Format fichier :
- header : `size_t N` (nombre de noeuds)
- par noeud : `size_t id`, `size_t child_count`, puis `child_count × off_t` (offsets absolus vers les enfants)
- noeud 0 toujours écrit en premier, parcours DFS depuis la racine

- **Q1** : `off_t serialize(fd, node, ptr_to_offset)` :
  - si déjà dans la map → retourner offset existant
  - sinon : noter offset = position fin de fichier, l'ajouter à la map **avant** récursion (gère les cycles)
  - réserver l'espace (lseek/ftruncate), écrire header placeholder
  - récursion sur chaque enfant, puis écrire les offsets enfants au bon endroit (pwrite)
- **Q2** : `writeBin(graph, filename)` — compléter les TODO
- **Q3** : `Vertex* deserialize_helper(fd, offset, offset_to_vertex, graph)` :
  - si offset connu → retourner pointeur existant
  - sinon : seek+read header, `graph.findNode(id)`, ajouter à la map avant récursion
  - lire offsets enfants (pread), récursion, remplir `children`
- **Q4** : `Graph parseBin(filename)` — compléter les TODO
- **Q5** : vérifier le format avec `hexedit`
- **Q6** : pourquoi la map est nécessaire (gestion des cycles / partage de noeuds, sinon récursion infinie ou duplication)
- **Q7** : comparer taille binaire vs format texte (avant/après `gzip`)

### 3. Commande `cat`
- **Q1** : réimplémenter `cat` avec `open/read/write/close`, buffer 4096 octets
  - sans argument → lire stdin
  - avec arguments → lire chaque fichier, erreur sur stderr si fichier inexistant, continuer
- **Q2** : `cat` fonctionne-t-il si stdin est un tube (pipe) ? (oui, car `read` fonctionne pareil sur un fd de pipe, juste pas de `seek`)

---

## TME 8 — Sémaphores, Mémoire partagée

### Simulation de tube nommé (named pipe) avec sem + shm

API (`pipe.h`) : `pipe_create`, `pipe_open`, `pipe_read`, `pipe_write`, `pipe_close`, `pipe_unlink`

**Sémaphores nécessaires** (rappel Q1/Q2) :
- `semMut` : mutex protégeant les variables partagées
- `canRead` : signale données disponibles
- `canWrite` : signale espace disponible

 **Différence Linux/OSX** : sous Linux, `sem_t` directement dans `PipeShm` (shm partagée, `sem_init`). Sous OSX, sémaphores nommés via `sem_open` (pointeurs stockés dans `Pipe`, pas dans la shm).

- **Q3** : `pipe_create` :
  - `shm_open` (créer le segment), initialiser compteurs/indices à 0, `sem_init` les 3 sémaphores
  - ne pas faire `shm_unlink` (juste `munmap` à la fin)
- **Q4** : `pipe_open` :
  - `shm_open` (sans création) + `mmap`, incrémenter compteur lecteurs/écrivains (en section critique avec `semMut`)
  - retourner un `Pipe*` (champ `shm`, `oflags`)
- **Q5** : `pipe_read` :
  - bloquer (boucle P(canRead)/P(semMut)/test condition) tant que tube vide ET écrivains restants
  - si plus d'écrivains et vide → retourner 0 (EOF), signaler lecteur suivant, sortir section critique
  - sinon lire les données (code fourni), puis signaler `canWrite` et éventuellement `canRead` suivant
- **Q6** : `pipe_write` :
  - bloquer tant que pas assez d'espace ET lecteurs restants
  - si plus de lecteurs → `SIGPIPE` (raise/kill)
  - sinon écrire (code fourni), signaler `canRead` et éventuellement `canWrite` suivant
- **Q7** : `pipe_close` :
  - décrémenter compteur lecteurs/écrivains selon `oflags`
  - si dernier → notifier les bloqués (read→0, write→SIGPIPE)
  - `munmap`/`close`/`delete` (pas de `shm_unlink`)
- **Q8** : `pipe_unlink` :
  - `shm_unlink` du segment
  - sous Linux : `shm_open`/`mmap` une dernière fois pour `sem_destroy` les sémaphores
  - sous OSX : `sem_unlink` à la place
- **Q9** : tester avec `pipe_test.cpp`

### Partie bonus — Rendez-vous (sémantique fifo)
- **Q1** : `pipe_open` doit bloquer en lecture tant qu'il n'y a pas d'écrivain (et inversement) → ajouter des sémaphores de rendez-vous, boucle d'attente type "alternative" (P(mutex), while(!cond) {V(mutex); P(sem); P(mutex)}). Tester avec `test_pipe2.cpp`.
- **Q2** : `pipe_close` du dernier lecteur/écrivain doit aussi restaurer cette sémantique de rendez-vous → vérifier et corriger si besoin, tester l'absence de deadlock.

