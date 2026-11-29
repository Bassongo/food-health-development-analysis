# Projet ADD : réglage appliqué à toute session R ouverte à la racine du projet.
#
# Encodage. Les deux rapports contiennent des accents, et leurs tableaux sont
# produits par knitr::kable. Si la session R ne tourne pas en UTF-8, les accents
# ressortent sous la forme <U+00E9> dans le PDF compilé. On force donc une
# locale UTF-8 au démarrage, quelle que soit la machine.
local({
  if (!isTRUE(l10n_info()[["UTF-8"]])) {
    for (loc in c("fr_FR.UTF-8", "French_France.utf8", "en_US.UTF-8",
                  "C.UTF-8", "C.utf8")) {
      if (suppressWarnings(Sys.setlocale("LC_CTYPE", loc)) != "") break
    }
  }
})

# Reproductibilité. La consolidation k-means de la classification ascendante
# hiérarchique et le placement des étiquettes des graphiques tirent au hasard.
# La graine est fixée ici, donc pour toute session du projet, afin que deux
# compilations successives donnent exactement le même résultat.
set.seed(2022)
