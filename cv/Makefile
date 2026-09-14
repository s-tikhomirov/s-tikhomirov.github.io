TEX = Tikhomirov-CV.tex
OUTDIR = build
PDF = ../assets/Tikhomirov-CV.pdf
BUILT_PDF = $(OUTDIR)/Tikhomirov-CV.pdf

.PHONY: pdf clean

pdf:
	mkdir -p $(OUTDIR)
	latexmk -pdf -interaction=nonstopmode -outdir=$(OUTDIR) $(TEX)
	cp $(BUILT_PDF) $(PDF)

clean:
	latexmk -C -outdir=$(OUTDIR) $(TEX)
	rm -rf $(OUTDIR)
