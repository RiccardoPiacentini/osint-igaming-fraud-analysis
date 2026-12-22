# Passive OSINT & Threat Intelligence Case Study: Anatomia di una frode iGaming multilingua

> **Disclaimer:** Questa analisi è stata condotta esclusivamente a scopo di ricerca e sensibilizzazione sulla sicurezza informatica, utilizzando unicamente tecniche di **OSINT passiva** e **analisi client-side** su fonti pubblicamente accessibili, senza alcuna interazione invasiva né violazione di sistemi informatici. Gli Indicatori di Compromissione (IoC) sono stati neutralizzati (`[.]`) per prevenirne l'apertura accidentale e i dati personali sono stati oscurati.

## 1. Executive Summary
Questo report documenta l'analisi tecnica di una campagna pubblicitaria fraudolenta diffusa su Meta (Instagram) e Telegram, basata sull'esca di un falso software predittivo (*"OGB Aviator"*) per il crash game *Aviator*. L'indagine ha permesso di ricostruire l'intera **Kill Chain** dell'operazione, dimostrando come gruppi organizzati di *Traffic Arbitrage* sfruttino infrastrutture cloud legittime, farm di account pubblicitari verificati e programmi di affiliazione offshore per monetizzare utenti ignari.

### Flusso dell'operazione (Kill Chain)
1. **Meta Ads (Account verificati UE DSA)** $\rightarrow$ Inserzioni sponsorizzate targettizzate su pubblico maschile giovane.
2. **Cloaker / Redirect HTTP 302 (Cloudflare + Vercel)** $\rightarrow$ Smistamento geografico su 12 sottodomini nazionali.
3. **Funnel Telegram Automatizzato + Finta Web-App Login** $\rightarrow$ Invio di materiale preregistrato e richiesta di deposito.
4. **Tracker Affiliazione Multi-Brand (Amazon AWS / Cloudflare)** $\rightarrow$ Registrazione conversione tramite ID partner (`mid`).
5. **Casinò Offshore Mirror (Privo di licenza ADM)** $\rightarrow$ Piattaforma finale su rete IP offshore con pagamenti schermati nell'UE.

---

## 2. Fase 1: Acquisizione Traffico e "Business Manager Farming" (Meta DSA)
L'analisi è partita da un'inserzione sponsorizzata su Instagram, individuando tramite la **Libreria Inserzioni di Meta** 14 annunci paralleli attivi sull'Unione Europea, targettizzati su un pubblico maschile tra i 20 e i 55 anni (con picco nella fascia 18–34 anni).

* **Sfruttamento dei metadati UE (DSA):** I disclaimer obbligatori previsti dal *Digital Services Act* hanno rivelato l'utilizzo di Business Manager verificati collegati a domini vetrina appena registrati (es. `ad-alchemy[.]com`).
* **Correlazione Reverse WHOIS:** Interrogando i registri storici WHOIS del dominio di copertura è emersa una vera e propria *"fabbrica di domini"* (oltre 200 domini fittizi creati tra il 2024 e il 2026 su registrar multipli), utilizzata per superare le verifiche d'identità pubblicitarie e rivendere account pronti all'uso ai media buyer.

![Trasparenza Meta DSA](assets/01-meta-dsa-transparency.png)
![Reverse WHOIS Domain Farm](assets/02-domain-farm-reverse-whois.png)

---

## 3. Fase 2: Infrastruttura Esca e Catena di Reindirizzamento (HAR Analysis)
Catturando il traffico di rete del browser tramite file **HAR** (*Preserve Log*) e interrogando i log di **Certificate Transparency (`crt.sh`)**, è stata ricostruita l'infrastruttura di smistamento:

