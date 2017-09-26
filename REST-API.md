# Corsi
### Lista di tutti i corsi di specializzazione
`GET /degrees`

### Lista dei corsi relativi ad una specializzazione
`GET /degrees/:abbr/courses`

### Lista dei corsi in un semestre specifico
`GET /degrees/:abbr/courses/semesters/:sem`

# Edifici
### Lista di tutti gli edifici
`GET /buildings`

### Lista delle aule presenti in un edificio
`GET /buildings/:name/rooms`

# Orari
### Lista delle lezioni in un giorno
`GET /lessons/days/:day`

### Lista delle lezioni che si stanno svolgendo in un giorno ad una certa ora
`GET /lessons/days/:day/:hour/:minute`

### Lista delle lezioni in un edificio
`GET /lessons/buildings/:bld`

### Lista delle lezioni in un'aula
`GET /lessons/rooms/:room`