# Workflow-Testergebnisse

Die Vorgänge wurden aus der Kitodo-Oberfläche mit drei unten beschrieben
Workflows prozessiert. Die Ergebnisse und die Rechenzeiten (gesamt und
separat für jeden Workflow-Schritt) werden auf Folgeseiten gezeigt.

## Workflows

### Einschrittiger WF tesserocr-recognize („Simple“):

```
tesserocr-recognize -P segmentation_level region -P model frak2021 -I OCR-D-IMG -O OCR-D-OCR

fileformat-transform -P from-to "page alto" -P script-args "--no-check-border --dummy-word" -I OCR-D-OCR -O FULLTEXT
```

### Mehrschrittiger WF mit eynollah-segmentierung („Complex_Var2“):

```
sbb-binarize -P model default-2021-03-09 -I OCR-D-IMG -O binar

eynollah-segment -P models default -P curved_line true -P allow_scaling true -I binar -O segment

cis-ocropy-dewarp -I segment -O dewarp

tesserocr-recognize -P textequiv_level word -P find_tables true -P model frak2021 -I dewarp -O output

fileformat-transform -P from-to "page alto" -P script-args "--no-check-border --dummy-word" -I output -O FULLTEXT
```

### Mehrschrittiger WF mit ocropy-segmentierung („Complex_Var5“):

```
sbb-binarize -P model default-2021-03-09 -I OCR-D-IMG -O binar

cis-ocropy-segment -I binar -O segment -P level-of-operation page

cis-ocropy-dewarp -I segment -O dewarp

tesserocr-recognize -P textequiv_level word -P find_tables true -P model frak2021 -I dewarp -O output

fileformat-transform -P from-to "page alto" -P script-args "--no-check-border --dummy-word" -I output -O FULLTEXT
```

## Vorgang aus Colibri-Sammlung mit Kitodo-Test ID 5644, publiziert im Testsystem mit Signatur 0000-0004 (eine Seite)

![](Pictures/10000200000004D8000002A51904CF59433E9B9F.png)


## Vorgang aus pharm. Zeitung mit Kitodo-Test ID 5645, publiziert im Testsystem mit Signatur 0000-0002 (eine Seite)

![](Pictures/10000200000004D90000028403B1C1B0BAD7A95D.png)

## Vorgang aus mit Kitodo-Test ID 5640, publiziert im Testsystem mit Signatur 0000-0003 (sieben Seiten)

![](Pictures/10000200000004DC0000023B463EB344BC09DBFA.png)
![](Pictures/10000200000004F3000002A90A1997BF7E1D6E21.png)
