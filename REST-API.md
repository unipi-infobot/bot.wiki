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
`GET /lessons/:day`

### Lista delle lezioni in un'aula
`GET /lessons/room/:room`