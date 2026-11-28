# ArinolaBank — Python Banking System Prototype

A command-line banking simulation modelling account management, transaction processing and role-based banking workflows.

## Features
- Three user roles: client, employee and administrator, with separate menus and role checks for banking operations.
- Account creation using UUIDs, balance enquiries, transfers, deposits, withdrawals and timestamped debit/credit histories.
- Local JSON persistence for users, accounts and transaction records; salted PBKDF2-SHA256 password hashing.
- Modular Python design separating business logic, data models, persistence, CLI and cryptographic utilities.

## Run locally
```bash
git clone https://github.com/Mide6x/banksys.git
cd banksys
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python banking_system/main.py
```

## Scope and limitations
Educational prototype only: use fictional data and credentials. Registration allows self-selected roles; monetary values use floats, JSON writes are non-atomic, and transaction descriptions are retained in plaintext. The customer information menu references an unimplemented method. The AI-generated `crypto_utils.py` includes experimental Fernet/RSA utilities and requires review; encryption at rest is not implemented. Production deployment would require stronger authorisation, decimal arithmetic, transactional storage, comprehensive validation, key management and automated tests.
