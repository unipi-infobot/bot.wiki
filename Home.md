# Prima bozza di funzionamento
Il funzionamento del servizio può essere suddiviso in tre parti indipendenti tra loro comunicanti:
- Back-end che fa da provider per i dati ed effettua i vari scraping.
- Bot telegram.
- Sito web.

Il back-end espone una RESTful API ad uso interno, che può essere nel caso estesa per essere esposta anche al pubblico, magari utilizzando qualche forma di autenticazione e limitazione di richieste.