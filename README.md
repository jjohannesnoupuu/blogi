# Andmelood

Quarto veebisait andmelugude jaoks. Postitused on R-is.

## Brauseris (GitHub Codespaces), ilma midagi paigaldamata

1. Ava https://github.com/jjohannesnoupuu/blogi, vajuta rohelist nuppu **Code**, vali kaart **Codespaces** ja **Create codespace on main**.
2. Esimene käivitus võtab umbes 5–10 minutit, sest R, Quarto ja paketid paigaldatakse. Edaspidi avaneb see kiiresti.
3. Avaneb VS Code brauseris. Kui eelistad RStudiot, ava all paneelist **Ports** ja klõpsa rea **RStudio (8787)** juures gloobuseikooni.
4. Kirjuta postitus (vt allpool „Uus postitus”). Eelvaate jaoks käivita terminalis `quarto preview --port 4200`.
5. Avaldamiseks: `quarto render`, siis vasakult **Source Control** paneelist commit ja **Sync**, või terminalis `git add . && git commit -m "Uus lugu" && git push`.

Codespaces on tasuta kuni GitHubi kuulimiidini (isiklikul kontol umbes 60 tundi kuus väikese masinaga). Kui oled lõpetanud, peata codespace aadressil https://github.com/codespaces, siis aega ei kulu.

## Oma arvutis: vaja läheb

- [Quarto](https://quarto.org/docs/get-started/)
- R ja paketid: `install.packages(c("rmarkdown", "dplyr", "ggplot2", "plotly", "scales"))`
- RStudio või Positron (valikuline, aga mugav)

## Uus postitus

1. Tee kaust `posts/minu-uus-lugu/` ja sinna fail `index.qmd` (kopeeri näidispostituse päis).
2. Pane andmefail samasse kausta.
3. Vaata eelvaadet: `quarto preview`
4. Kui valmis: `quarto render`, siis `git add . && git commit -m "Uus lugu" && git push`

Kaust `_freeze/` peab koos postitusega GitHubi minema, sest GitHub ei käivita R-koodi, vaid kasutab sinu arvutis arvutatud tulemusi.

## Avaldamine

Esimesel korral käivita oma arvutis üks kord `quarto publish gh-pages`. Edaspidi avaldab GitHub Actions saidi automaatselt iga `git push` järel. Repo seadetes (Settings → Pages) peab allikaks olema haru `gh-pages`.
