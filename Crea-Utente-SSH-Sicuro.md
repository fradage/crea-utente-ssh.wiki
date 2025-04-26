# 🛡️ Crea Utente SSH Sicuro

Benvenuti nella Wiki ufficiale di **Crea Utente SSH Sicuro**!

Questo progetto fornisce uno script Bash semplice e robusto per creare utenti Linux con:
- Accesso SSH sicuro solo tramite **chiave pubblica**
- **Privilegi sudo** senza richiesta di password
- **Login SSH disabilitato** per l'accesso tramite password
- **Generazione automatica** della coppia di chiavi SSH

---

## 📋 Requisiti

- Sistema Linux (Ubuntu, Debian, CentOS, RHEL, AlmaLinux, Rocky...)
- Permessi `sudo`
- Pacchetto `openssh-client` installato (`ssh-keygen`)

---

## ⚙️ Installazione

1. Clona questa repository:
   ```bash
   git clone https://github.com/fradage/crea-utente-ssh.git
   cd crea-utente-ssh
Rendi eseguibile lo script:

bash
Copy
Edit
chmod +x crea_utente.sh
🚀 Utilizzo
Lancia lo script passando come parametro il nome utente da creare:

bash
Copy
Edit
./crea_utente.sh nome_utente
Esempio pratico:
bash
Copy
Edit
./crea_utente.sh mario
Lo script:

Crea l'utente Linux

Genera chiavi SSH senza passphrase

Imposta authorized_keys

Aggiunge ai sudoers senza password

Disabilita login password

Aggiorna configurazione SSHD

🛠️ Troubleshooting
Errore sudo: command not found ➔ installa il pacchetto sudo.

Errore ssh-keygen: not found ➔ installa openssh-client.

Login ancora con password attiva ➔ assicurati che sshd_config abbia:

nginx
Copy
Edit
PasswordAuthentication no
AuthenticationMethods publickey
🧩 Roadmap futura
Aggiungere supporto a chiavi ed25519

Modalità interattiva per configurare più utenti

Parametro opzionale per scegliere se usare passphrase

Creato da Francesco (Fradage) - versione 1.0.0