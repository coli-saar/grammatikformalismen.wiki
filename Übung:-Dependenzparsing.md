### Übersicht

In dieser Übung implementieren Sie einen graphbasierten neuronalen Dependenzparser im Stil von [Dozat & Manning 2016](https://arxiv.org/abs/1611.01734) und evaluieren ihn auf der Universal-Dependencies-Baumbank.

Sie implementieren Ihren Parser in Python, mithilfe der [Pytorch](https://pytorch.org/)- und [Huggingface](https://huggingface.co/)-Bibliotheken. Den größten Teil des Codes habe ich schon für Sie geschrieben; Sie müssen jetzt noch ein vernünftiges Modell zum Bewerten der Kanten implementieren.

Sie sollten damit rechnen, dass das Training Ihres Parsers ziemlich viel Zeit kostet. Wenn Sie keinen Zugang zu einem Computer mit einer schnellen Grafikkarte haben, können Sie auf einem Compute-Server der Fachrichtung oder auf [Google Colab](https://colab.research.google.com/) rechnen. Wenn Sie keinen LST-Account für die Server haben, können Sie per Mail an die Systemgruppe (help@lst) einen beantragen.

Geben Sie in jeder Teilaufgabe einen Screenshot der Lernkurve auf Weights & Biases ab. Eine [Lernkurve](https://wandb.ai/mostafaibrahim17/ml-articles/reports/A-Deep-Dive-Into-Learning-Curves-in-Machine-Learning--Vmlldzo0NjA1ODY0) stellt die Trainingsschritte auf der x-Achse dar und die Akkuratheit oder den Loss auf der y-Achse. Typischerweise vergleicht man dabei die Akkuratheit auf den Trainings- und den Test- oder Validierungsdaten.

Den kommentierten Code für Ihre Lösung geben Sie natürlich auch ab.


### Installation (20 Punkte)

Mit den folgenden Schritten installieren Sie die nötige Software für die Übung:

1. Laden Sie [den Basis-Parser](https://github.com/coli-saar/grammatikformalismen/tree/main/graph-dependency-parser) aus dem Github-Repository herunter.
2. Legen Sie sich am besten in Ihrer Python-Distribution (z.B. [Anaconda](https://docs.anaconda.com/miniconda/miniconda-install/)) ein [neues Environment](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) an. Ich empfehle Python 3.9 oder 3.10.
3. Aktivieren Sie Ihr Environment und installieren Sie die aktuelle Version von [Pytorch](https://pytorch.org/). (Sie müssen auf der Webseite etwas nach unten scrollen.)
4. Installieren Sie die restlichen Abhängigkeiten: `pip install -r requirements.txt`.
5. Legen Sie sich auf [Weights & Biases](https://wandb.ai/) einen kostenlosen Account an und [loggen Sie sich ein](https://docs.wandb.ai/quickstart) (`wandb login`).
6. Kopieren Sie die Datei `config-example.yml` nach `config.yml`.

Starten Sie `python main.py`. Dies trainiert den Basis-Parser; es sollten keine Fehlermeldungen auftreten.

Einige Anmerkungen dazu:

- W&B ist ein kostenloses Standardwerkzeug, um den Fortschritt des Trainingsprozesses zu verfolgen. Sie können in Ihrem W&B-Dashboard alle Trainings-Runs anschauen, die Sie in diesem Projekt gemacht haben - egal, auf welchem Computer Sie trainiert haben.
- Die meiste Arbeit passiert im Modul `min_train.py`. Diese Datei lädt die Trainings- und Testdaten von Huggingface herunter, kümmert sich ums Preprocessing, führt das Training durch und evaluiert das Modell nach jeder Epoche. Ich möchte in diesem Sonderfall gerne sicherstellen, dass mein Code nicht weitergegeben wird, und habe ihn deshalb [obfuskiert](https://de.wikipedia.org/wiki/Obfuskation_(Software)).
- In der Konfigurationsdatei `config.yml` können Sie eine ganze Reihe von Projektparametern setzen, z.B. den Namen Ihres W&B-Projekts (`wandb_project`) sowie eine Reihe von Hyperparametern. Schauen Sie mal in die Datei hinein, dort sind die einzelnen Parameter kurz dokumentiert.
- Sie können mit den Parametern `limit_train` und `limit_dev` auch festlegen, wie viele Trainingsinstanzen in jeder Trainingsepoche maximal verarbeitet werden und auf wie vielen Development-Instanzen nach jeder Epoche evaluiert wird. Damit können Sie testen, ob Ihr Programm läuft (vor allem, wenn Sie Batchsize 1 gewählt haben und das Training sehr langsam ist). Natürlich wird die Akkuratheit sinken, wenn Sie wenig Trainingsdaten verwenden.
- Wenn Sie auf einem Server mit mehreren GPUs rechnen, können Sie mit dem Eintrag `cuda_device: "0"` die GPU auswählen; ersetzen Sie dabei die 0 mit der Nummer der GPU. Beachten Sie die Anführungszeichen.
- Wenn Sie `main.py` nicht fehlerfrei laufen lassen können, aber vorher alles korrekt installiert haben, melden Sie sich bitte umgehend auf Moodle, damit wir Ihnen helfen können.

### Der vorimplementierte Parser

Die vorimplementierte Version des Parsers lädt die [Universal-Dependencies](https://universaldependencies.org/)-Baumbank [en_ewt](https://universaldependencies.org/treebanks/en_ewt/index.html) von Huggingface herunter. Der Parser wird auf den Trainingsdaten trainiert und auf den Development-Daten evaluiert.

Bei der Evaluation werden zwei Werte gemessen, die Sie auch in den Kurven auf W&B wiederfinden:

- Die _root accuracy_ ist der Anteil der Knoten, für die das Parsingmodell dem richtigen Vaterknoten die höchste Wahrscheinlichkeit zugewiesen hat. An diesem Punkt hat der Parser noch nicht versucht, einen kompletten Baum zu berechnen; die Evaluation schaut sich für jeden Knoten nur die Scores für alle möglichen Väter an und überprüft, ob der richtige Vaterknoten den höchsten Score bekommen hat.
- Für den _unlabeled attachment score (UAS)_ berechnet der Parser den Dependenzbaum mit dem höchsten Gewicht (wie in der Vorlesung diskutiert) und berechnet den Anteil aller Knoten, die den richtigen Vater bekommen haben. UAS wird typischerweise etwas höher sein als Root Accuracy, weil der Chu-Liu-Edmonds-Algorithmus Querbezüge zwischen den verschiedenen Vater-Entscheidungen herstellt.

Das vorimplementierte Parsingmodell finden Sie in der Klasse `MlpParsingModel` in `simplemodel.py`. Es erhält als Input einen Tensor *x*, der für jedes Token in jedem Satz des aktuellen Batch die Identität des Tokens enthält; alle möglichen Tokens im Eingabevokabular sind durchnumeriert, und der Tensor enthält jeweils diese Nummer.

Das Modell wendet dann [XLM-RoBERTa](https://arxiv.org/abs/1911.02116) auf die Eingabesätze an und berechnet einen Tensor der Form (bs, seqlen, 768). Dabei ist _bs_ die Batchsize ist und _seqlen_ die maximale Länge eines Satzes im aktuellen Batch; RoBERTa gibt 768-dimensionale Vektoren als Embeddings aus.

Auf jedes Token wird ein trainierbares [MLP](https://en.wikipedia.org/wiki/Multilayer_perceptron) angewendet, das die RoBERTa-Embeddings auf die Dimension `mlp_dim` herunterprojiziert, die Sie als Parameter angeben können (Default 500). Schließlich werden die Projektionen von je zwei Tokens multipliziert und ergeben für jedes Tokenpaar einen numerischen Score. Diese letzte Multiplikation führt das Beispielprogramm effizient mit der Funktion [einsum](https://rockt.github.io/2018/04/30/einsum) durch. Das Modell gibt einen Tensor der Form (bs, seqlen, seqlen) zurück; der Eintrag `scores[b,i,k]` repräsentiert den Score der Kante von i nach k für den b-ten Satz im aktuellen Batch.


### Dozat & Manning für Batchsize 1 (60 Punkte)

Das einfache Modell kommt auf einen UAS von ca. 84, was nicht ganz schlecht ist, aber Sie können ihn verbessern. Dazu ersetzen Sie meine Klasse `MlpParsingModel` durch Ihre eigene Klasse und verwenden diese in `main.py`. Implementieren Sie in Ihrer Klasse das Kantenscoring-Modell von Dozat & Manning; [Dozats Kommentare zu den Gutachten](https://openreview.net/forum?id=Hk95PK9le&noteId=H1ktB1bXg) zum Paper enthalten nützliche Klärungen.

Im wesentlichen funktioniert das Modell wie folgt:

- Extrahieren Sie aus den XLM-RoBERTa-Embeddings jedes Tokens Vektoren `H_head` und `H_dep` mithilfe eines MLPs. Die Outputdimension $d$ des MLP können Sie sich überlegen; der Artikel von D&M dokumentiert, welche Dimensionen dort verwendet wurden. Sie brauchen separate MLPs für die Kopf- und Dep-Repräsentation.
- Berechnen Sie für jedes Paar eines potenziellen Vaters $i$ und eines potenziellen Kindes $j$ einen Score für die Kante: `H_head[i].T * U1 * H_dep[j] + H_head[i].T * u2`. U1 ist eine $d \times d$-Matrix, und u2 ist ein $d$-dimensionaler Vektor; ihre Einträge sind lernbare Parameter des Modells. Stellen Sie sicher, dass `H_head` und `H_dep` die richtigen Formen haben, damit die [Matrixmultiplikationen](https://pytorch.org/docs/stable/generated/torch.matmul.html) alle funktionieren; am Ende sollte pro Paar $i,j$ eine einzelne Zahl als Score herauskommen.

Achten Sie darauf, dass die `forward`-Methode Ihrer Klasse zwei Tensoren als Eingabe nimmt, nämlich `x` von der Form (bs, seqlen) und `attention_mask` von der Form (bs, seqlen). Beide Eingaben werden von meinen obfuskierten train-Skript aus den Trainings- bzw. Development-Daten erzeugt. Ihre Methode muss einen Tensor von der Form (bs, seqlen, seqlen) zurückgeben, der die paarweisen Scores enthält. Die Assertions über die Tensor-Shapes aus meinem Beispielcode werden Ihnen helfen, Probleme mit Shapes frühzeitig zu erkennen und zuzuordnen.

Wenn Sie für die Parameter `U1` und `u2` die [Parameter](https://pytorch.org/docs/stable/generated/torch.nn.parameter.Parameter.html)-Klasse von Pytorch verwenden, müssen Sie darauf achten, dass Parameter-Objekte von Pytorch nicht automatisch initialisiert werden. In der Praxis verwendet man [uniform\_](https://pytorch.org/docs/stable/nn.init.html#torch.nn.init.uniform_) oder [xavier\_uniform\_](https://pytorch.org/docs/stable/nn.init.html#torch.nn.init.xavier_uniform_); siehe auch [diese Forumsdiskussion](https://discuss.pytorch.org/t/how-are-layer-weights-and-biases-initialized-by-default/13073/4).

Implementieren Sie das Modell von D&M zunächst für Batchsize 1. Sie müssen dafür die Batchsize in config.yml auf 1 setzen. Dies erlaubt Ihnen, sich auf die grundlegende Logik des Modells zu konzentrieren, ohne immer die Batch-Dimension mitdenken zu müssen.


### Dozat & Manning für höhere Batchsizes (20 Punkte)

Sie werden sehen, dass Ihr Programm zwar funktioniert, aber sehr langsam lernt. Erweitern Sie es daher auf höhere Batchsizes. Aus Effizienzgründen lohnt es sich, wenn Sie die Matrixmultiplikationen für alle Elemente im Batch gleichzeitig durchführen. Sie können dafür die Funktionen matmul und [einsum](https://rockt.github.io/2018/04/30/einsum) genauer anschauen; ggf. brauchen Sie hier und da [transpose](https://pytorch.org/docs/stable/generated/torch.transpose.html) oder [view](https://pytorch.org/docs/stable/generated/torch.Tensor.view.html).


### Evaluation und Erweiterungen

Evaluieren Sie jede Variante Ihres Modells und geben Sie Screenshots der Lernkurven auf W&B zum Originalmodell und Ihrer D&M-Implementierung ab. 

Wenn Sie noch etwas Zeit und Lust haben, können Sie das Modell noch verfeinern und erweitern. Hier sind ein paar Ideen:

- Komplexeres Modell für die Kantenscores, z.B. mit tieferen MLPs oder noch einem Transformer.
- Probieren Sie verschiedene Hyperparameter aus und schauen Sie, wie sich damit die Lerndynamik und das Ergebnis verändern.
- Probieren Sie andere Sprachen oder UD-Baumbanken aus. Sie sollten sich aber auf Sprachen beschränken, die von [XLM-RoBERTa](https://arxiv.org/abs/1911.02116) unterstützt werden.
- Trainieren Sie die Parameter von XLM-RoBERTa beim Training mit; aktuell werden diese am Ende der `__init__`-Funktion eingefroren, um das Training schneller zu machen.

Viel Spaß!


### Hinweis für Google Colab

Wenn Sie die Übung in Google Colab benutzen, kann es passieren, dass die folgende Fehlermeldung angezeigt wird:

```
ValueError: BuilderConfig UniversaldependenciesConfig(name='en_ewt', version=2.7.0, data_dir=None, data_files=None, description='A Gold Standard Universal Dependencies Corpus for English, built over the source material of the English Web Treebank LDC2012T13 (https://catalog.ldc.upenn.edu/LDC2012T13).') doesn't have a 'trust_remote_code' key.
raise ValueError(f"BuilderConfig {builder_config} doesn't have a '{key}' key.")
```

Versuchen Sie in diesem Fall, die korrekten Versionen der nötigen Bibliotheken dem Befehl

```
!pip install --force-reinstall -r requirements.txt
```

zu installieren (statt `!pip install -r requirements.txt`). Sie müssen danach Colab neu starten.

(Vielen Dank an Tianchi Gu für den Hinweis!)

