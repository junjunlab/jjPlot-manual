# jjPlot manual

[Read the manual](https://junjunlab.github.io/jjPlot-manual/) or [browse jjPlot](https://github.com/junjunlab/jjPlot).

Install jjPlot 0.0.4, bookdown and Pandoc. From this directory run the following in R.

```r
bookdown::render_book("index.Rmd", "bookdown::gitbook")
file.copy("jjplot-logo.svg", "_book", overwrite = TRUE)
```

The numbered chapters are listed in `_bookdown.yml`. The public site uses the contents of `_book` and keeps its editable sources in `source/`.
