Died is a state where the record is removed with *Detach()* function (see Pull-and-Go doc), that this state is permanent in current server if still unarchived. In this state, you can't do anything to modificate the record. Like what I said, this is similiar to **Asleep**, but Died indicates if the data of this record is cannot be used again until unarchived or recovered.

But, once the record rejoined the server. The initial state still will be **Asleep** but actually the record unable to be used again.

***((NOTE: Some references of record still can be used even after Died))***