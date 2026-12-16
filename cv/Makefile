VARIANTS := cv cv-architect
SOURCES  := base.tex awesome-cv.cls $(wildcard lib/*.tex architect/*.tex)

all: $(VARIANTS:%=%.pdf)

%.pdf: %.tex $(SOURCES)
	lualatex -interaction=nonstopmode -halt-on-error $<

clean:
	rm -f *.aux *.log *.out

.PHONY: all clean
