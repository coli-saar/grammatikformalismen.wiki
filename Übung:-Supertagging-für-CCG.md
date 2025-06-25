
### Überblick

In dieser Übung werden Sie einen CCG-Parser auf der Grundlage von Supertagging entwickeln. Ihre Aufgabe ist die Implementierung des neuronalen Supertagging-Modells; der Rest wird in Code erledigt, den ich für Sie schon geschrieben habe.

Das Gesamtsystem besteht aus zwei Teilen: dem [Supertagger](https://github.com/coli-saar/ccg-supertagger) und dem [Parser](https://github.com/coli-saar/ccg-parser). Die Aufgabe des Supertaggers ist es, für jedes Wort im Satz die N besten Supertags vorherzusagen und ihnen Scores zuzuweisen.
Die Ergebnisse speichert er in einer JSON-Datei.
 Der Parser konstruiert dann aus den vorhergesagten Supertags die tatsächlichen CCG-Ableitungsbäume.

### Parser ausprobieren (10 Punkte)

Laden Sie zunächst die aktuelle Release des Parsers von [dieser Webseite](https://github.com/coli-saar/ccg-parser/releases) herunter (Datei "ccg-parser-<version>.jar"). Sie müssen außerdem [Java installieren](https://www.oracle.com/de/java/technologies/downloads/), wenn Sie das nicht schon für eine frühere Übung gemacht haben. Sie brauchen mindestens Java 13 - Sie können aber gerne auch eine aktuelle Version verwenden.

Folgen Sie den Anleitungen im [Parser-README](https://github.com/coli-saar/ccg-parser), um aus den Supertags in der Demo-Datei [supertags.json](https://github.com/coli-saar/ccg-parser/blob/main/supertags.json) einen CCG-Ableitungsbaum zu erzeugen. Beachten Sie, dass Sie ein optionales Argument `<output-directory>` angeben können. Wenn Sie das machen, werden die CCG-Bäume in diesem Verzeichnis als menschenlesbare Bilddateien gespeichert. Geben Sie ein Bild des Baums ab, der für die Demo-Datei erzeugt wird.

### Supertagger trainieren (30 Punkte)

Laden Sie den Code für den Supertagger aus dem [Supertagger-Repository](https://github.com/coli-saar/ccg-supertagger) herunter. Sie brauchen außerdem eine Kopie der [CCGbank](https://groups.inf.ed.ac.uk/ccg/ccgbank.html), einer nach CCG konvertierten Version der Penn Treebank. Sie erhalten sie am einfachsten, indem Sie die Datei `/project/corpora/CCGBank/LDC2005T13.tgz` von einem Coli-Server herunterladen (z.B. `login.coli.uni-saarland.de`).

Kopieren Sie `example-config.yml` in eine Datei `config.yml` und editieren Sie diese Datei geeignet. Sie können zum Ausprobieren gerne die Trainingsdaten erstmal auf ein paar wenige Dateien einschränken. Für eine vollständige Lösung sollten Sie den Tagger dann aber auf den vollständigen Trainingsdaten trainieren. Sie brauchen dafür evtl. einen Coli-Computeserver oder Colab; ich habe auf tony-1 zum Training etwa eine halbe Stunde gebraucht.

Trainieren Sie dann den Tagger (`python train.py`) und geben Sie einen Screenshot einer fertig trainierten Lernkurve auf W&B ab. Es sollte eine Tagging-Accuracy auf dem Dev-Set (Section 22) von etwas über 90% herauskommen.

### Parsing (20 Punkte)

Beim Training werden die Gewichte des Tagging-Modells gelernt. Sie können sie in einer Datei speichern, indem Sie deren Namen im Parameter `model_filename` in der Datei `config.yml` angeben. Die gespeicherten Gewichte können Sie mit dem Programm `supertagger.py` laden, das dann das eigentliche Supertagging ausführt.

Sie rufen `supertagger.py` wie folgt auf:

```
python supertagger.py -O <supertags.json> -n <N> -m <model_filename> <dateinamen.auto>
```

Dabei ist `<model_filename>` der Name der Datei, in der Sie die Modellgewichte gespeichert haben; `<N>` ist die Anzahl der besten Supertags, die für jedes Wort gespeichert werden sollen (z.B. 2 oder 5); und `<supertags.json>` ist der Name der Datei, in die die Ausgaben geschrieben werden. Am Schluss kommt die Liste der Dateinamen, aus denen die zu parsenden Sätze gelesen werden.

Lassen Sie den Supertagger auf den Sätzen aus Section 22 der CCGbank laufen (das ist das Dev-Set der Penn Treebank), und erzeugen Sie dann mit dem Parser CCG-Ableitungsbäume für diese Sätze. Geben Sie in Ihrer Lösung die Coverage des Parsers an (Prozentsatz der Sätze, für die ein Parsebaum gefunden wurde) sowie das Bild mit dem Parsebaum des ersten Satzes ("Influential members ...").

### Analyse der Ergebnisse (10 Punkte)

Suchen Sie sich einen Satz mit mindestens zehn Wörtern aus, den der Parser parsen kann, und annotieren Sie jeden Knoten im CCG-Ableitungsbaum mit der CCG-Kategorie, die der jeweilige Teilausdruck hat. Geben Sie den Ableitungsbaum sowie Ihre Annotationen ab. Diskutieren Sie, ob der Baum für Sie Sinn macht: Sind die Ausdrücke richtig geklammert? Machen die Kategorien Sinn? Machen die verwendeten kombinatorischen Regeln Sinn?

Beachten Sie, dass die CCGbank unäre *type changing rules* verwendet. Mit einer *type changing rule* X -> Y darf man für jeden Ausdruck der Kategorie X diesen Ausdruck auch als Kategorie Y analysieren. Ein Beispiel ist die Regel "N -> NP", mit der man bare nouns (z.B. "children") zu NPs uminterpretieren kann. In den Parsebäumen steht dann "TC:NP". Unser Parser verwendet diejenigen *type changing rules*, die in der Datei [unary_rules.txt](https://github.com/coli-saar/ccg-parser/blob/main/unary_rules.txt) aufgelistet sind. 

(Für eine ernsthafte Evaluation würde man an dieser Stelle den Parseval-f-Score ausrechnen, aber ich habe die Sätze vereinfacht, indem ich Interpunktion gelöscht habe; deshalb kann man die generierten Parsebäume nicht direkt mit den annotierten vergleichen.)

### Besseres Supertagging (30 Punkte)

Die Coverage des Parsers ist mit etwa 83% bei N = 2 nicht besonders hoch. Sie wird sich verbessern, wenn der Supertagger akkurater wird: dann bekommen die richtigen Supertags (die in den Gold-CCG-Ableitungen verwendet werden) die höchsten Scores.

Erweitern Sie das neuronale Modell (Klasse `TaggingModel` in `model.py`), um den Supertagger akkurater zu bekommen. Sie können Ihrer Kreativität freien Lauf lassen; zum Beispiel können Sie ein tieferes MLP verwenden, einen zusätzlichen Transformer auf die Sequenz der RoBERTa-Encodings anwenden, beim Training die RoBERTa-Gewichte mit trainieren usw.

Evaluieren Sie Ihr neues Modell hinsichtlich Tagging-Accuracy (im Tagger) und Parsing-Coverage (im Parser). Geben Sie Ihren Code ab und diskutieren Sie Ihr Modell und Ihre Resultate.