1. **Multi-Country Targeting:** I record DNS e i certificati SSL di `aviawinbot[.]com` (registrato su Cloudflare) hanno evidenziato **12 sottodomini nazionali** (`be`, `ca`, `es`, `fr`, `hu`, `ie`, `it`, `lu`, `nl`, `pl`, `pt`, `uk`) puntati su infrastruttura **Vercel**.
2. **Catena di Redirect e Persistenza Client-Side:**
   * L'endpoint `it[.]aviawinbot[.]com/d74c41` esegue un `HTTP 302` verso il tracker `glzz[.]myloric[.]com`, trasmettendo l'identificativo del partner (`mid=394314_XXXXXXX`) e il `clickid`.
   * Il tracker ruota l'utente tramite `HTTP 307` sui domini mirror del casinò (`golazzo100[.]com` $\rightarrow$ `golazzo969[.]com`), dove script di analytics salvano il parametro nel `localStorage` (`entranceParams`) come proprietà `Btag`.

![Catena di Redirect HAR](assets/03-redirect-chain-har.png)

---

## 4. Fase 3: Ispezione della Finta Web-App e Funnel Telegram
* **Analisi Frontend & API Serverless:** Sul sottodominio `play[.]aviawinbot[.]com/login` è ospitata una web-app React/Next.js (*"OGB Aviator"*) che richiede credenziali rilasciate solo dopo il deposito sul casinò. L'ispezione delle chiamate `Fetch/XHR` ha individuato l'endpoint di autenticazione `POST /api/apps/play-auth` ospitato su **Vercel**, confermando una validazione interamente server-side.
* **Social Engineering su Telegram:** Il funnel utilizza una batteria di bot multilingua (`@aviawinitbot` e gemelli) con audio e video preregistrati basati sulla strategia matematica della *Martingala* e risultati falsificati. L'analisi dei canali correlati ha ricondotto il coordinamento a operatori russofoni.

![Finta Web App Endpoint](assets/04-fake-webapp-endpoint.png)

---

## 5. Fase 4: Infrastruttura di Affiliazione e Rete Offshore
* **Cluster Multi-Brand (`myloric[.]com`):** La scansione DNS del dominio tracker ha svelato **18 sottodomini** collegati ad altrettanti brand di gioco d'azzardo gestiti sotto un unico programma partner (`kongaffs[.]myloric[.]com`).
* **Struttura Societaria ed Elusione dei Blocchi:** I domini mirror finali (`golazzo969[.]com`) risolvono su blocchi IP assegnati a operatori offshore (`154.194.0.0/24`, Curaçao) dietro proxy CDN Cloudflare, operando tramite società schermo in Costa Rica (*SpinStack Solutions S.R.L.*) e processori di pagamento registrati a Cipro (*MA MERIDIA LIMITED*, reg. `HE 462673`), in totale assenza di concessione ADM in Italia.

![Sottodomini DNS Network](assets/05-affiliate-subdomains-dns.png)

