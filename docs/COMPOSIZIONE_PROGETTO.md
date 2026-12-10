# AEGIS Protocol — Composizione Completa del Progetto

> Fotografia del repository `aegis-protocol` (branch `claude/repo-monetization-analysis-0otwop`, commit `a29e44c`).
> Il documento descrive com'è fatto il sistema oggi. Non propone modifiche.
> Legenda dello stato: **solido** = implementato e testato end-to-end; **parziale** = funziona ma manca un pezzo essenziale; **embrionale** = stub, simulazione o codice non collegato al resto.

---

## 1. Panoramica esecutiva

AEGIS è oggi un **pool confidenziale per stablecoin in euro** (EURC, EURe o un token proprio) con **conformità dentro la prova a conoscenza zero**. I saldi esistono solo come impegni crittografici (Poseidon2) in un albero di Merkle on-chain. Ogni movimento (deposito, trasferimento privato, prelievo) porta con sé una prova UltraHonk generata con Noir. La prova dimostra cinque cose:

- proprietà delle note e assenza di doppia spesa;
- conservazione del valore;
- possesso di una credenziale KYC valida firmata da un emittente autorizzato;
- rispetto dei limiti per tier, giurisdizione e transazioni al giorno per persona;
- cifratura verificabile di due "buste" per le autorità (fiscale L2 e antiriciclaggio L3).

Il contratto `ShieldedPool.sol` verifica la prova e aggiorna lo stato; non riesegue i calcoli.

Intorno a questo nucleo il repository contiene uno **strato bancario e di conformità tradizionale** in Python/FastAPI: utenti e ruoli, KYC, SEPA, vault di riserva, reporting MiCA, viewing key lato server, oracle, bridge. Contiene anche un **secondo prodotto quasi indipendente, ProofMint/HALA**, un SaaS di Digital Product Passport (ESPR) con frontend Next.js proprio. Le due anime convivono nello stesso backend e nella stessa pipeline.

Il nucleo ZK (circuito `spend`, `ShieldedPool`, SDK crittografico, relayer) è la parte più matura e coerente con la tesi User-Centric & Verifiable. È testato end-to-end in locale con prove reali verificate on-chain, a circa 5,3 milioni di gas per transazione. Lo script di demo su testnet Polygon Amoy esiste ma **non è ancora stato eseguito**: il wallet di deploy non ha fondi e non ci sono indirizzi pubblicati.

Molti moduli periferici appartengono invece a una generazione precedente del progetto, centrata su server e token pubblico:

- `AegisEUR.transferWithProof`;
- `compliance_engine.ZKProofStub`;
- `noir_bridge.py` con proving lato server;
- bundler di transazioni pubbliche;
- viewing key custodite dal backend.

Questi moduli convivono con la nuova architettura senza una separazione esplicita.

---

## 2. Tesi architetturale di riferimento

| Principio | Significato operativo |
|---|---|
| **User-Centric & Verifiable** | Non "tutti verificano tutto". L'utente dimostra la correttezza delle proprie azioni e la rete verifica solo la prova. |
| **Local-First** | Segreti di spesa, contenuto delle note e generazione delle prove restano sul dispositivo dell'utente. |
| **ZK-native** | La catena verifica prove succinte, non riesegue i calcoli né vede i dati. |
| **Settlement sussidiario (Edge-to-Settlement)** | Si va on-chain solo per ciò che serve a regolare lo stato: radici, nullifier, impegni, fondi in entrata e uscita. |
| **Programmable / Selective Privacy** | Viewing key, disclosure graduata per livelli e per base legale, KYC verificato dentro la prova. |
| **UX astratta** | Account Abstraction (ERC-4337), passkey, fee pagate nel token e non nel gas nativo. |

---

## 3. Architettura ad alto livello

```mermaid
flowchart TB
    subgraph DEV["Dispositivo dell'utente (Local-First)"]
        SDK["sdk/aegis-core.mjs<br/>Poseidon2, Merkle, Grumpkin,<br/>Schnorr, DKG, decifratura t-of-n"]
        PROVER["Noir + bb.js<br/>prova UltraHonk del circuito spend"]
        WALLET["Chiavi EOA / firma EIP-191<br/>tx firmate sul device"]
        DEMO["app/demo/index.html<br/>wallet mobile (pool simulato)"]
    end

    subgraph BE["Backend operatore regolato (FastAPI + PostgreSQL)"]
        AUTH["auth / security<br/>JWT, ruoli, 2FA, lockout"]
        KYC["compliance<br/>KYC, decisioni, webhook"]
        POOLSVC["pool_service<br/>emittente credenziali + relayer"]
        BANK["banking<br/>SEPA, depositi, prelievi"]
        VK["viewing_keys v2 + regulatory flow<br/>(chiavi lato server)"]
        POLICY["disclosure_policy + disclosure_ai<br/>(libreria, non esposta via API)"]
        AUX["oracle · reporting · bridge · settlement/bundler"]
        PM["proofmint (DPP SaaS)"]
    end

    subgraph CHAIN["Settlement on-chain (Polygon Amoy / EVM)"]
        POOL["ShieldedPool.sol<br/>albero Merkle, nullifier, disclosure"]
        SV["SpendVerifier.sol<br/>(generato da bb)"]
        TOKEN["EURC / EURe / AegisEUR"]
        VAULT["AegisVault + AegisEUR<br/>(strategia EMT propria)"]
        OTHER["AegisSmartAccount · BundleVerifier ·<br/>ViewingKeyRegistry · NoirVerifier · ProofMintRegistry"]
    end

    subgraph COMM["Comitato di disclosure (fuori banda)"]
        COMMITTEE["quote t-of-n delle chiavi L2/L3<br/>DKG + prove DLEQ"]
    end

    SDK --> PROVER
    PROVER -- "prova + ext data" --> POOLSVC
    WALLET -- "firma challenge" --> AUTH
    KYC --> POOLSVC
    POOLSVC -- "credenziale Schnorr" --> SDK
    POOLSVC -- "transact()" --> POOL
    POOL --> SV
    POOL <--> TOKEN
    BANK -. "mint/burn multisig" .-> VAULT
    VAULT --> TOKEN
    POOL -- "evento Disclosure" --> COMMITTEE
    POLICY -. "decisione deterministica" .-> COMMITTEE
    PM --> OTHER
    AUX --> OTHER
```

