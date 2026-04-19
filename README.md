# Supabase Keep-Alive + Backup su Google Drive

Workflow GitHub Actions che ogni 3 giorni:
1. Esegue un ping sul database Supabase (evita la pausa per inattività dopo 7 giorni)
2. Fa `pg_dump` completo del DB
3. Cifra il dump con GPG (AES-256, password-based)
4. Carica il backup cifrato su Google Drive via rclone
5. Ruota i backup: mantiene solo gli ultimi 30

---

## Struttura nel repo

Metti il file del workflow qui:

```
.github/
  workflows/
    supabase-keepalive-backup.yml
```

---

## Setup — 5 step

### 1. Recupera la connection string di Supabase

Dalla dashboard Supabase → **Settings** → **Database** → sezione **Connection string**.

**Importante:** usa la stringa del **Session pooler** (non la "Direct connection"), perché GitHub Actions non garantisce connettività IPv6 e la direct connection di Supabase è IPv6-only sul piano free. Il pooler invece risponde su IPv4.

Formato tipico:
```
postgres://postgres.PROJECTREF:PASSWORD@aws-0-REGION.pooler.supabase.com:5432/postgres
```

Sostituisci `[YOUR-PASSWORD]` con la password del DB (quella che hai impostato alla creazione del progetto; se non la ricordi puoi resettarla nello stesso pannello).

> **Attenzione ai caratteri speciali nella password.** Se la password contiene `@`, `#`, `%` o altri caratteri riservati negli URL, la connection string risulterà malformata e la connessione fallirà. La soluzione più semplice è usare una password senza caratteri speciali (solo lettere e cifre). In alternativa, puoi fare l'URL-encoding del carattere problematico (es. `@` → `%40`, `#` → `%23`).

Testa in locale prima di andare avanti:
```bash
psql "postgres://postgres.xxx:yyy@aws-0-zzz.pooler.supabase.com:5432/postgres" -c "SELECT 1;"
```

### 2. Configura rclone per Google Drive (sulla tua macchina, una sola volta)

Installa rclone:
- macOS: `brew install rclone`
- Windows: `winget install Rclone.Rclone`
- Linux: `curl https://rclone.org/install.sh | sudo bash`

Poi lancia la configurazione interattiva:
```bash
rclone config
```

Rispondi così:
- `n` (new remote)
- Nome: **`gdrive`** ← usa esattamente questo nome, il workflow se lo aspetta
- Storage: cerca `drive` nell'elenco (Google Drive)
- `client_id` / `client_secret`: lascia vuoto (premi Invio)
- Scope: `1` (full access)
- Service account: lascia vuoto
- Edit advanced config: `n`
- Use web browser to automatically authenticate: `y`
- Si aprirà il browser: fai login con il tuo account Google e autorizza
- Shared drive: `n` (a meno che tu non voglia usare un Google Workspace shared drive)
- Is this OK: `y`
- Quit: `q`

Verifica che funzioni:
```bash
rclone lsd gdrive:
```

### 3. Codifica `rclone.conf` in base64

Il file è qui:
- macOS/Linux: `~/.config/rclone/rclone.conf`
- Windows: `%APPDATA%\rclone\rclone.conf`

Codifica in base64 (singola riga):

**macOS/Linux:**
```bash
base64 -w 0 ~/.config/rclone/rclone.conf
# macOS non ha -w, usa:
base64 -i ~/.config/rclone/rclone.conf | tr -d '\n'
```

