.PHONY: all clean

all: syllabus.pdf

syllabus.pdf: syllabus.tex
	latexmk -pdf -interaction=nonstopmode -halt-on-error syllabus.tex

clean:
	latexmk -c syllabus.tex