Il percorso **solido** è quello in alto a sinistra:

1. il dispositivo genera la prova;
2. il relayer la inoltra;
3. `ShieldedPool` la verifica;
4. il comitato decifra solo su richiesta.

Il resto del backend gestisce soprattutto il "mondo bancario" e i moduli ereditati.

---

## 4. Composizione dettagliata per moduli

### 4.1 Smart Contracts / Settlement Layer

| | |
|---|---|
| **Scopo** | Regolare lo stato on-chain: pool confidenziale, token, riserva, account, registri. |
| **Tecnologie** | Solidity 0.8.24 (pool), 0.8.28 (verificatori generati), 0.8.20 (contratti storici); OpenZeppelin 5; Hardhat 3 (ESM). |
| **File** | `contracts/*.sol`, `contracts/lib/Poseidon2.sol`, `contracts/verifiers/`, `contracts/test/` (mock), `contracts/abi/` |

| Contratto | Ruolo | Stato |
|---|---|---|
| `ShieldedPool.sol` | Pool confidenziale. Fa quattro cose:<ul><li>tiene un albero Merkle Poseidon2 a profondità 20 con storico di 64 radici;</li><li>registra nullifier e *rate nullifier* (limite giornaliero per persona);</li><li>gestisce emittenti KYC registrati, giurisdizioni, limiti per tier, chiavi L2/L3, TVL cap, pausa;</li><li>emette gli eventi `NewCommitment`, `NewNullifier`, `Disclosure`.</li></ul>Un'unica funzione `transact()` copre deposito, trasferimento e prelievo. | **Solido** (test unitari + e2e con prove reali) |
| `verifiers/SpendVerifier.sol` (+ Balance, Compliance) | Verificatori UltraHonk generati da bb; circa 2.500 righe ciascuno. | **Solido**; Balance e Compliance non sono usati da nessun contratto |
| `lib/Poseidon2.sol` | Poseidon2 BN254 identico a Noir/Barretenberg, generato da `scripts/codegen/`. | **Solido**; critico per l'audit |
| `AegisEUR.sol` | ERC-20 1:1 euro per la strategia "EMT propria", con freeze del regolatore. I saldi sono pubblici. `transferWithProof` è dichiarata *legacy* e non dà privacy. | Parziale (richiede un emittente licenziato) |
| `AegisVault.sol` | Riserva 1:1:<ul><li>mint/burn con N firme;</li><li>prelievo in escrow con rimborso dopo 7 giorni;</li><li>attestazione di riserva da attestatore indipendente.</li></ul> | Solido come contratto; dipende da processi bancari off-chain |
| `NoirVerifier.sol` | Adattatore storico verso il verificatore bb, usato da `AegisEUR`. La modalità dev è ammessa solo su chainId 31337. | Legacy |
| `AegisSmartAccount.sol` | Account ERC-4337 (formato `UserOperation` v0.6) con firma ECDSA del proprietario, guardiani per il recovery e freeze del regolatore. | Parziale (vedi 4.5) |
| `AegisBundleVerifier.sol` | Registra radici Merkle di "bundle" di transazioni calcolati dal backend e verifica l'inclusione. | Parziale; non collegato al pool |
| `AegisViewingKeyRegistry.sol` | Registro on-chain di concessioni e revoche di viewing key. | Parziale; non usato dal backend né dal pool |
| `ProofMintRegistry.sol` | Ancoraggio degli hash dei passaporti digitali di prodotto. | Solido per ProofMint |

**Ruolo rispetto alla tesi.** `ShieldedPool` è l'incarnazione diretta di "la rete verifica prove, non riesegue calcoli". On-chain finiscono solo radice, nullifier, impegni, ciphertext di disclosure e importi pubblici di ingresso e uscita. Gli altri contratti vengono da un modello in cui la catena registra operazioni pubbliche decise dal backend.

### 4.2 Circuiti ZK (Noir)

