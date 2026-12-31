Jag testade MD5 hashar för lösenord mellan 4 till 9 siffror. CrackStation kunde hitta hashvärdena för lösenorden med upp till 8 siffror, men inte för 9 siffror. Det visar att längre lösenord kan vara svårare att hitta i en färdig databas med förberäknade hashvärden.
Rainbow tables är förberäknade tabeller som kopplar lösenord till deras hashvärden. Ex CrackStation som använder en databas med kända hashvärden för att försöka identifiera lösenord.

## Bonus 1 – Lös SSM-PIN2

 Algoritmanalys

Genom att undersöka JavaScript-koden i utmaningen identifierades två hashfunktioner:

1. MD5 används först på PIN-koden.
2. SHA-1 används därefter på MD5-resultatet.

Den slutliga SHA-1-hashen jämförs med utmaningens hashvärde.

 Python-script

Scriptet `solve-pin2.py` testar samtliga sexsiffriga PIN-koder från 000000 till 999999.

För varje PIN utförs MD5 följt av SHA-1. Resultatet jämförs med hashvärdet från utmaningen.

Köra scriptet

python3 solve-pin2.py

Resultat

 Hittad PIN: 685407
 Status på webbsidan: CORRECT!
 Utmaningen löst: Ja

Flagga: `cratectf{hashi_bashi_pumpkin_juice}`

### You've been Pwned
All your ~base~ passwords are belong to ~us~ me
![Pwned](pwned.png)