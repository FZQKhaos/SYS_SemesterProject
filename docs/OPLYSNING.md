# Normalt!

Må man ikke dele /docs/vault-cluster-vault-2026-11-03T12_25_44.173Z.json
ind i projektet, men det er bare et skole projekt,
og jeg tænkte at det overlever vi jo nok...

## Dette var bare for oplysningens skyld, og det er ikke noget man skal gøre i virkeligheden.

Så er du det rigtige sted, og du kan fortsætte med trin C fra før:

Username: profile-svc
Password: DætteÆrÆtP@ssw0rd
Generated Token’s Policies: profile-read

> **Bevidst undtagelse i kursusprojektet:** Vault-init-output og udviklings-credentials ligger committet i repoet (`docs/OPLYSNING.md` og `docs/vault-cluster-vault-….json`). Vault kører kun lokalt (`127.0.0.1`, uden TLS, ingen rigtige data). I en rigtig løsning må init-output, unseal keys og passwords aldrig committes. De skal ligge i en password manager eller et secret store, og Vault skal initialiseres igen, og passwords roteres, hvis de er lækket.