| | |
|---|---|
| **Scopo** | Dimostrare la correttezza delle azioni dell'utente senza rivelarne i dati. |
| **Tecnologie** | Noir 1.0 (`noir_wasm`, `noir_js`), Barretenberg/bb.js 5.3 (UltraHonk, target EVM), curva Grumpkin. |
| **File** | `noir_circuits/aegis_lib/` (hash, note, merkle, credential, disclosure), `noir_circuits/spend/`, `balance_proof/`, `compliance_proof/`, `noir_circuits/test/`, `scripts/build_circuits.mjs` |

| Circuito | Dimostra | Stato |
|---|---|---|
| `spend` | Join-split 2→2:<ul><li>appartenenza delle note all'albero e nullifier corretti;</li><li>conservazione del valore;</li><li>credenziale KYC firmata Schnorr-Grumpkin (scadenza, giurisdizione, tier);</li><li>limite per tier sull'importo mosso;</li><li>`ext_data_hash` vincolato (anti front-running);</li><li>cifratura verificabile del payload L2 (4 campi) e L3 (8 campi);</li><li>rate nullifier per persona e per giorno.</li></ul>Circa 15.800 gate, prova di 8 KB, 39 input pubblici. | **Solido** |
| `compliance_proof` | "Ho KYC valido con tier ≥ N", con nullifier per contesto (non collegabile tra servizi). | Solido come circuito; nessun consumatore on-chain o API |
| `balance_proof` | "Saldo impegnato ≥ soglia" su un impegno Poseidon2. | Solido come circuito; non integrato con le note del pool |

**Ruolo rispetto alla tesi.** È il cuore della tesi: KYC dentro la prova e disclosure graduata imposta crittograficamente, quindi l'utente non può inviare dati falsi alle autorità.

### 4.3 Backend / API

| | |
|---|---|
| **Scopo** | Servizi dell'operatore regolato: identità, KYC, emissione credenziali, relay, operazioni bancarie, flussi regolatori, reporting. |
| **Tecnologie** | FastAPI, SQLAlchemy 2.1 + psycopg2, PostgreSQL 16, Alembic (5 migrazioni), python-jose (JWT), bcrypt, TOTP (RFC 6238), web3.py / eth-account 0.14, Fernet per la cifratura a riposo. |
| **File** | `main_app.py` (wiring), `routers/` (11 router), `schemas.py`, `security.py`, `totp.py`, `aegis_env.py`, `db.py`, `db_models.py`, `migrations/`, moduli di dominio in radice (`pool_service.py`, `banking_operations.py`, `transaction_processor.py`, `compliance_engine.py`, `wallet_service.py`, `crypto_primitives.py`, `noir_bridge.py`) |

Elementi notevoli:

- **Sicurezza.** L'identità viene solo dal token ed è ricaricata dal DB a ogni richiesta. Ci sono quattro ruoli (`user`, `compliance`, `authority`, `admin`). Ogni indirizzo è usabile solo dal proprietario, collegato con firma EIP-191 (`/wallet/link`). Dopo 5 tentativi di login falliti scatta il blocco; c'è 2FA TOTP anti-replay.
- **`aegis_env.py`.** Simulazioni e prove finte sono ammesse solo con `AEGIS_ALLOW_MOCKS=1` / `AEGIS_ALLOW_MOCK_PROOFS=1`. Altrimenti il servizio risponde 503, mai con un falso successo.
- **`pool_service.py` + `routers/pool.py`.** Il backend emette credenziali KYC Schnorr-Grumpkin di 24 ore con un `person_tag` unico per persona. Fa anche da relayer: simula `ShieldedPool.transact` prima di inviarlo e tiene un registro dei relay.
- **`/transactions/send`.** Fa solo broadcast di transazioni EURC già firmate sul dispositivo.

**Stato:** solido come API bancaria e di conformità; parziale come "nodo" della tesi (vedi §7).

**Ruolo rispetto alla tesi.** Il backend dovrebbe essere un *facilitatore* non fidato per i fondi: emette credenziali, paga il gas e consegna le transazioni. Per il pool lo è già: non vede mai segreti né importi. Per altri moduli (viewing key v2, escrow, wallet_service) resta invece custode di segreti.

### 4.4 Client-side SDK / Proving