**Windows PowerShell:**
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:APPDATA\rclone\rclone.conf"))
```

Copia l'output (lunga stringa).

### 4. Configura i secret su GitHub

Nel tuo repo: **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.

Crea questi tre secret:

| Nome | Valore |
|------|--------|
| `SUPABASE_DB_URL` | La connection string del session pooler (step 1) |
| `RCLONE_CONF_B64` | Il base64 di `rclone.conf` (step 3) |
| `BACKUP_PASSPHRASE` | Una password forte per cifrare i backup (generala con un password manager, minimo 25 caratteri) |

**Salva la `BACKUP_PASSPHRASE` nel tuo password manager ORA.** Senza di essa i backup sono inutilizzabili. Non c'è recupero.

### 5. Committa e testa

```bash
mkdir -p .github/workflows
cp supabase-keepalive-backup.yml .github/workflows/
git add .github/workflows/supabase-keepalive-backup.yml
git commit -m "Add Supabase keep-alive + encrypted backup workflow"
git push
```

Poi vai su **Actions** nel tuo repo → seleziona il workflow → **Run workflow** per lanciarlo subito a mano e vedere se fila tutto liscio. Dopo il primo run dovresti vedere il file su Google Drive in `/Backups/Supabase/`.

---

## Come ripristinare un backup

Scarica il file `.gpg` da Google Drive, poi:

```bash
# 1. Decifra
gpg --batch --passphrase "LA_TUA_PASSPHRASE" \
    --decrypt supabase-YYYYMMDD-HHMMSS.sql.gpg > backup.sql

# 2. Ripristina (su un nuovo progetto Supabase o sullo stesso)
psql "postgres://postgres.xxx:yyy@...pooler.supabase.com:5432/postgres" -f backup.sql
```

Il dump usa `--clean --if-exists`, quindi eliminerà e ricreerà gli oggetti esistenti. Se vuoi ripristinare su un DB vuoto va bene lo stesso.

---

## Personalizzazioni rapide

Tutto nel file workflow, nella sezione `env:` in alto:

- **Frequenza**: cambia il `cron`. `'17 4 */3 * *'` = ogni 3 giorni alle 04:17 UTC. Per ogni 2 giorni: `'17 4 */2 * *'`. Syntax reference: https://crontab.guru
- **Path su Google Drive**: modifica `GDRIVE_PATH`. Es: `"gdrive:/Personal/Backups/MyApp"`.
- **Retention**: modifica `RETENTION`. Default 30.

---

## Troubleshooting

**`pg_dump: error: server version mismatch`**
Il runner Ubuntu ha già una versione di `pg_dump` preinstallata che prende precedenza. Il workflow risolve questo usando il path completo `/usr/lib/postgresql/17/bin/pg_dump`. Se Supabase aggiorna a PostgreSQL 18, dovrai cambiare sia il pacchetto (`postgresql-client-17` → `postgresql-client-18`) sia il path nel workflow (`/usr/lib/postgresql/17/` → `/usr/lib/postgresql/18/`).

**`FATAL: Tenant or user not found`**
Probabilmente stai usando la stringa "Direct connection" invece del "Session pooler". Riprendi la stringa corretta dalla dashboard.

**`could not translate host name "RpbP7P3@aws-..."` o errore simile nel keep-alive**
La password del DB contiene un carattere speciale (tipicamente `@`) che spezza il parsing dell'URL. Reimposta la password Supabase usando solo lettere e cifre, poi aggiorna il secret `SUPABASE_DB_URL` su GitHub.

**`rclone: Failed to create file system: couldn't find...`**
Il secret `RCLONE_CONF_B64` non è codificato correttamente o il remote non si chiama `gdrive`. Ricontrolla lo step 2/3.

**Il workflow è partito in ritardo di ore**
Normale per i cron di GitHub Actions durante picchi di carico: non garantiscono puntualità. Motivo per cui giriamo ogni 3 giorni invece che ogni 6 — c'è margine.

**Google Drive dice "quota exceeded"**
Google Drive offre 15 GB gratuiti (condivisi con Gmail e Google Photos). Se la quota si esaurisce, abbassa `RETENTION` oppure limita il dump a determinati schemi con `--schema=public` nel comando `pg_dump`.

---

## Cosa NON è coperto da questo workflow

- **Supabase Storage** (file caricati dagli utenti): `pg_dump` salva solo il database Postgres, non i file in Storage. Se usi Storage in modo significativo, serve un secondo job che scarichi il bucket (via `supabase` CLI o API S3-compatible).
- **Edge Functions code**: dovrebbe già essere in git, non serve backuparlo.
- **Auth users in altri providers**: gli user sono in tabelle `auth.*` del DB quindi sono nel dump. Ok.
