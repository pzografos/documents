DOCS    := cv cv-architect coverletter-architect
SOURCES := base.tex preamble.tex awesome-cv.cls $(wildcard lib/*.tex architect/*.tex)

all: $(DOCS:%=%.pdf)

%.pdf: %.tex $(SOURCES)
	lualatex -interaction=nonstopmode -halt-on-error $<

clean:
	rm -f *.aux *.log *.out

.PHONY: all clean
