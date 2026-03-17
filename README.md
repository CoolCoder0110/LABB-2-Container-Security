# Labb 2: Container Security - Team nissastigen

## 1. Reflektion (G-krav)
*(Skriv ca 5-10 meningar totalt som svarar på dessa tre frågor i dina egna ord)*
* **Vad lärde du dig om container-säkerhet?** Hur en "slim" base-image och non-root user drastiskt minskade antalet sårbarheter i Trivy-skanningen.
* **Varför är SBOM viktigt?** För att `sbom.json` fungerar som en innehållsförteckning så att vi snabbt kan hitta sårbara paket om en ny 0-day sårbarhet upptäcks.
* **Hur förändrar policy-enforcement (Gatekeeper) hur man jobbar med Kubernetes?** Det fungerar som en automatisk dörrvakt som stoppar osäkra pods från att ens starta, vilket tvingar utvecklare att följa säkerhetskraven.

## 2. OPA Gatekeeper Policies (VG-krav)
Vi har deployat följande fem Gatekeeper-policies i vårt namespace (`nissastigen`) för att säkerställa "best practices":
1. **Require Labels:** Tvingar alla pods att ha specifika metadata-labels (t.ex. "app" eller "team"). Detta hjälper oss att hålla ordning i klustret.
2. **Block :latest Tag:** Förbjuder containrar att använda den rörliga `:latest`-taggen. Detta tvingar fram "pinned tags" så att vi alltid vet exakt vilken version av koden som körs.
3. **Require Resource Limits:** Kräver att alla containrar har definierade gränser för CPU och minne, vilket förhindrar att en enskild pod överbelastar hela noden.
4. **No Privileged Containers:** Blockerar pods från att köras i "privileged mode". Detta är en kritisk säkerhetsspärr som förhindrar att en container får root-åtkomst till själva host-maskinen.
5. **Require Non-Root:** Kräver att containern körs som en specifik non-root användare, vilket minimerar skadan drastiskt om en angripare skulle ta sig in i containern.

## 3. Säkerhetsstrategi - "Defense in Depth" (VG-krav)
Vår säkerhetsstrategi bygger på flera lager för att minimera riskerna:
* **Build-time (Trivy & Hardening):** Vi bygger små images och skannar dem tidigt med Trivy för att fixa CVE:er innan koden ens når ett registry.
* **Supply Chain (SBOM & Cosign):** Vi genererar en SBOM för full spårbarhet av våra beroenden. Därefter signerar vi vår image (`nissastigen-app:v1`) med Cosign för att garantera att ingen har manipulerat den.
* **Runtime (Gatekeeper):** Vårt sista försvarslager är OPA Gatekeeper i Kubernetes, som aktivt blockerar alla försök att deploya pods som inte följer våra säkerhetskrav.

## 4. Skärmdumpar

### Trivy Scanning Results
**Före härdning (Vulnerable image):**
![Trivy Before](https://github.com/user-attachments/assets/60e4965a-25e7-41d1-bc78-06ba65bbef63)

**Efter härdning (Hardened image):**
![Trivy After](https://github.com/user-attachments/assets/8dc3c05e-6ba6-40df-820c-46cbb57dae22)

### Gatekeeper Test Results
**Nekad pod (Bad Pod):**
![Gatekeeper Deny](https://github.com/user-attachments/assets/6faf797d-24b1-46db-90e8-18213337f586)

**Godkänd pod (Hardened Pod):**
![Gatekeeper Pass](https://github.com/user-attachments/assets/2202f2b5-3dca-4a5c-bdb5-edb4e7dd494a)