---
flowchart TD
    subgraph ADS ["1. ACQUISIZIONE TRAFFICO (META ADS - UE DSA)"]
        FARM["<b>Domain Farm (200+ domini)</b><br/>Broker seriale (Atak Domain / PDR)<br/>Sito vetrina: ad-alchemy[.]com"]
        BM["<b>Business Manager Verificato</b><br/>Pagante UE DSA (Germania) / PXP BM<br/>Pagina: Aviawin (14 inserzioni attive)"]
        FARM -->|"Fornisce domini vetrina<br/>per verifica DSA"| BM
    end

    subgraph ESCA ["2. INFRASTRUTTURA ESCA & WEB-APP"]
        CF["<b>Dominio Ponte (Cloudflare)</b><br/>aviawinbot[.]com (Reg. Porto, PT)<br/>12 sottodomini nazionali (it, es, pt, fr...)"]
        VERCEL["<b>Finta Web-App 'OGB Aviator'</b><br/>play[.]aviawinbot[.]com/login (Vercel)<br/>API Serverless: POST /api/apps/play-auth"]
        BM -->|"Click su inserzione<br/>it[.]aviawinbot[.]com/d74c41"| CF
        CF -->|"Accesso post-deposito"| VERCEL
    end

    subgraph TG ["3. FUNNEL TELEGRAM & MEDIA BUYERS"]
        BOT["<b>Batteria Bot Multilingua</b><br/>@aviawinitbot (ID: 8882071552)<br/>Audio/Video preregistrati (Martingala)"]
        OP["<b>Team Media Buyer Russofono</b><br/>Operatore centrale: @avi_manager<br/>Canale VIP privato 'OGB Aviator'"]
        CF -->|"Smistamento chat"| BOT
        OP -->|"Gestisce & chiude utenti"| BOT
    end

    subgraph AFF ["4. NETWORK AFFILIAZIONE"]
        TRACK["<b>Tracker Multi-Brand (AWS)</b><br/>glzz[.]myloric[.]com / kongaffs[.]myloric[.]com<br/>18 sottodomini casinò gemelli"]
        ID["<b>Targa Economica Affiliato</b><br/>Parametro: mid=394314_XXXXXXX<br/>Salvataggio Btag in localStorage"]
        BOT -->|"Redirect HTTP 302"| TRACK
        TRACK --- ID
    end

    subgraph CASINO ["5. GRUPPO OFFSHORE & PAGAMENTI"]
        MIRROR["<b>Casinò Mirror (No Licenza ADM)</b><br/>golazzo100[.]com ➔ golazzo969[.]com<br/>IP: 154.194.0[.]86 (CDN Cloudflare)"]
        HOLDING["<b>Capogruppo & Infrastruttura IP</b><br/>SoftGenius N.V. (Curaçao, Reg. 161182)<br/>Licenza Curaçao OGL/2024/1164/0643"]
        SHELL["<b>Società Operatrice Schermo</b><br/>SpinStack Solutions S.R.L. (Costa Rica)<br/>Sigillo Tobique Gaming Commission"]
        PAY["<b>Agente Pagamenti UE (Cipro)</b><br/>MA MERIDIA LIMITED (Reg. HE 462673)<br/>Ex controllata: XLNC Ltd (HE 436468)"]

        TRACK -->|"Redirect HTTP 307"| MIRROR
        HOLDING -->|"Fornisce rete IP<br/>154.194.0.0/24"| MIRROR
        SHELL -->|"Gestisce operatività<br/>dichiarata nel footer"| MIRROR
        PAY -->|"Processa pagamenti<br/>in Euro per il gruppo"| MIRROR
    end

    style ADS fill:#1e293b,stroke:#38bdf8,color:#f8fafc
    style ESCA fill:#1e293b,stroke:#a855f7,color:#f8fafc
    style TG fill:#1e293b,stroke:#22c55e,color:#f8fafc
    style AFF fill:#1e293b,stroke:#eab308,color:#f8fafc
    style CASINO fill:#1e293b,stroke:#ef4444,color:#f8fafc

## 6. Tabella degli Indicatori di Compromissione (IoC)

| Categoria | Indicatore (Defanged) | Ruolo nell'infrastruttura |
| :--- | :--- | :--- |
| **Dominio Esca** | `aviawinbot[.]com` | Dominio ponte principale (12 sottodomini nazionali) |
| **Web-App Fittizia** | `play[.]aviawinbot[.]com/login` | Finto pannello bot (*OGB Aviator*) su hosting Vercel |
| **Endpoint API** | `POST /api/apps/play-auth` | API route serverless per validazione credenziali |
| **Tracker Affiliazione** | `glzz[.]myloric[.]com` | Nodo di tracciamento conversioni (`*.myloric[.]com`, 18 brand) |
| **Casinò Mirror** | `golazzo969[.]com` / `golazzo100[.]com` | Piattaforme di destinazione prive di licenza ADM |
| **Infrastruttura IP** | `76.76.21[.]21` / `66.33.60[.]194` | Hosting applicativo Vercel |
| **Infrastruttura IP** | `154.194.0[.]86` / `154.194.0[.]108` | Blocco IP assegnato all'operatore del casinò offshore |
| **Bot Telegram** | `@aviawinitbot` (ID: `8882071552`) | Bot di smistamento traffico per l'utenza italiana |

---

## 7. Responsible Disclosure & Mitigazioni
Tutti gli indicatori tecnici raccolti sono stati strutturati per la segnalazione ai team *Trust & Safety / Abuse* dei rispettivi provider di infrastruttura e alle autorità competenti per l'oscuramento dei domini irregolari e la tutela dei consumatori.
