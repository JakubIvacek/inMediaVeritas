# TODO — Odkaz na paper (IEEE BRAINS 2026)

* [x] Link "Paper submitted to IEEE BRAINS 2026 →" momentálne vedie na GitHub repo `InMediaVeritas/Documentation` namiesto priamo na paper
* [x] Pridať samotné PDF (stiahnuté z `InMediaVeritas/Documentation` a uložené do `imgs/paper.pdf`)
* [x] Zmeniť href na priamy odkaz na PDF s `target="_blank"`, nech sa otvorí v novej karte namiesto presmerovania na GitHub
  * GitHub raw link (`raw.githubusercontent.com/...`) sa neplánoval použiť — servíruje PDF ako `Content-Type: application/octet-stream`, čo väčšinu prehliadačov núti sťahovať namiesto zobrazenia. Self-hosted PDF cez Vercel sa servíruje správne ako `application/pdf`.
* [x] "Docs" v navigácii zostáva smerovať na GitHub repo (celá dokumentácia), iba paper-link a "Documentation & paper" trust-link idú na PDF
