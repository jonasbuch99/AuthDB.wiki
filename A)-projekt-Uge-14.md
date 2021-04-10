Projekt uge 14
Formålet med dette projekt var at skabe en DLL fil som kan tilføjes andre API projekter eller lignende så de får håndteret Authentication og Authorization. Filen skal fungere som en NuGet pakke i Sydtrafiks NuGet miljø det bliver leveres med CI/CD til Artifaktet. 
Identitetsstyringen skal sikre, at brugere, som Sydtrafik har tildelt adgang til Sydtrafiks API applikationer, kan få adgang til data i heri. Hver bruger er identificeret ved: 
1.           Brugernavn 
2.           Password 
 
Hvert system skal identificeres ved et SystemID. 

Når brugeren er godkendt, udleverer Sydtrafik et token til brugeren, som vedkommende anvender i kald af endpoints, Sydtrafik stiller rådighed. Et token er gyldigt i en periode på 6 timer,
Brugernavnet skal være entydigt. Passwordet er gyldigt i 3 måneder. Passwordet skal være længere end 8 tegn. 

Autorisationsstyringen skal sikre, at brugerne kan kalde endpoints, som Sydtrafik mener, at brugeren har lov til at se. Sydtrafik styrer hvilke endpoints, som hver bruger har adgang til. 
 
Entiteter 
Der er følgende entiteter i systemet: 
1.           Brugere 
2.           Endpoints (services) 
3.           Rettigheder 
4.           Token. 
5.           Log 
Bruger 
Der er følgende attributter til en bruger: 
1.           Navn; alternativt ID til kontaktbiblioteket. 
2.           Email. 
3.           Brugernavn 
4.           Password 
5.           Beskrivelse 
Endpoints 
Der er følgende attributter til endpoints: 
1.           Navn 
2.           Beskrivelse 
Sideskift 
Rettigheder 
Der er følgende attributter til Rettigheder 
1.           Reference til bruger. 
2.           Reference til endpoint. 
3.           Opret (create). 
4.           Læse (read). 
5.           Opdater (update) 
6.           Slet (delete). 
Token 
Der er følgende attributter til et token 
1.           Reference til bruger. 
2.           Token; En GUID. 
3.           Udløber; tidspunkt ud i fremtiden. 
Metoder 
Der brug for følgende metoder i Sydtrafik Datadelingssystem: 
1.           HarLovTilAtKaldeEndpoint(Token, Endpoint). 
2.           FindesToken(Token) 
3.           Login(Brugernavn, Password), der returnerer et Token. 
4.           Nulstil token. 
Service 
Der er brug for følgende services: 
1.           Nulstilling af token 
2.           Nulstilling af passwords. 
Nulstilling af token er et program, som kører med jævne mellemrum, der sletter 

