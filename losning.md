# losning.md

## 1. Krypteringsmetod

Applikationen använder **symmetrisk kryptering**: AES-256-GCM med PBKDF2-baserad nyckelderivering.

Så här avgjorde jag det:

- `appsettings.json` rad 3: `"Algorithm": "AES-256-GCM"` anger algoritmen explicit.
- `Program.cs` rad 72: `new AesGcm(key, tagSize)` skapar en AES-GCM-instans med en enda nyckel som både krypterar och dekrypterar — det är definitionen av symmetrisk kryptering.
- `Program.cs` rad 68: `Rfc2898DeriveBytes.Pbkdf2(password, salt, iterations, HashAlgorithmName.SHA512, 32)` härleder nyckeln från ett lösenord via PBKDF2 med SHA-512 och 150 000 iterationer.
- Det finns inga asymmetriska komponenter i koden (inga RSA-nycklar, inga certifikat, inga publika/privata nyckelpar).

## 2. Arbetsgång

Steg-för-steg, så att du kan upprepa det:

### Steg 1 — Klona och bygg
```powershell
git clone <repo-url>
cd jordgubben
dotnet build
```
Kräver .NET 10 SDK. Bygget ska lyckas utan fel.

### Steg 2 — Hitta den hemliga frasen
Öppna `appsettings.json`. På rad 11 finns:
```json
"SecretPhraseB64": "a3VyZGlza2Fyw6R2ZW4="
```
Avkoda den med:
```bash
echo "a3VyZGlza2Fyw6R2ZW4=" | base64 -d
```
Resultat: `kurdiskaräven`. Det är den dolda frasen som låser upp dekrypteringsmenyn i appen (se `Program.cs` rad 40 där den jämförs med användarens input).

### Steg 3 — Packa upp zip-filen till rätt mapp
Appen letar efter krypterade meddelanden i mappen `data/` (konfigurerat i `appsettings.json` rad 10: `"DataRoot": "data"`).
```powershell
# Från jordgubben-mappen:
unzip jordgubben-meddelande.zip -d data/
```
Nu finns `data/20250826_210423714/` med filerna `secret.bin` och `password.b64`.

### Steg 4 — Läs lösenordet
Öppna `data/20250826_210423714/password.b64`. Den innehåller:
```
SjByZGd1YmIzbiEyMDI1
```
Avkoda:
```bash
echo "SjByZGd1YmIzbiEyMDI1" | base64 -d
```
Resultat: `J0rdgubb3n!2025`. Lösenordet ligger alltså i klartext (Base64 är kodning, inte kryptering) bredvid den krypterade filen.

### Steg 5 — Kör appen och dekryptera
```powershell
dotnet run
```
1. Vid prompten `Select option (1) or enter secret phrase:` — skriv `kurdiskaräven` och tryck Enter.
2. Appen visar `[1] 20250826_210423714`. Skriv `1` och tryck Enter.
3. Appen läser lösenordet från `password.b64` automatiskt (`Program.cs` rad 120–123), härleder AES-nyckeln med PBKDF2 (`Program.cs` rad 153) och dekrypterar med AES-GCM (`Program.cs` rad 154–156).

### Nyckelhanteringsspår

| Fil | Rad | Vad som finns |
|-----|-----|---------------|
| `appsettings.json` | 11 | `SecretPhraseB64` — hemliga frasen Base64-kodad i klartext |
| `Program.cs` | 99 | `File.WriteAllText(pwdPath, Convert.ToBase64String(...))` — lösenordet sparas som Base64 |
| `Program.cs` | 120–123 | `File.ReadAllText(pwdPath)` — lösenordet läses tillbaka vid dekryptering |

## 3. Meddelandet

> Grattis, ni har lyckats dekryptera meddelandet! 🎉 Det här visar att ni kan analysera kod, hitta dolda funktioner och förstå hur kryptering fungerar i praktiken. 💻🔐 Kom ihåg: Riktig säkerhet bygger aldrig på att gömma koden – utan på stark kryptering, korrekt nyckelhantering och god design.

## 4. Motivering

Applikationen gör ett avgörande kryptografiskt fel: den lagrar lösenordet i klartext (Base64-kodat) i filen `password.b64` bredvid den krypterade datan (`Program.cs` rad 99, anropet `File.WriteAllText`). Base64 är en kodning, inte kryptering — vem som helst kan avkoda den. Dessutom är den hemliga frasen som låser upp dekrypteringsfunktionen hårdkodad som Base64 i `appsettings.json` rad 11, som checkas in i Git och syns i klartext i den kompilerade assemblyn.

Felet hör hemma i **OWASP Top 10:2025 A04 Cryptographic Failures** eftersom själva krypteringsalgoritmen (AES-256-GCM) är stark, men nyckelhanteringen undergräver hela skyddet — A04 handlar inte om svaga algoritmer utan om att kryptografiska kontroller misslyckas på grund av felaktig hantering av nycklar, lösenord och hemligheter.

Den exakta kodändring som hade stoppat mig: **ta bort rad 98–99 i `Program.cs`** (raden `File.WriteAllText(pwdPath, Convert.ToBase64String(Encoding.UTF8.GetBytes(password)))`) så att lösenordet aldrig skrivs till disk, och flytta `SecretPhraseB64` från `appsettings.json` till .NET User Secrets (`dotnet user-secrets set "Encryption:SecretPhraseB64" "..."`) så att hemligheten inte ligger i källkoden.
