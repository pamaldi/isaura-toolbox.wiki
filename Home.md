# **Elias Fano Encoding.**
Uno dei più studiati problemi in Computer Science è quello di gestire nella maniera più efficiente una sequenza di _n_ interi. A prima vista sembrerebbe un problema di scarso interesse, puramente teorico: al contrario, la gestione efficiente di una sequenza di _n_ interi, quindi di un insieme più o meno ordinato di chiavi, è fortemente sentita, ad esempio, nella gestione delle ricerche tramite _inverted index_.

Nel corso di questo articolo, descriverò una delle tecniche più utilizzate per questa indicizzazione: l'algoritmo di _Elias Fano_, sviluppato indipendentemente da _Peter Elias_ e _Roberto Fano_ negli anni '70.

Data una sequenza di interi _S(n,u)_ dove _n _ è il numero di interi della sequenza e _u_ è il valore massimo della sequenza, possiamo scrivere ogni intero della sequenza in |log2(u)| bit.
La rappresentazione di ogni intero può essere poi divisa in due parti: una _high part_ di _|log2(n)|_ bits e una low-part di _l=|log2(u) -log2(n)| _= __|log2(u/n)|__bits. 
Abbiamo quindi due vettori: un vettore di low-parts L [l1,l2,….ln] che occupa n*|log2(u/n)| bits; un vettore di high bits H nel quale ciascun elemento viene rappresentato in negated unary coding seguendo il seguente procedimento:
inseriamo tanti "0" quanti sono i possibili valori binari dei |log2(n)| bits, quindi n. L' n-esimo "0" può essere indicato come stop bit per ciascuno dei possibili valori binari.
leggendo in maniera ordinata la sequenza codificata in bit, settiamo nel vettore H il valore 1 in posizione h(i)+i, dove h(i) è il valore in intero della parte high corrispondente all'i-esimo intero.
In questo modo il vettore H avrà 2n bits: n bits sono relativi agli stop bits e n agli "1" che rappresentano la sequenza.

Quindi, in pseudo codice, l'algoritmo è il seguente:
S := {S0,S1,…,Sn-1} 
n:= len(S)
u = Sn-1
lowerBits={}
higherBits={2n}
for i = 0,…, 2n 1 do
  higherBits[i] = 0;
