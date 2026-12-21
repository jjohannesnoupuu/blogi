# Andmelood

Quarto veebisait andmelugude jaoks. Postitused on R-is.

## Vaja läheb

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
