# ਸਮੂਹ, ਤਰਕ, ਕੰਪਿਊਟੇਸ਼ਨ
# Makefile

# YOU DO NOT HAVE TO USE THIS MAKEFILE
# Just run latexmk -r ../../latexmkrc on whichever tex file you want to compile

.PHONY: FORCE_MAKE all print clean

all: slc-screen-pa.pdf slc-print-pa.pdf slc-print-cover-pa.pdf index.html

print: slc-print-pa.pdf slc-print-cover-pa.pdf

# the cover reads the number of pages of the print version
slc-print-cover-pa.pdf: slc-print-pa.pdf

%-pa.pdf: %.tex FORCE_MAKE
	latexmk -r ../../latexmkrc $<

# the page of the book on builds.openlogicproject.org, made from README.md
index.html: README.md ../../../../misc/index-template.html slc-screen-pa.pdf
	convert slc-screen-pa.pdf[0] slc.png
	pandoc --template ../../../../misc/index-template.html -f markdown -t html -o index.html README.md

clean:
	latexmk -r ../../latexmkrc -c slc-screen.tex slc-print.tex slc-print-cover.tex
