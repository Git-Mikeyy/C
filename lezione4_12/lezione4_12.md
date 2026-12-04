Compitino:
liste, file C11, parsing e I/O POSIX

Esercizi possibili:
Liste concatenate : sono struct che contengono un dato e un riferimento a un'altra struct dello stesso tipo utilizzando puntatori.

Vantaggi : non dobbiamo sapere il numero di elementi, per inserimento in testa abbiamo il riferimento alla testa in un tempo costante, senza dover spostare gli elementi indietro. L'inserimento in coda dipende dalla struct , costo lineare.

Come si creano nuovi elementi da inserie in lista ? Malloc
dove viene riservata questa area di memoria ? Heap . Perché non stack , perché deve sopravvivere alla funzione che ne ha permesso la creazione (frase da rivedere)

ESERCIZIO 1
Data una lista di Node contenente interi, scrivere push_front, count_greater e free_list
- push_front inserisce un nuovo nodo in testa ; se malloc fallisce , la lista resta invariata.
creiamo un nuovo nodo composto dal tipo (intero) e un tipo puntatore a  struttura (struct*)

Quindi mettiamo nello heap un blocchetto diviso in due che occupa il primo uno spazio pari al tipo del nodo e il secondo lo spazio per il puntatore a struct .

Inserisco poi il nuovo valore al nodo, il puntatore a cosa lo faccio puntare ? All'head della lista.

Come descrivo il nodo della lista ? 
struct NODO {
    int value;
    struct NODO * next;
}
//struct di due elementi, un intero e un indirizzo 

dobbiamo vedere anche la lista in modo Globale
struct LISTA{
struct NODO * head; //ci tengo la testa della lista 
struct NODO * tail;   //la coda
int size;


Torniamo a push_front
```

Node *push_front (Node *head, int value)
{
Node *node = malloc(sizeof *node)
if (node = NULL) return head; 
node -> value = value;
node -> next = head;
return node
}
```
il resto della lista è raggiungibile con node->next

-  funzione count_greater,  conta secondo una condizione

```
int count_greater ( const Node * p , int limit)
{

int count = 0;
while (p != NULL){
   if (p->value > limit) ++count; 
   p = p->next;
   }

return count;
}
```
Il ciclo termina quando il puntatore raggiunge NULL

- Eliminare tutte le occorrenze 
Scrivere Node *remove_all (Node *head, int value) che rimuova e liberi ogni nodo con il valore richiesto. Esempio : 4->7->4->9

```
while (head !=  NULL && head -> value == value)
{
Node *old = head;
```

- eliminazioni interne

while *current 1=NULL ; && current ->next != NULL){
    if (current->node->value == value){
        Node *old = current -> next;
        current->next = old -> next;
        free (old)
    }
    else{
        current  = current->next;
    }
}

- Statistiche da un file 
il file valori.txt contiene un intero per riga. Scrivere un programma che produca statistiche.txt contenente un numero di valori, somma e
media.

long long somma = 0; 
long numero = 0;
int valore , esito ;
while ((esito = fscanf (in, "%d", &valore)) == 1) {
    somma += valore;
    ++numero;
}
if (ferror (in) || esito == 0){
    //Errore di I/O o contenuto malformato
}

fscanf restituisce il numero di conversioni riuscite; un valore 0 non indica EOF

if (fprintf(out, "Conteggio :  %ld\n", numero) <0)
//gestire errore
if (numero >0){
    double media = ...   


qui c'era esercizio lettura e scrittura fread e fwrite


- Scrivere con open/write/close (POSIX)
Scrivere nel file messaggio.txt la stringa Benvenuti in Laboratorio 2 seguita da newline, usando l'interfaccia POSIX.

size_t done = 0;
while (done<totale){
    ssize_t  n = write (fd, testo + done, totale-done);

if (n == -1 && errno = EINTR) continue;

