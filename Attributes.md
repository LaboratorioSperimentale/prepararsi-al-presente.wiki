# MINIGUIDA A TERMINI IMPORTANTI

“**string”:** una qualsiasi frase, racchiusa tra due virgolette**id:** riportare l’id dell’entità in questione.
**area:** jp, en, sp – l'uso di sp per indicare l’area ispanofona serve per evitare comunanze a livello di ricerca testuale.
**trigger_event:** sequenza di sottocampi come da codebook
**aftermaths:** lista di tag da definire.
**AUTHORS**
**type:** o person o legal_entity. Distingue tra persone ed entità commerciali. Per le entità che fungono da pseudonimo per una sola persona verranno impiegati alias in seguito).
**Headquarters (sottocampo di type):** “string” (si intende come sede legale, che provvede informazioni similari alla lingua principale di un autore)
**identifies_as:** scelta tra CIS-m (persona binaria di sesso maschile; CIS-f (persona binaria di sesso femminile); NonB-m (persona nonbinaria di sesso maschile); NonB-f (persona nonbinaria di sesso femminile), NonB-v (persona nonbinaria di sesso variable, come risultato di transizioni, ermafroditismo ecc.)

# WORKS
- **id**: 
- **first_known_title**: “string”
- **creator**: id
- **Year of publication**:
- **language**: “string”
- **circulating_entity**: “string” (NB. Questo è un modo per trovare un singolo descrittore per tutte le entità commerciali o meno responsabili della circolazione di un’opera, dagli editori ai distributori di audiovisivi. Potrà diventare una categoria a parte, per il momento no)
- **area**: (jp, en, sp)
- **trigger_event**:
    - *agency*: value (come da lista)
    - *type*: value (come da lista)
    - *kernel*: value (come da lista) 
    - *scale*: value (come da lista)
    - *aftermaths*: lista di tag da definire
    - *synopsis*: “string”
    - *relations*: TBD

# AUTHORS
- id:
- type:    
- name: “string”
- Se type è person
    - surname: “string”
- Se type è legal_entity
    - legal_entity_name: “string”
- Se type è person
    - date_of_birth: DATE (mm/dd/yyyy)
- Se type è legal_entity
    - date_established: DATE
- Se type è person
    - language: “string”
- Se type è legal_entity    
    - headquarters: “string”
- area: (JP, EN, SP)
- Se type è person
    - identifies_as:
	    - pronoun: “string”
- alias: id

  
**Trigger_Event:** Who, what, how, additional information

**Trigger_Event_Aftermath:**