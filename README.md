# DHM Audit

An open, offline, cocreation ready framework for auditing rank stability of subnational Digital Health Maturity (DHM) scores in low and middle income countries.

Companion code, data, offline tool and manuscript for:

> Chowdhury SH, Ahammed Diptho R, Ghosh P, Basak S, Azad MAK. Auditing Subnational Digital Health Maturity Rankings in Low and Middle Income Countries. Submitted to International Journal of Medical Informatics, special issue on digital health maturity (deadline 31 March 2027).

## Repository layout

* paper/         LaTeX manuscript source and compiled PDF
* code/          Core audit framework and figure generator
* data/          Public Bangladesh Bureau of Statistics divisional ICT indicators
* figures/       Publication figures as PDF and PNG
* tool/          Single file offline HTML cocreation console
* requirements.txt, CITATION.cff, LICENSE

## Reproduce the paper

~~~
pip install -r requirements.txt
cd code && python3 make_figures.py
cd ../paper && pdflatex dhm_audit && bibtex dhm_audit && pdflatex dhm_audit && pdflatex dhm_audit
~~~

## Use the cocreation console

Open tool/dhm_invar_console.html in any modern browser. No server, no internet, no install.

## Data sources

* Bangladesh Bureau of Statistics. ICT Use and Access by Individuals and Households 2022. Dhaka: BBS, 2022.
* Bangladesh Bureau of Statistics. ICT Access and Use by Households and Individuals Survey 2023. Dhaka: BBS, 2024.

## Licence

Code and tool: MIT. Text, figures and manuscript: CC BY 4.0 until the IJMI copyright transfer.

## Contact

Safiul Haque Chowdhury, safiul.haque@bu.edu.bd (ORCID 0009-0003-7098-2476).
