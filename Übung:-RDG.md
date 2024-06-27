### Vorbemerkung

Verwenden Sie in dieser Übung Alto, um mit RTG- und RDG-Grammatiken zu
arbeiten. Details finden Sie im Alto-Wiki: [RTG](https://github.com/coli-saar/alto/wiki/TreeAutomata) / [RDG](https://github.com/coli-saar/alto/wiki/RDG).


### Reguläre Baumsprachen (40 Punkte)

Betrachten Sie die kontextfreie Grammatik $G_1$ mit den folgenden
fünf Produktionsregeln und dem Startsymbol $A$:

$$A \rightarrow A ~ A ~ | ~ A ~ B ~ | ~ B ~ A ~ | ~ B ~ B
\qquad B \rightarrow c$$

1. Geben Sie eine RTG $G_2$ über der Signatur $\Sigma =
   \\{ a|_2, f|_2, b|_1, c|_0 \\}$ an, deren Sprache genau die Parsebäume
   von $G_1$ enthält. 
  
   *Hinweise zur Notation:* $a|_2 \in \Sigma$ bedeutet, dass das Symbol $a$
   in $\Sigma$ die Arität 2 hat. Ich schreibe der Klarheit halber
   die Knotenlabels im Parsebaum mit Kleinbuchstaben. Diese können Sie
   als Terminalsymbole in Ihrer RTG verwenden, so dass Sie für die
   Nichtterminalsymbole weiterhin Großbuchstaben verwenden können.
2.  Wir nennen einen Baum *lokal rechtsgeklammert*, wenn
  jeder Knoten im Baum, der eine rechte Schwester hat, höchstens ein
  Kind hat. Geben Sie jeweils ein Beispiel für einen lokal
  rechtsgeklammerten und einen nicht lokal rechtsgeklammerten Baum aus
  $L(G_2)$ an.
3. Geben Sie eine reguläre Baumgrammatik $G_3$ an, deren
  Sprache genau die lokal rechtsgeklammerten Bäume über $\Sigma$
  enthält. Sie können mit zwei Nichtterminalsymbolen
  auskommen. Achten Sie darauf, dass $L(G_3)$ auch Bäume enthält, die
  nicht in $L(G_2)$ sind.
4. Geben Sie eine reguläre Baumgrammatik $G_4$ an mit $L(G_4)
   = L(G_2) \cap L(G_3)$. 
  
   *Hinweis:* Analog zur
   Produktkonstruktion beim Schnitt von endlichen Automaten können Sie
   für die Nichtterminale von $G_4$ Paare von Nichtterminalen aus $G_2$
   und Nichtterminalen aus $G_3$ nehmen und dann die Regeln von $G_4$
   aus Paaren von Regeln in $G_2$ und $G_3$ bauen.


### CCG und RDG (30 Punkte)

Betrachten Sie die CCG-Grammatik $G_5$, bestehend aus den
Regeln $>$, $<$, ${>}\mathbf{B}$, ${<}\mathbf{B}$ und
${<}\mathbf{B}{\times}$ und dem folgenden Lexikon:
   
$$    
   a : A/A \qquad b : B \backslash B
   \qquad c : B \backslash A \qquad d : A \qquad e : S \backslash B
   $$
  
   Das Startsymbol der Grammatik ist $S$. 
   
1. Geben Sie CCG-Ableitungen für
   die Strings $acde$, $adce$ und $acabdbe$ an.
  
2. Die folgende RDG-Grammatik $G_6$ (mit Startsymbol $S$) ist
   ein Versuch, eine zu $G_5$ schwach äquivalente RDG-Grammatik anzugeben. 
   Die Idee ist, dass die Valenz- und Wortstellungsinformationen der
   einzelnen lexikalischen Kategorien in den RDG-Regeln nachgebaut
   worden sind: Der RDG-Lexikoneintrag für $e$ verlangt z.B. ein
   Argument $B$ auf der linken Seite und gibt ein $S$ zurück, genau
   wie es die Kategorie $S \backslash B$ in der CCG-Grammatik angibt.

   Überprüfen Sie, ob $G_5$ und $G_6$ wirklich die gleiche Sprache
   beschreiben. Wenn nein, geben Sie einen String an, der in der einen,
   aber nicht der anderen Sprache liegt.   
   
$$
   \begin{array}{rcl}
    A &\rightarrow &\langle a, 01 \rangle(A)\\
    B &\rightarrow &\langle b, 10 \rangle(B)\\
    B &\rightarrow &\langle c, 10 \rangle(A)\\
    A &\rightarrow &\langle d, 0 \rangle\\
    S &\rightarrow &\langle e, 10 \rangle(B)
   \end{array}$$


3. Erklären Sie, woran es liegt, dass $G_5$ mehr Strings
   beschreibt als $G_6$. Wie bringen Sie dieses Ergebnis mit der
   Tatsache in Einklang, dass CCG und TAG schwach äquivalent sind und
   jede TAG als RDG dargestellt werden kann?


### TAG und RDG (30 Punkte)

Geben Sie eine RDG-Grammatik an, die zu Ihrer schweizerdeutschen
TAG-Grammatik aus der 1. Übung äquivalent bezüglich der Übersetzung
von TAG-Ableitungsbäumen in Dependenzbäume ist. Die Features, die Sie
in der 1. Übung verwendet haben, können Sie für diese Aufgabe
ignorieren.

Falls Sie noch keine korrekte schweizerdeutsche Grammatik
geschrieben haben sollten, können Sie meine Grammatik aus dem Moodle nehmen.