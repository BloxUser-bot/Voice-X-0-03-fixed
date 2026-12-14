VOICE X v0.2 – ULTIMATE UPDATE

OBSAH
- Hlasové diktovanie cez SpeechRecognition API prehliadača (ak je podporované).
- Živý prepis, história a osobný slovník.
- Text Studio a lokálne nástroje na úpravu textu.
- Voliteľná korektúra diktovaného textu do spisovnej slovenčiny cez Groq API; ručne alebo automaticky po ukončení diktovania.
- Text-to-Speech cez hlasy dostupné v zariadení.
- Smart Notes: lokálne orientačné zhrnutie a kľúčové slová; nejde o AI model.
- Hlasové príkazy: „ulož prepis“, „vymaž text“, „otvor históriu“, „otvor štúdio“.
- Prekladač cez verejnú online službu MyMemory; vyžaduje internet a text sa odosiela tretej strane.
- Lokálne profily nastavení.
- Export/import JSON, lokálne ukladanie a PWA cache pre základné offline otvorenie.

NASADENIE NA GITHUB PAGES
1. Nahraj obsah tohto priečinka priamo do koreňa repository (nie ZIP ako jediný súbor).
2. Prepíš existujúce súbory index.html, manifest.webmanifest, service-worker.js a README.txt.
3. Commitni zmeny do main.
4. Počkaj na GitHub Pages deployment a obnov web aplikáciu.

DÔLEŽITÉ OBMEDZENIA
- Rozpoznávanie hlasu závisí od prehliadača, zariadenia, povolenia mikrofónu a často aj od online služby prehliadača.
- Offline cache umožní otvoriť aplikáciu a používať lokálne funkcie, ale sama nezaručuje offline rozpoznávanie hlasu.
- Preklad vyžaduje internet a posiela zadaný text externej prekladovej službe. Nepoužívaj ho na citlivý obsah.
- Profily, história a nastavenia sú lokálne v danom prehliadači. Skutočná cloudová synchronizácia medzi zariadeniami nie je súčasťou tejto verzie.
- Groq API kľúč sa ukladá do lokálneho úložiska prehliadača, nie je šifrovaný ani zahrnutý do exportu JSON. Pri AI korektúre sa text odošle na Groq. Kľúč možno odstrániť v Nastaveniach.
- Smart Notes používa jednoduché lokálne pravidlá, nie generatívnu AI.
