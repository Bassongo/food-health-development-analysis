# Applied to every R session opened at the project root.
#
# Encoding. Both reports contain accented characters and their tables are
# produced by knitr::kable. If the R session does not run in UTF-8, accents
# show up as <U+00E9> in the compiled PDF. A UTF-8 locale is therefore forced
# at startup, whatever the machine.
local({
  if (!isTRUE(l10n_info()[["UTF-8"]])) {
    for (loc in c("fr_FR.UTF-8", "French_France.utf8", "en_US.UTF-8",
                  "C.UTF-8", "C.utf8")) {
      if (suppressWarnings(Sys.setlocale("LC_CTYPE", loc)) != "") break
    }
  }
})

# Reproducibility. The k-means consolidation of the hierarchical clustering and
# the label placement of the plots both draw at random. The seed is fixed here,
# hence for every session of the project, so that two successive renders give
# exactly the same output.
set.seed(2022)
