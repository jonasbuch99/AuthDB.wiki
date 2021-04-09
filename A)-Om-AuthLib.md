Denne fil er ikke ment som en selvstændig fil. Den er et Dll bibliotek der taler med en database der giver mulighed for at oprette logins og tildele tokens til anvendelse af diverse systemer. 

For at køre filen skal man lave en konsol applikation (eller tage den tilføjede ConsoleLogin) og importere DLL filen under referencer... Den kan herefter kaldes via Using:AuthLibrary. 

Ved succesfuld login genere systemet en token og tildeler den til brugeren. hvis brugeren allerede har et gyldigt token får man dette token tildelt igen. 
Når token uldøber kan man ikke længere bruge systemet og skal logge ind igen den for at få et nyt. Token har levetid 6 timer.

Databasen er en Azure SQL db hvor alle IP adresser er godkendte. 

Systemet bliver skubbet til Sydtrafiks Nuget Repo ved hjælp af CI/CD
