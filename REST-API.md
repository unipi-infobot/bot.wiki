# Corsi
### Lista di tutti i corsi di specializzazione
`GET /v1/degrees`

### Lista dei corsi relativi ad una specializzazione
`GET /v1/degrees/:abbr/courses`

### Lista dei corsi in un semestre specifico
`GET /v1/degrees/:abbr/courses/semesters/:sem`

# Edifici
### Lista di tutti gli edifici
`GET /v1/buildings`

### Lista delle aule presenti in un edificio
`GET /v1/buildings/:name/rooms`

# Orari
### Lista delle lezioni in un giorno
`GET /v1/lessons/days/:day`

### Lista delle lezioni che si stanno svolgendo in un giorno ad una certa ora
`GET /v1/lessons/days/:day/:hour/:minute`

### Lista delle lezioni in un edificio
`GET /v1/lessons/buildings/:bld`

### Lista delle lezioni in un'aula
`GET /v1/lessons/rooms/:room`