| | |
|---|---|
| **Scopo** | Tutta la crittografia lato utente, identica bit per bit ai circuiti. |
| **Tecnologie** | JavaScript puro senza WASM (`aegis-core.mjs`); bb.js per hash e prove (`aegis.mjs`). |
| **File** | `sdk/aegis-core.mjs`, `sdk/aegis.mjs`, `sdk/poseidon2-constants.mjs`, `noir_circuits/test/core.test.mjs` (verifica l'equivalenza) |

Contenuti di `aegis-core.mjs`:

- Poseidon2;
- impegni, nullifier e albero Merkle;
- aritmetica Grumpkin;
- firma e verifica Schnorr delle credenziali;
- cifratura e decifratura della disclosure;
- Shamir t-of-n;
- **DKG Pedersen/Feldman** e **prove DLEQ** sulle decifrature parziali;
- rate nullifier.

**Stato:** solido come libreria. La generazione della prova (bb.js) gira oggi in Node: test, `scripts/testnet/amoy_demo.js`. **Non c'è un client browser o mobile che generi prove reali**: `app/demo` usa `aegis-core` per la crittografia ma simula il pool e la prova. Manca anche un sincronizzatore lato client dell'albero e delle note cifrate (`encryptedOutput` è un placeholder `0x01`/`0x02` negli script).

**Ruolo rispetto alla tesi.** È il pilastro Local-First. La libreria c'è; manca il "portafoglio" che la usi.

### 4.5 Wallet / Account Abstraction

| | |
|---|---|
| **File** | `contracts/AegisSmartAccount.sol`, `routers/wallet.py`, `wallet_service.py`, `app/demo/index.html` |

Componenti:

- **`AegisSmartAccount`**:
  - `validateUserOp` con firma ECDSA del proprietario;
  - `execute` / `executeBatch`;
  - guardiani con soglia e scadenza per il recovery;
  - freeze del regolatore;
  - helper `transferEURC` / `depositEURC`.
- **`routers/wallet.py`**: collegamento dell'indirizzo per firma, saldo, storico, QR.
- **`wallet_service.py`**: chiavi cifrate con scrypt. Il README lo dichiara "solo per tooling lato client", ma vive nel backend.

**Assenze:**

- nessun paymaster (il campo `paymasterAndData` esiste solo nella struttura);
- nessuna factory o bundler ERC-4337;
- nessuna firma passkey (P-256/WebAuthn);
- nessuna integrazione tra smart account e `ShieldedPool`.

L'unico meccanismo "fee nel token" reale è `ExtData.fee` del pool: il relayer paga il gas e viene rimborsato nel token del pool al momento del prelievo.

**Stato:** embrionale-parziale.

### 4.6 Privacy & Viewing Keys / Selective Disclosure

Nel repository convivono **quattro sistemi distinti** di disclosure:

| Sistema | File | Modello | Stato |
|---|---|---|---|
| **A. Disclosure graduata nel circuito** | `noir_circuits/aegis_lib/src/disclosure.nr`, `spend`, `ShieldedPool` (evento `Disclosure`), `sdk/aegis-core.mjs` (decifratura t-of-n, DKG, DLEQ), `docs/DISCLOSURE_GRADUATA.md` | ECDH su Grumpkin + keystream Poseidon2. L2 e L3 sono cifrati a chiavi di comitato distinte, una transazione alla volta. | **Solido** crittograficamente; manca il protocollo di rete tra i membri del comitato |
| **B. Motore di policy + AI** | `viewing_keys/disclosure_policy.py`, `disclosure_ai/triage.py` | Regole deterministiche (livelli L0–L4, base legale, niente richieste massive, divieto di tipping-off). L'AI (Claude, output strutturato) estrae i dati dalla richiesta ma non decide. | Solido come libreria testata; **non esposto via API** né collegato al sistema A |
| **C. Viewing key v2 + flusso regolatorio** | `viewing_keys/viewing_keys_v2.py`, `regulatory_flow.py`, `persistence.py`, `routers/viewing_keys_v2.py` | Chiavi master e derivate HKDF + AES-GCM **generate e custodite dal server** (cifrate Fernet nel DB). Richiesta dell'autorità → approvazione dell'utente → sotto-chiave a tempo. | Solido come API; concettualmente separato dal pool |
| **D. Escrow regolatorio e registro on-chain** | `viewing_keys/escrow.py` (ECIES), `AegisViewingKeyRegistry.sol`, `crypto_primitives.derive_viewing_key` | Escrow per regolatore e registro di concessioni | Embrionale / non collegato (tabella `regulatory_escrows` esistente, nessun chiamante) |

**Ruolo rispetto alla tesi.** A e B incarnano la "Programmable / Selective Privacy" (graduazione per tipo di autorità e base legale). C funziona ma segue il modello opposto: il server conosce le chiavi. D è residuo.

Non esiste ancora una *viewing key dell'utente* per le proprie note del pool (in stile Zcash), cioè il livello "consenso utente" della tabella in `docs/DISCLOSURE_GRADUATA.md`.

### 4.7 Compliance & Regulatory

| Componente | File | Stato |
|---|---|---|
| KYC (invio, decisione da ruolo `compliance`, webhook HMAC del provider) | `routers/compliance.py`, `db_models.py` | Solido |
| Credenziale KYC per il circuito (tier e giurisdizione dalla verifica, TTL 24 h, `person_tag`) | `pool_service.py` | Solido |
| Revoca: mancato rinnovo, oppure `setIssuer(false)` per tutte le credenziali di un emittente | `ShieldedPool.sol` | Solido |
| Motore di regole MiCA per trasferimenti pubblici (soglia KYC 1.000 €, velocità per indirizzo) | `compliance_engine.py`, `bundler/adaptive_velocity.py` | Parziale: velocità in memoria, contiene `ZKProofStub` |
| Reporting ESMA/CONSOB (report con hash SHA-256) | `reporting/esma_reporter.py`, `routers/reporting.py` | Parziale: dati aggregati in memoria |
| Attestazione di riserva | `reporting/reserve_attestation.py`, `AegisVault.attestReserve` | Parziale |

### 4.8 Bridge / Oracle / Reporting / Settlement a batch

| Modulo | File | Cosa fa | Stato |
|---|---|---|---|
| Oracle | `oracle/chainlink_feed.py`, `routers/oracle.py` | Prezzo EUR/USD da Chainlink, con cache | Parziale (informativo, non usato dal pool) |
| Bridge | `bridge/bridge_manager.py`, `routers/bridge.py` | Validazione e controllo di compliance. In produzione `_execute_bridge` è dichiaratamente uno stub che restituisce "pending"; nessun contratto bridge nel repo | **Embrionale** |
| Bundler + settlement | `bundler/`, `settlement/on_chain_settler.py`, `routers/settlement.py`, `AegisBundleVerifier.sol` | Il backend raggruppa transazioni in un albero Merkle (MiMC/keccak) e pubblica la radice on-chain | Parziale; scollegato dal pool. Nel codice è l'unico tentativo di "settlement aggregato" |
| Reporting | `reporting/` | Vedi 4.7 | Parziale |

### 4.9 Frontend

| Componente | File | Cosa è | Stato |
|---|---|---|---|
| **Frontend Next.js** | `frontend/` (Next.js, Tailwind, TypeScript; Docker e Vercel) | **Interamente ProofMint/HALA**: landing, registrazione e login del brand, dashboard prodotti/DPP, pricing, verifica pubblica | Parziale (funzionale per ProofMint) |
| **Wallet AEGIS mobile** | `app/demo/index.html` (singola pagina; `lib/` è un symlink a `sdk/`) | Wallet a larghezza telefono: saldo, invio, vista on-chain "due mondi", disclosure graduata con decifratura a soglia reale | **Demo**: crittografia reale, pool e prova simulati |

**Ruolo rispetto alla tesi.** La UX del protocollo principale esiste solo come demo statica. Il frontend "di prodotto" serve l'altro prodotto.

### 4.10 ProofMint (modulo applicativo aggiuntivo)

| | |
|---|---|
| **Scopo** | SaaS per Digital Product Passport conformi all'ESPR: creazione DPP, auto-compilazione con AI, stima della CO₂, payload su IPFS, hash on-chain, verifica a tre livelli (pubblico / regolatore / riciclatore). |
| **File** | `proofmint/` (router di 574 righe, modelli, AI, IPFS, GS1), `contracts/ProofMintRegistry.sol`, `frontend/`, `tests/test_proofmint.py` |
| **Stato** | Parziale-solido come prodotto a sé |
| **Rapporto con AEGIS** | Riusa il concetto di accesso graduato (header `X-Viewing-Key`). Non usa ZK, pool né credenziali. È un secondo prodotto con un proprio marchio (HALA). |

### 4.11 Infrastruttura

| Area | File | Contenuto | Stato |
|---|---|---|---|
| Container | `Dockerfile`, `frontend/Dockerfile`, `docker-compose.yml`, `Procfile`, `runtime.txt` | Postgres (solo localhost) + API + frontend; i segreti obbligatori non hanno default | Solido |
| Configurazione | `.env.example`, `frontend/.env.example`, `aegis_env.py` | Rifiuto dei segreti placeholder; mock solo espliciti | Solido |
| Database | `db.py`, `db_models.py`, `migrations/versions/0001…0005` | Schema gestito da Alembic; migrazioni applicate all'avvio | Solido |
| Contratti | `hardhat.config.js` (Hardhat 3, ESM, compilatori 0.8.26/0.8.28, reti amoy, sepolia, localhost) | Compilazione e test | Solido |
| Deploy | `scripts/deploy.js` (suite storica), `deploy_pool.js`, `deploy_testnet.js`, `scripts/testnet/amoy_demo.js`, `scripts/lib/deploy_verifier.js` | Deploy idempotente del pool più demo con prove reali e scrittura di `deployments/<rete>.json` | Pronto, **mai eseguito su testnet**; nessun indirizzo pubblicato |
| Codegen | `scripts/build_circuits.mjs`, `scripts/codegen/gen_poseidon2_sol.py` | Circuiti → verificatori Solidity; costanti Poseidon2 | Solido |
| CI | `.github/workflows/test.yml` | pytest + copertura, Hardhat + circuiti, build Next.js, stack Docker con smoke test e2e (`scripts/e2e_smoke.py`) | Solido |
| CI di sicurezza | `.github/workflows/security.yml` | bandit, pip-audit (con `\|\| true`: **non bloccanti**) | Parziale |
| Altro | `docker.yml`, `dependabot.yml`, template issue e PR, `SECURITY.md`, `CONTRIBUTING.md` | Governance del repository | Solido |

### 4.12 Test

| Suite | Posizione | Copertura principale |
|---|---|---|
| Python (pytest, 27 file) | `tests/` | API, sicurezza, 2FA, flusso regolatorio (614 righe), viewing key v2, disclosure policy, AI triage (con test di prompt injection), pool/relayer, banking, migrazioni, persistenza, ProofMint, bundler, bridge, oracle, reporting |
| Solidity (Hardhat/Mocha) | `test/` | Tutti i contratti. `ShieldedPool.e2e.test.js` usa **prove UltraHonk reali** verificate on-chain |
| Circuiti (node --test) | `noir_circuits/test/` | Vincoli del circuito `spend` violati uno per uno; equivalenza tra `aegis-core` puro JS e bb.js/Noir |
| E2E stack | `scripts/e2e_smoke.py` | Docker compose completo in CI |

In totale ci sono circa 600 casi di test. Non c'è un test end-to-end che parta da un **client browser** che genera una prova: questo flusso esiste solo in Node.

---

## 5. Flussi principali

### 5.1 Onboarding e credenziale KYC

1. L'utente si registra (`/auth/register`) e collega il proprio indirizzo firmando una challenge (`/wallet/link/challenge` → `/wallet/link`, EIP-191).
2. Invia i dati KYC (`/compliance/kyc`, stato `pending`). Un operatore `compliance` (o il webhook HMAC del provider) approva.
3. Il dispositivo calcola lo pseudonimo `owner = Poseidon2(PK, spending_secret)` e chiede `/pool/credential`. Il backend firma (Schnorr-Grumpkin) `(pseudonimo, tier, giurisdizione, scadenza 24 h, person_tag)`.
4. L'emittente è registrato on-chain con `ShieldedPool.setIssuer`.

### 5.2 Deposito (shield)

1. Il dispositivo crea una nota `Poseidon2(NOTE, importo, owner, asset, blinding)` e una nota fittizia a 0.
2. Genera la prova `spend` con `public_in = importo`.
3. `transact()` verifica radice, nullifier, emittente, freschezza (≤ 1 h), rate nullifier, limite per deposito e TVL cap, poi la prova. Inserisce i due impegni, emette `Disclosure` e incassa i token con `transferFrom`.
4. On-chain è visibile l'importo che entra; il proprietario no.

### 5.3 Trasferimento privato

1. Il mittente ricostruisce l'albero dagli eventi `NewCommitment` e calcola il percorso Merkle della propria nota.
2. Prova: nota di pagamento al destinatario più resto al mittente (vincolo del circuito), importi pubblici a 0.
3. On-chain sono visibili solo due nullifier, due impegni, due ciphertext e il relayer come mittente della transazione: nessun importo, nessun indirizzo.
4. La nota per il destinatario dovrebbe viaggiare cifrata in `encryptedOutput0`. **Oggi lo schema di cifratura delle note per il destinatario non è implementato**: gli script usano byte segnaposto e il destinatario deve ricevere i dati della nota fuori banda.

### 5.4 Prelievo (unshield)

1. Prova con `public_out = importo`; `ext_data` fissa destinatario, relayer e fee (vincolati da `ext_data_hash`).
2. Il pool trasferisce `importo − fee` al destinatario e la `fee` al relayer.
3. On-chain sono visibili l'importo e l'indirizzo che riceve.

### 5.5 Relay

1. Il dispositivo invia prova ed `ext_data` a `/pool/relay`.
2. Il backend simula la chiamata, la invia pagando il gas e la registra nel registro dell'operatore (`/pool/relays/mine`).
3. Il backend non può alterare la transazione, perché destinatario e fee sono vincolati nella prova.

### 5.6 Disclosure graduata

1. Ogni transazione pubblica `(taxEph, taxCt[4])` per L2 e `(amlEph, amlCt[8])` per L3.
2. Un'autorità presenta una richiesta. `disclosure_ai.triage` la struttura e `disclosure_policy.evaluate` decide in modo deterministico livello, ambito e numero di firme necessarie.
3. I membri del comitato producono decifrature parziali con prova DLEQ (`partialDecryptWithProof`). Si combinano con `thresholdDecryptVerified` **una transazione alla volta**.
4. Il passaggio da 2 a 3 non è automatizzato. Non c'è un endpoint né un protocollo di rete per il comitato: oggi i passaggi sono collegati solo nei test e nella demo.

### 5.7 Accesso regolatorio "v2" (parallelo al 5.6)

1. L'autorità usa `/regulatory/request-access`.
2. L'utente approva (`/regulatory/requests/{id}/approve`) e il server deriva una sotto-chiave AES a tempo.
3. L'autorità decifra (`/viewing-keys/v2/decrypt`) dati cifrati dal server.
4. Questo flusso si applica a dati gestiti dal backend, non alle note del pool.

### 5.8 Rampa fiat (strategia EMT propria)

1. **Deposito**: `/banking/deposit` → bonifico SEPA con riferimento unico → webhook HMAC della banca → i firmatari di `AegisVault` approvano (N firme) il mint di `AegisEUR`.
2. **Prelievo**: `/banking/withdraw` (2FA) → l'utente mette in escrow i token con `requestWithdrawal` → i firmatari pagano e bruciano (`completeWithdrawal`), oppure rimborsano. Dopo 7 giorni l'utente può riprenderseli.

### 5.9 Settlement a batch (storico)

1. `TransactionBundler` aggrega transazioni in un albero Merkle.
2. `/api/v1/settlement/submit-bundle` (ruoli `compliance`/`admin`) pubblica la radice su `AegisBundleVerifier`.
3. È indipendente dal pool.

---

## 6. Mappa delle responsabilità

| Dove | Cosa avviene oggi |
|---|---|
| **Dispositivo dell'utente** | <ul><li>Generazione e custodia di `spending_secret` e delle chiavi EOA.</li><li>Calcolo di pseudonimo, note, nullifier e percorsi Merkle.</li><li>Generazione della prova `spend` (oggi dimostrata in Node, non ancora in un'app reale).</li><li>Firma delle transazioni EURC e della challenge di collegamento.</li><li>Verifica locale di credenziali e decifrature (demo).</li></ul> |
| **Backend (operatore regolato)** | <ul><li>Account, ruoli, 2FA.</li><li>KYC e decisione.</li><li>**Emissione delle credenziali KYC** (chiave dell'emittente).</li><li>**Relay** con pagamento del gas.</li><li>Registro operatore.</li><li>Operazioni SEPA.</li><li>Reporting.</li><li>Viewing key v2 (con segreti custoditi).</li><li>Flusso regolatorio v2.</li><li>ProofMint.</li><li>Oracle, bridge (stub), bundler.</li></ul> |
| **On-chain** | <ul><li>Verifica della prova.</li><li>Albero degli impegni e storico delle radici.</li><li>Nullifier e rate nullifier.</li><li>Policy (emittenti, giurisdizioni, tier, chiavi L2/L3, limiti).</li><li>Custodia dei token nel pool.</li><li>Eventi di disclosure.</li><li>Riserva e mint/burn multisig (`AegisVault`).</li><li>Ancoraggi (ProofMint, bundle).</li></ul> |
| **Solo in caso di disputa o richiesta** | <ul><li>Decifratura L2/L3 da parte del comitato a soglia, per singola transazione.</li><li>L4 (identità) presso l'emittente KYC su ordine del giudice: fuori dal sistema.</li><li>Rimborso dell'escrow di `AegisVault` dopo 7 giorni.</li><li>Recovery con guardiani dello smart account.</li><li>Revoca d'emergenza di un emittente (`setIssuer(false)`), pausa del pool.</li></ul> |

---

## 7. Gap e osservazioni strutturali

### 7.1 Parti mancanti rispetto alla tesi

1. **Client Local-First reale.** Non esiste un wallet (browser o mobile) che generi prove con bb.js, sincronizzi l'albero dagli eventi, scansioni e decifri le proprie note e chiami `/pool/relay`. La demo simula pool e prova.
2. **Cifratura delle note per il destinatario.** I campi `encryptedOutput` sono previsti dal contratto ma nessun codice produce note cifrate per la chiave del destinatario, né le scansiona.
3. **Viewing key dell'utente sulle proprie note** (livello "consenso" del documento di disclosure). Non c'è.
4. **Account Abstraction effettiva.** Mancano paymaster con fee nel token, factory, bundler ERC-4337, passkey (P-256/WebAuthn) e il collegamento smart account ↔ pool.
5. **Settlement sussidiario/aggregato.** Ogni transazione del pool va on-chain singolarmente a circa 5,3 M gas. Non c'è aggregazione di prove né un livello "edge" che regoli solo periodicamente. Il bundler esistente aggrega transazioni pubbliche, non prove.
6. **Comitato di disclosure operativo.** DKG, DLEQ e decifratura a soglia esistono come libreria. Mancano l'orchestrazione di rete, un endpoint che colleghi `disclosure_policy` → richiesta di firme → decifratura, e il registro di audit on-chain descritto nel documento.
7. **Deploy pubblico.** Nessun indirizzo su testnet, nessun file `deployments/amoy.json`, nessuna verifica dei contratti su explorer.

### 7.2 Parti sovradimensionate o poco chiare

- **Due generazioni di architettura nello stesso albero.** Storica: token pubblico, server che "fa ZK", bundler. Attuale: pool confidenziale con prove sul client. Esempi:
  - `AegisEUR.transferWithProof` / `NoirVerifier`, dichiarati legacy;
  - `compliance_engine.ZKProofStub`;
  - `noir_bridge.py` (proving lato server con nargo);
  - `crypto_primitives.py` (Pedersen semplificato, MiMC, accanto al Poseidon2 corretto);
  - `wallet_service.py`, chiavi nel backend anche se dichiarato "client-side".
- **Quattro sistemi di viewing key/disclosure** (§4.6) senza una gerarchia dichiarata tra loro.
- **ProofMint/HALA** è un prodotto diverso: ha frontend, marchio, modello di pricing e contratto propri, e condivide backend, database e CI con AEGIS.
- **Bridge e oracle** sono esposti via API ma non servono al flusso del pool. Il bridge in produzione è uno stub.
- **Circuiti `balance_proof` e `compliance_proof`** hanno verificatori generati ma nessun consumatore.

### 7.3 Dipendenze rischiose

- **Accoppiamento stretto Noir 1.0 / bb.js 5.3 / verificatore generato.** Un aggiornamento di bb cambia il verificatore e il formato della prova: i tre vanno aggiornati insieme.
- **Crittografia su misura non ancora sottoposta ad audit:**
  - `Poseidon2.sol` generato;
  - firma Schnorr-Grumpkin delle credenziali;
  - cifratura ECDH + keystream Poseidon2;
  - DKG/DLEQ in JS puro.
  Il documento di disclosure stesso indica l'audit come prerequisito.
- **Costo del gas.** Circa 5,3 M gas per transazione e verificatori compilati con `runs: 1` per stare nei limiti di dimensione. È sostenibile su Polygon, oneroso su L1.
- **Fiducia nell'emittente KYC.** La chiave dell'emittente vive nel backend (`POOL_ISSUER_KEY`). Una sua compromissione permette credenziali false finché non si chiama `setIssuer(false)`.
- **Governance.** Il contratto raccomanda un multisig con timelock come owner, ma gli script di testnet usano un EOA.
- **Servizi esterni.** Anthropic API per il triage AI (opzionale), Chainlink, IPFS (ProofMint), RPC pubblici per Amoy.
- **CI di sicurezza non bloccante** (`|| true` su bandit e pip-audit).

### 7.4 Dove la struttura del repository non comunica bene l'architettura

- **Il README presenta ancora l'architettura storica.** Il diagramma mermaid è centrato su `AegisEUR → NoirVerifier`, la tabella dei flussi parla di `transferWithProof` e la descrizione dice "Math-based decentralized bank". `ShieldedPool` compare come una riga tra le altre, pur essendo il nucleo.
- **Riferimenti non allineati nel README:**
  - la "Project Structure" cita `routers/proof.py` e `routers/viewing_keys.py`, che non esistono;
  - lo stack dichiara "Solidity 0.8.20";
  - `NoirVerifier` è descritto come "UltraPlonk", mentre il sistema usa UltraHonk.
- **Moduli di dominio Python sparsi nella radice** (`pool_service.py`, `banking_operations.py`, `compliance_engine.py`…) accanto ai pacchetti (`bundler/`, `bridge/`, `viewing_keys/`…). Il confine tra "nucleo del protocollo", "servizi dell'operatore" e "legacy" non si legge dalle cartelle.
- **L'unica UI del protocollo è `app/demo/`.** Non dichiara il proprio legame con `sdk/` se non tramite un symlink, mentre `frontend/` (il nome più ovvio) appartiene a ProofMint.
- **Documentazione.** Esiste un solo documento di design (`docs/DISCLOSURE_GRADUATA.md`, in italiano); il resto della documentazione è in inglese. Mancano un documento sul modello di minaccia e uno sul ciclo di vita delle note.

---

## 8. Sintesi finale

| Pilastro della tesi | Maturità | Commento |
|---|---|---|
| ZK-native | **Alta** | Circuito `spend` completo, verificato on-chain con prove reali, testato vincolo per vincolo |
| Programmable / Selective Privacy | **Medio-alta** | Disclosure graduata imposta dalla prova, KYC nella prova, chiavi a soglia con DKG/DLEQ. Mancano l'orchestrazione del comitato e la viewing key dell'utente; c'è un sistema parallelo lato server |
| Local-First | **Media-bassa** | SDK completo e coerente, server che non vede segreti nel pool. Manca però un client reale che generi prove e gestisca note e albero |
| User-Centric & Verifiable | **Media** | Il modello del pool è corretto (l'utente dimostra, la rete verifica). Il backend resta però centrale per molte funzioni e convivono moduli "server-centric" |
| Settlement sussidiario | **Bassa** | Ogni transazione è regolata singolarmente; nessuna aggregazione di prove |
| UX astratta | **Bassa** | Relayer con fee nel token sì; paymaster, passkey e integrazione dello smart account no |

**Valutazione complessiva.** AEGIS ha un **nucleo crittografico e on-chain di buona qualità, già allineato alla tesi**: `noir_circuits/spend` + `contracts/ShieldedPool.sol` + `sdk/aegis-core.mjs` + `pool_service.py`. Ha anche un'idea originale e ben motivata, la disclosure graduata per base legale con chiavi a soglia, documentata in `docs/DISCLOSURE_GRADUATA.md`.

Il progetto nel suo insieme si presenta però come **la sovrapposizione di tre cose**:

1. il protocollo confidenziale (maturo nel nucleo, incompleto ai bordi: client, cifratura delle note, comitato);
2. uno stack bancario e regolatorio server-centric ereditato (solido come software, ma in parte in tensione con il principio Local-First);
3. un secondo prodotto, ProofMint/HALA, con vita propria.

Oggi la tesi User-Centric & Verifiable è **dimostrata a livello di protocollo** (in locale, con test end-to-end), **non ancora a livello di prodotto**. Mancano un client che porti il proving sul dispositivo, un deploy pubblico verificabile e una struttura del repository che renda evidente quale parte è il protocollo e quale è il contorno.

*Punti ambigui, dichiarati:*
- Non è specificato se `AegisEUR`/`AegisVault` (EMT propria) resti una strategia attiva o alternativa all'uso di EURC/EURe nel pool. Il codice supporta entrambe.
- Non è chiaro se il sistema di viewing key v2 debba sopravvivere accanto alla disclosure nel circuito, o riguardi solo i dati off-chain dell'operatore.
- Lo stato di ProofMint come parte di AEGIS o come prodotto separato non è dichiarato da nessuna parte.
