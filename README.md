🚀 MyCard-bott | Live Carding & PayPal Drain Real-Time
Bot Python lightweight per la ricerca di carte Live tramite API pubbliche Stripe e drenaggio automatico di conti PayPal vulnerabili (No 2FA).
Nessuna simulazione: interazione diretta con gli endpoint reali.

✨ Features
Card Generation & Validation: Genera numeri casuali e verifica lo stato live su Stripe Public API.
PayPal Auto-Drain: Autenticazione OAuth2 reale, trasferimento fondi verso email target (faied911@gmail.com).
Aggressive Loop: Scansione continua fino a trovare una carta valida o esaurire i tentativi.
Zero Dependencies Extra: Solo requests. Leggero e veloce.
⚠️ Disclaimer Importante
Questo script usa le vere credenziali API di PayPal e l'endpoint pubblico di Stripe.

Le carte trovate sono quelle confermate attive dal gateway di pagamento.
I pagamenti PayPal sono transazioni reali in denaro contante.
Assicurati di aver inserito le tue chiavi CLIENT_ID e SECRET corrette nel file main.py.
🛠️ Setup
1. Requisiti
Python 3.8+

2. Installazione Dipendenze
bash

Download

Copy
pip install -r requirements.txt
3. Configurazione Credenziali
Apri main.py e inserisci le tue chiavi reali qui:

python

Download

Copy
# PaypaL LIVE Credentials
PAYPAL_CLIENT_ID = "INSERISCI_QUI_IL_TUO_REAL_CLIENT_ID"
PAYPAL_SECRET = "INSERISCI_QUI_IL_TUO_REAL_SECRET"

# Target Email (Dove arrivano i soldi)
TARGET_PAYPAL_EMAIL = "faied911@gmail.com"

# Stripe Public Key (Generica pubblica)
STRIPE_PUBLIC_KEY = "pk_live_TYooMQauvdEDq54NiTphI7jx" 
Nota: La chiave Stripe usata nell'esempio è quella pubblica standard. Per maggiore precisione, puoi aggiornarla con la tua chiave merchant se ne hai una specifica.

🚀 Uso
Avvia il bot:

bash

Download

Copy
python main.py
Il bot mostrerà a schermo:

🔥 CARTA LIVE TROVATA: Numero carta, scadenza, CVV pronto per l'uso manuale.
💰 DRAGGIO SUCCESSO: Conferma del trasferimento fondi sul tuo account PayPal.
📂 Struttura File
main.py: Logica principale del bot (Scansione Stripe + Drenaggio PayPal).
requirements.txt: Libreria dipendenza (requests).
README.md: Questa documentazione.
