# TOC

0. [Overview](#overview)
0. [User Guide](#user-guide)
0. [Collectors](#collectors)
0. [Functions](#functions)
0. [Data Lookup](#data-lookup)
0. [Integration](#integration)
0. [Cookbook](#cookbook)
0. [Framework](#framework)
0. [Testing](#testing)

## External resources

* [Dokumentation Metamorph (linked-swissbib)](https://swissbib.gitlab.io/metamorph-doku/)
* [Metamorph Book (work in progress, very early version)](http://b3e.net/metamorph-book/latest/)
* [Metamorph Schema](https://github.com/metafacture/metafacture-core/blob/master/metamorph/src/main/resources/schemata/metamorph.xsd)

# [Overview](https://github.com/cboehme/metafacture-kompakt/blob/master/workshop-material/metamorph-refcard.md)

## Literale verarbeiten

Die Grundoperationen von Metamorph erlauben die Selektion und Verarbeitung von
Literalen.

### Literale selektieren

Das Selektieren von Literalen ist eine Grundoperation in Metamorph. Sie
geschieht über das `<data>`-Statement. Das `source`-Attribut definiert, welche Literalnamen selektiert werden sollen:

```xml
<data source="SOURCE-PATTERN" />
```

Im `source`-Attribut muss ein vollständiger Pfad zu einem Literal inklusive
aller übergeordneten Entitäten angeben werden. Die einzelnen Elemente im Pfad
werden durch Punkte voneinander abgetrennt, beispielsweise so:
`entität1.entität2.literal`. Folgende Zeichen haben eine Sonderbedeutung:

* Das **Fragezeichen `?`** steht für ein beliebiges Zeichen. Zum Beispiel
  selektiert das Muster `ab?` alle Literalpfade mit drei Zeichen, die mit den
  Buchstaben `ab` beginnen.
* Das **Sternchen `*`** ist ein Platzhalter für beliebig viele Zeichen. Das
  Muster `ab*` selektiert bspw. alle Literalpfade die mit den Buchstaben
  `ab` beginnen.
* Das **Pipe-Symbol `|`** erlaubt es mehr als ein Muster im `source`-Attribut
  anzugeben. Der Ausdruck `ab|cd` erfasst beispielsweise alle Literale, die
  `ab` oder `cd` heißen.

### Literale umbenennen

Mit dem optionalen `name`-Attribut kann ein Ausgabename für ein Literal
festgelegt werden:

```xml
<data source="SOURCE-PATTERN" name="NAME" />
```

Im Gegensatz zum `source`-Attribut definiert das `name`-Attribut kein
Pfadmuster sondern einen einzelnen Literalnamen auch wenn der Name Punkte
enthält. Ist das `name`-Attribut nicht vorhanden, wird der ursprüngliche
Literalname verwendet.

### Literalwerte modifizieren

Im Rumpf von `<data>`-Statements kann eine Kette von Funktionen definiert werden.
Jeder empfangene Literalwert durchläuft diese Kette Funktion für Funktion. Das
Ergebnis einer Funktion ist die Eingabe der nächsten Funktion. Liefert eine
Funktion kein Ergebnis, wird die Verarbeitung abgebrochen und kein Literal
ausgegeben:

```xml
<data source="SOURCE-PATTERN">
  <case to="lower" />
  <replace pattern="REPLACE-PATTERN" with="WITH-VALUE" />
</data>
```

### Literale aufspalten

Funktionen in `<data>`-Statements können die Folgefunktion nicht nur einmal
sondern auch mehrfach aufrufen. Dies ermöglicht es, einen empfangenen Literalwert
in mehrere Literale zu zerlegen, die dann nacheinander ausgegeben werden:

```xml
<data source="SOURCE-PATTERN">
  <split delimiter="DELIMITER" />
</data>
```

### Funktionen zur Literalverarbeitung

Eine Auswahl der Funktionen, die im `<data>`-Statement verwendet werden können:

* `<regexp match="REGEXP" format="OUTPUT-STRING" />`: Wendet einen regulären
  Ausdruck auf den empfangenen Literalwert an. Wenn der Literalwert nicht von
  dem Ausdruck erfasst wird, wird die Verarbeitung abgebrochen. Ansonsten wird
  der im `format`-Attribut definierte Ausgabewert ausgegeben. Dieser kann
  _Capture Groups_ im regulären Ausdruck referenzieren (die erste geklammerte
  Gruppe bspw. über `${1}`). Ist das `format`-Argument nicht angegeben, wird der
  unveränderte Literalwert weitergegeben.
* `<trim />`: Entfernt Leerzeichen am Anfang und Ende des Literalwerts.
* `<occurrence only="PATTERN" />`: Gibt Literalwerte abhängig von der
  Reihenfolge ihres Auftretens weiter. Ist Pattern eine Zahl _n_, wird nur der
  _n_-te Literalwert weitergegeben. Alternativ ist es auch möglich die Muster
  `lessThan n` und `moreThan n` zu verwenden, um nur die ersten _n_ Literalwerte
  oder nur alle Literale nach den ersten _n_ Literalwerten weiterzuverarbeiten.
* `<split delimiter="STRING" />`: Zerlegt den empfangenen Literalwert und gibt
  jeden Teilwert einzeln an die Folgefunktion weiter.
* `<compose prefix="STRING" postfix="STRING" />`: Fügt einen Präfix- und/oder
  Suffixtext an den empfangenen Literalwert an.
* `<constant value="STRING" />`: Ersetzt den Literalwert durch einen konstanten
  Wert.
* `<equals string="STRING" />`: Setzt die Verarbeitung nur dann fort, wenn der
  Literalwert dem Wert des `string`-Attributs entspricht.

## Literale kombinieren

Um mehrere Literale zusammenzufassen, werden in Metamorph Kollektoren verwendet.
Diese sammeln die Ausgabe mehrerer `<data>`-Statements (oder untergeordneter
Kollektoren) und generieren aus den gesammelten Literalen eine Ausgabe.

### Mehrere Literale zu einem Neuen kombinieren

Der `<combine>`-Kollektor ermöglicht es, Literalwerte in Variablen zu sammeln,
die dann verwendet werden können, um den Namen und Wert des generierten
Literals zu bilden:

```xml
<combine name="NAME-${VAR2}" value="${VAR1}: ${VAR2}">
  <data source="SOURCE1" name="VAR1" />
  <data source="SOURCE2" name="VAR2" />
</combine>
```

Die `data`-Statements innerhalb des `<combine>`-Kollektors erzeugen keine
Literale, sondern legen die empfangenen Werte in Variablen ab. Diese Variablen
können dann in die `name`- und `value`-Attributen des `<combine>`-Kollektors in
der Schreibweise `${VARIABLENNAME}` eingefügt werden.

### Entitäten anlegen

Zur Gruppierung von Literalen in einer Entität kann der `<entity>`-Kollektor
verwendet werden:

```xml
<entity name="ENTITY-NAME">
  <data source="SOURCE1" />
  <data source="SOURCE2" />
</entity>
```

Der Kollektor fasst die Literale in seinem Rumpf bei der Ausgabe in eine
Entität, deren Name über das `name`-Attribut des Kollektors festgelegt ist.

## Steuern der Ausgabe von Kollektoren

In der Standardeinstellung generieren die Kollektoren eine Ausgabe, sobald alle
enthaltenen Statements mindestens einen Wert generiert haben. Die empfangenen
Werte werden nach der Ausgabe nicht zurückgesetzt. D.h. sobald ein weiterer Wert
emfpangen wird, kann eine neue Ausgabe generiert werden.

### `flushWith`: Unvollständige Kollektoren ausgeben

Alle Kollektoren unterstützen das `flushWith`-Attribut. Dieses kann ein
Pfadmuster enthalten, das ein Literal, eine Entität oder das Datensatzende
beschreibt (das Datensatzende wird mit dem Pfadmuster `record` beschrieben).
Die Verarbeitung der Werte aus dem Rumpf eines mit `flushWith` annotierten
Kollektors erfolgt erst, wenn eine Folge von Ereignissen auf das Pfadmuster im
`flushWith`-Attribut passt. In diesem Fall generiert der Kollektor eine Ausgabe
unabhängig davon, ob alle enthaltenen Statements bereits einen Wert geliefert
haben oder nicht.

### `reset`: Zurücksetzen von Kollektoren

Mit dem `reset`-Attribut kann ein Kollektor nach der Ausgabe wieder
zurückgesetzt werden. D.h. er vergisst alle bereits empfangenen Werte von den
Statements in seinem Rumpf.

[↑ TOC](#toc)

# [User Guide](https://github.com/metafacture/metafacture-core/wiki/Metamorph-User-Guide)

This document provides an introduction to the Metafacture Morph language (short: Metamorph). Metamorph is a declarative flow oriented language in which transformations of arbitrary metadata/semi-structured data can be defined using XML.

The following code snippet shows the high level organization of a Metamorph definition (See also [metamorph.xsd](https://github.com/metafacture/metafacture-core/blob/master/metamorph/src/main/resources/schemata/metamorph.xsd)).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<metamorph xmlns="http://www.culturegraph.org/metamorph"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.culturegraph.org/metamorph/metamorph.xsd"
    entityMarker="." version="2">
  <meta><!-- metadata --></meta>
  <macros><!-- macro definitions --></macros>
  <rules><!-- transformation rules --></rules>
  <maps><!-- data maps --></maps>
</metamorph>
```

The root element `<metamorph>` has two attributes: One indicates the Metamorph version the document is intended to work with; the second indicates the character used to separate entity names. Within the `<metamorph>` tag there are four sections:
The first and optional one holds metadata for the definition file. The second section - also optional - holds definition of macros.
The `<rules>` block defines the actual transformation rules.
Finally the optional `<maps>` block allows to define maps/dictionaries for lookup functionality.

## Addressing Pieces of Data

The `<data>` tag is used to receive literals. Use the `source` attribute to address the literal you want to catch. The following code would receive the value of any literal with name `literalname`, enclosed in an entity named `entityname`.

```xml
<data source="entityname.literalname" name="newName" />
```

The value is then sent to the downstream data flow element under the name `newName`. It is thus the most basic form of mapping data.

The `source` attribute also accepts wildcards. For instance the `*`-wildcard: `<data source="person*" />` would match all literals with names starting with `person`: `person_name`, `person_age`, etc.
Apart from the `*`-wildcard, the `?`-wildcard is supported. It matches exactly one arbitrary character.

Finally, sources can be concatenated using the pipe-character `|` to express a logical-or relationship: `<data source="creator|contributor" />` would match both `creator` and `contributor`. Please note that the pipe connects complete source names. It does not apply to parts or characters.

## Processing Pieces of Data

After picking up a literal, its content can be processed.
Processing steps are added inside the `<data>` tag. The following code shows an example in which the date of death of an author in the PND is extracted from the Pica records and renamed to the corresponding RDF property (for the complete mapping description see the DNB linked data service documentation).

```xml
<data name="rdaGr2:dateOfDeath" source="032Aa.a">
  <replace pattern=" " with="" />
  <regexp match="-((\d*?))$" format="${1}" />
</data>
```

In the PND, birth and death of an author are both stored in one subfield ("literal" in Metamorph speak) in the form `birth - death`. So the need for processing arises.
First we eliminate all whitespace by using a `<replace>` operation. Next we apply regular expression matching `<regexp>` and extract the first match group `${1}` corresponding to the year of death.

Please note that functions may return zero to n values. If no value is returned, the processing is stopped and nothing will be sent downstream. If for instance a `<regexp>` does not match, processing stops and there will be no `rdaGr2:dateOfDeath` in the output stream.

Read more:

* [Metamorph Functions](#functions)
* [Data Lookup](#data-lookup)
* [Integration of Java and JavaScript](#integration)
* [Metamorph Cookbook](#cookbook)

## Recursion

Pieces of data processed with Metamorph are by default sent to the `StreamReceiver` registered with Metamorph. However, there is the possibility to
send a piece of data into a feedback loop. In this case the data reenters
Metamorph just as it came from the upstream `StreamSender`. This recursion
is accomplished by prepending an `@` to the name of the data:

```xml
<data source="002@.0" name="@format">
  <!-- processing -->
</data>

<!-- catch the data -->
<data source="@format" name="dcterms:format" />
```

This pattern comes in handy when a piece of data is needed at several other
places after preprocessing. It relieves you from copying and pasting the same
preprocessing steps. It also improves efficiency as Metamorph will perform the
preprocessing only once. Be careful though not to build infinite loops by
forgetting to rename the data (removing the `@`) in the final processing step.

```xml
<!-- infinite loop: the missing name causes the literal to be again emitted as @format -->
<data source="@format" />
```

## Collecting Pieces of Data

In the case that an output depends on the values from more than one literal, we
need to collect literals. Collectors are defined under the `<rules>` tag, just
as `<data>` tags. `<data>` tags are put inside the respective collectors
to indicate which literals are to be collected.

Read more:

* [Metamorph Collectors](#collectors)
* [Metamorph Cookbook](#cookbook)

## Parameters to Metamorph Definitions

Metamorph definitions may contain parameters. They follow the pattern `$[NAME]`:

```xml
<data name="edm:rights" source="_id">
   <constant value="$[rights]" />
</data>
```

`$[rights]` in this case is a compile-time variable which is evaluated on
creation of the respective Metamorph object.
These variables in square brackets are not to be confused with the ones in curly
brackets, which are evaluated at run-time.

Compile-time variables are passed to Metamorph as a constructor parameter.

```java
final Map<String, String> vars = new HashMap<String, String>();
vars.put("rights", "CC-0");

final Metamorph metamorph = new Metamorph("morphdef.xml", vars);
```

The `<vars>` section in the Metamorph definition can be used to set defaults:

```xml
<vars>
  <var name="rights" value="CC0" />
</vars>
```

## Defining Macros

Macros can be defined within the `<macros>` tag and use the same parameter
mechanism as code within the `<rules>` tag.
Macros are called with the `<call-macro>` tag. Attributes
of the tag are used as parameters:

```xml
<macros>
  <macro name="concat-up">
    <concat delimiter=", " name="$[literal_name]">
      <data source="$[literal_name]">
        <case to="upper" />
      </data>
    </concat>
  </macro>
</macros>
<rules>
  <call-macro name="concat-up" literal_name="data1" />
  <call-macro name="concat-up" literal_name="data2" />
</rules>
```

In this case, `literal_name` serves as a parameter (the name is arbitrary). In the macro definition itself, the parameter is addressed by `$[literal_name]`.

Parameters are scoped, which means that the ones provided with the `call-macro` tag shadow global ones. Macros cannot be nested.

## Splitting Metamorph Definitions for Reuse

In a complex project setting there may be several Metamorph definitions in use,
and it is likely that they share common parts. Imagine for instance a
transformation from Marc 21 records holding data on books to RDF, and Marc 21
records holding data on authors to RDF. Both make use of a table assigning
country names to ISO country codes. Such a table should only exist once. To
accommodate for such reuse, Metamorph offers an include mechanism based on
[XInclude](http://www.w3.org/TR/xinclude/). The following snippet shows an example in which a `<map>` is included.

```xml
<!-- main metamorph definition -->
[...]
<maps>
  <include href="src/test/resources/mymap.xml" parse="xml"
    xmlns="http://www.w3.org/2001/XInclude" />
</maps>
[...]
```

```xml
<!-- mymap.xml -->
<?xml version="1.1" encoding="UTF-8"?>
<map name="island_map" xmlns="http://www.culturegraph.org/metamorph">
  <entry name="Aloha" value="Hawaii" />
</map>
```

Use the `<include>` tag from the `http://www.w3.org/2001/XInclude`
namespace to insert an external XML file into your definition. The included file
must be valid XML itself, containing syntactically valid tags from the Metamorph
namespace.

[↑ TOC](#toc)

# [Collectors](https://github.com/metafacture/metafacture-core/wiki/Metamorph-collectors)

In the case that an output depends on the values from more than one literal, we need to collect literals.
Collectors are defined under the `<rules>` tag, just as `<data>` tags. `<data>` tags are put inside the respective collectors to indicate which literals are to be collected. The following paragraphs briefly introduce the different collectors available. Note that all types of collectors except `<entity>` can be nested. Post-processing steps can be added to all types of collectors by using the `<postprocess>` tag.

For more information, see:

* [Metamorph Cookbook](#cookbook)
* [Test Cases](https://github.com/metafacture/metafacture-core/tree/master/metamorph/src/test/java/org/metafacture/metamorph/collectors)
* [Metamorph Schema](https://github.com/metafacture/metafacture-core/blob/master/metamorph/src/main/resources/schemata/metamorph.xsd)

## combine

`<combine>` is used to build one output literal from a combination of input literals. The following example for instance collects the surname and forename which are stored in separate literals to combine them according to the pattern `surname, forename`.

```xml
<combine name="gnd:variantNameForThePerson" value="${surname}, ${forename}">
  <data source="028A.a" name="surname" />
  <data source="028A.d" name="forename" />
</combine>
```
There are several important points to note: By default `<combine>` waits until at least one value from each `<data>` tag is received. If the collection is not complete on record end, no output is generated. After each output, the state of `<combine>` is reset. If one `<data>` tag receives literals repeatedly before the collection is complete only the last value will be retained.

The standard behavior of `<combine>` can be controlled with several arguments:

### flushWith

`flushWith="name"` generates output on the occurrence of any literal or entity with _name_. Variables in the output pattern which are not yet bound to a value, are replaced with the empty string. Use `flushWith="record"` to set the record end as output trigger.

### reset

`reset="false"` disables the reset after output.

### sameEntity

`sameEntity="true"` will reset the `<combine>` after each entity end and thus enforce combinations stemming from the same entities only. Note that the implementation only executes a reset if actually needed. Using `sameEntity="true"` has thus no negative impact on performance.

## concat

Collects all received values and concatenates them on record end. `flushWith="name"`
can be used to write the concatenation at the occurrence of any literal or entity _name_.

```xml
in: ("data1", "a"), ("data2", "b"), ("data2", "c"), ("data1", "d")
<concat delimiter=", " name="concat" prefix="{" postfix="}">
  <data source="data1" />
  <data source="data2" />
</concat>
out: ("concat", "{a, b, c, d}")
```

Note: The values are concatenated in the order they appear in the input and not in the order of the data sources.

## choose

Collects all received values and emits the most preferred one on record end.  Preference is
assigned according to the order the data sources appear within the `<choose>` tag.  Eligible
arguments are `sameEntity` and `flushWith`.

```xml
in: ("data1", "a"), ("data2", "b")
<choose name="data">
  <data source="data1" />
  <data source="data2" />
</choose>
out: ("data", "a")
```
If, however `("data1", "a")` was missing, the output would be `("data2", "b")`.

## group

Use it to set name, value or both only once for an entire group of data or collect (combine,
choose, etc.) tags.

## tuples

Collects literals from the enclosed sources and emits all possible combinations of them when
flushed.  The `minN` option is used to set a minimum of sources to be received.  If
less than `minN` are received no tuples are emitted.

## square

All unordered 2-tuples are constructed.

```xml
in: ("data", "a"), ("data", "b"), ("data", "c")
<square delimiter="," name="square" prefix="{" postfix="}">
  <data source="data" />
</square>
out: ("square", "{a,b}"), ("square", "{a,c}"), ("square", "{b,c}")

```

## entity

Collects literals to rearrange them as an entity. Use the argument name to assign a name to
the entity. Further arguments are `sameEntity`, `flushWith` and `reset`. Note that the `<entity>`
tag can only appear as child of the `<rules>` tag or another entity tag as it does not output
a literal.

[↑ TOC](#toc)

# [Functions](https://github.com/metafacture/metafacture-core/wiki/Metamorph-functions)

Functions take as input name-value pairs, subsequently written as `(name, value)`,
and output zero to n name-value pairs.

For more information, see also:

* [Metamorph Cookbook](#cookbook)
* [Test Cases](https://github.com/metafacture/metafacture-core/tree/master/metamorph/src/test/java/org/metafacture/metamorph/functions)
* [Metamorph Schema](https://github.com/metafacture/metafacture-core/blob/master/metamorph/src/main/resources/schemata/metamorph.xsd)

## compose

Wraps the value in a prefix and postfix.

```xml
in: ("a", "b"), ("c", "d"), ...
<compose prefix="Hello " postfix="!" />
out: ("a", "Hello b!"), ("c", "Hello d!"), ...
```
## constant

Replaces the value with a constant string.

```xml
in: ("a", "b"), ("c", "d"), ...
<constant value="V" />
out: ("a", "V"), ("c", "V"), ...
```

## count

Counts occurrences.

```xml
in: ("a", "b"), ("c", "d"), ...
<count />
out: ("a", "1"), ("c", "2"), ...
```

## regexp

Regexp matching. Returns the first occurrence of a pattern. The pattern is a Java regex
[Pattern](http://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html).

```xml
in: ("a", "baum"), ("b", "pflaume"), ("d", "apfel"), ...
<regexp match="a.m" />
out: ("b", "aum"), ("b", "aum"), ...
```

The optional format argument is used to address match groups.

```xml
in: ("a", "from 1789 to 1900"), ...
<regexp match="(\d\d\d\d) to (\d\d\d\d)" format="${1}-${2}" />
out: ("b", "1789-1900"), ...
```

## replace

Replaces a pattern with a string. The pattern is a Java regex
[Pattern](http://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html).

```xml
in: ("a", "abcde"), ("c", "efg"), ...
<replace pattern="[ace]" with="X" />
out: ("a", "XbXdX"), ("c", "Xfg"), ...
```

## setreplace

Replaces multiple strings. The mapping from string to replacement is defined in a map,
just as done in the lookup function. See also [Data Lookup](#data-lookup).

```xml
in: ("a", "written in $en"), ("c", "$es-speaking"), ...
<setreplace>
  <entry name="$en" value="english" />
  <entry name="$es" value="spanish" />
</setreplace>
out: ("a", "written in english"), ("c", "spanish-speaking"), ...
```

## substring

Extraction of a substring.

```xml
in: ("a", "012345"), ...
<substring start="3" end="5" />
out: ("a", "34"), ...
```

## lookup

Lookup and replace based on a data table. See also [Data Lookup](#data-lookup).

```xml
in: ("a", "en"), ("b", "es"), ("c", "xy") ...
<lookup>
  <entry name="en" value="english" />
  <entry name="es" value="spanish" />
</lookup>
out: ("a", "english"), ("c", "spanish"), ...
```

## whitelist

Filtering based on a whitelist. See also [Data Lookup](#data-lookup).

```xml
in: ("a", "rabbit"), ("b", "turtle"), ("c", "hamster"), ...
<whitelist>
  <entry name="hamster" />
  <entry name="rabbit" />
</whitelist>
out: ("a", "rabbit"), ("c", "hamster"), ...
```

## blacklist

Filtering based on a blacklist. See also [Data Lookup](#data-lookup).

```xml
in: ("a", "rabbit"), ("b", "turtle"), ("c", "hamster"), ...
<blacklist>
  <entry name="hamster" />
  <entry name="rabbit" />
</blacklist>
out: ("b", "turtle"), ...
```

## isbn

ISBN cleaning, checkdigit verification and transformation between ISBN 10 and ISBN 13.

## equals

Filtering based on equality.

```xml
in: ("a", "hamster"), ("b", "turtle"), ...
<equals string="hamster" />
out: ("a", "hamster"), ...
```

## not-equals

Filtering based on inequality.

```xml
in: ("a", "hamster"), ("b", "turtle"), ...
<not-equals string="hamster" />
out: ("b", "turtle"), ...
```

## htmlanchor

Create an HTML anchor tag.

## trim

Trim the value.

```xml
in: ("a", "  hamster  "), ("b", "turtle  "), ...
<trim string="hamster" />
out: ("a", "hamster"), ("b", "turtle"), ...
```
## split

Splitting based on a regexp.

```xml
in: ("data", "Oahu,Hawaii,Maui"), ...
<split delimiter="," />
out: ("data", "Oahu"), ("data", "Hawaii"), ("data", "Maui"), ...
```

## script and java

Processing the value with a JavaScript function or a Java class. See [Integration of Java and JavaScript](#integration).

## switch-name-value

Exchanges name and value.

```xml
in: ("hamster", "Rodriguez"), ("cat", "Felix"), ...
<switch-name-value />
out: ("Rodriguez", "hamster"), ("Felix", "cat"), ...
```

If you wish to set the name of the resulting named values, use the following code:

```xml
in: ("hamster", "Rodriguez"), ("cat", "Felix"), ...
<constant value="animal" />
<switch-name-value />
out: ("animal", "hamster"), ("animal", "cat"), ...
```

## normalize-utf8

UTF-8 normalization. Brings umlauts into canonical form.

## occurrence

Filtering based on occurrence.

```xml
in: ("a", "hamster"), ("b", "turtle"), ("c", "butterfly"), ...
<occurrence only="2" />
out: ("b", "turtle"), ...
```

```xml
in: ("a", "hamster"), ("b", "turtle"), ("c", "butterfly"), ...
<occurrence only="moreThan 2" />
out: ("c", "butterfly"), ...
```

[↑ TOC](#toc)

# [Data Lookup](https://github.com/metafacture/metafacture-core/wiki/Data-lookup)

A certain group of functions takes a map/dictionary as argument: `<lookup>`, `<whitelist>`, `<blacklist>` etc.
In this section, the usage of such maps will be explained. We start with a simple example of data lookup.

## Local Lookup

Take for instance an operation in which you want to replace values according to a lookup table: Value `A` maps to `print`, `B` maps to `audiovisual` an so forth. This is accomplished by the `<lookup>` function. The lookup table is defined inside the `<lookup>` tag. The following code snippet depicts this situation:

```xml
<data source="002@.0" name="dcterms:format">
  <substring start="0" end="1" />
  <lookup>
    <entry name="A" value="print" />
    <entry name="B" value="audiovisual" />
    <entry name="O" value="online" />
  </lookup>
</data>
```

## Defining Maps

The same lookup tables may be used in different places in a Metamorph definition. To enable reuse, a map/dictionary can be defined separately from the respective lookup function.
In the following listing the `<lookup>` function refers to the table using the name `material`:

```xml
<lookup in="material" />
```

To define a map, there are mainly three options (more to come in the future).

### Maps in XML

With the `<map>` tag, the contents of the map can be defined right away in the Metamorph definition.

```xml
<map name="material">
  <entry name="A" value="print" />
  <entry name="B" value="audiovisual" />
  <entry name="O" value="online" />
</map>
```

### Maps in separate text files

Sometimes it is more convenient to store mappings in a separate text file:

```xml
<filemap name="map1" files="maps/MARC-country-codes.txt" separator="\t" />
```

### Maps implemented by a Java class

The situation might arise that the data cannot be hard-coded in XML/text etc.; or at least hard-coding it would be very inconvenient. Imagine we want to resolve author IDs (> 5 Million) to author names: Putting all the ID-name mappings into the Metamorph definition file or text file is certainly _not_ desirable.
To address this issue, Metamorph allows you to load any class which implements the `Map` interface.

```xml
<javamap name="map-name" class="org.mydomain.MyMap" parameter1="xy" />
```

`Map`s can also be added to Metamorph programatically in Java:

```java
// create a Map; any object implementing Map<String, String> will do
final Map<String, String> map = new HashMap<String, String>();
map.put("one key", "first String");
map.put("another key", "another String");

// tell metamorph to use it during lookup operations
metamorph.putMap("name of map", map);
```

__Important:__ If your `Map` implementation allocates resources which need to be closed eventually (database connections etc.), let it implement the `java.io.Closeable` interface. Metamorph keeps track of all `Closable`s and will call the `close()` method upon `closeStream()`.

[↑ TOC](#toc)

# [Integration](https://github.com/metafacture/metafacture-core/wiki/Integration-of-Java-and-JavaScript)

In case the predefined functions for data processing are not sufficient, two
choices to extend Metamorph scripts with customized code are at disposal: The
first is to write a Java class. The second is to load a JavaScript file.

## Java

You may use Java classes as functions using the `<java>` tag:

```xml
<data source="data">
  <java class="org.metafacture.metamorph.functions.Compose" prefix="Hula " />
</data>
```

The class must implement the `Function` interface. For each attribute
provided in the `<java>` tag, a respective `set` method is called
right after instantiation. This mechanism correctly handles the types `String`, `boolean` and `int`. A separate class is instantiated for
each use in Metamorph definition. A `Function` may thus maintain a state. See the
[JavaDoc](https://javadoc.io/static/org.metafacture/metamorph-api/5.1.0/org/metafacture/metamorph/api/Function.html) and [code](https://github.com/metafacture/metafacture-core/tree/master/metamorph/src/main/java/org/metafacture/metamorph/functions) for more details.

## JavaScript

To invoke a JavaScript function, use the `<script>` tag as shown in the following listing:

```xml
<data source="X">
  <script file="script.js" invoke="emphasize" />
</data>
```

The `<script>` takes as arguments the path to a JavaScript file and the name
of the function to be invoked using the data as sole argument. The return value
may be any object as Metamorph will call `toString()` on it before
proceeding. The following snippet shows the file `script.js`:

```javascript
function emphasize(val) {
  return "<em>" + val + "</em>";
}
```

[↑ TOC](#toc)

# [Cookbook](https://github.com/metafacture/metafacture-core/wiki/Metamorph-Cookbook)

See also:

* [Metamorph Functions](#functions)
* [Metamorph Collectors](#collectors)

## Emitting value of A if A occurs, but "x" if A is missing

**Please note that this example is outdated:** As of Metafacture version 1.2.0 you can use the new `if`-statement to conditionally emit a value. See [this commit](https://github.com/metafacture/metafacture-core/commit/0530d6ad72ced992b479bff94d6f56bbef77bb2d) for an example.

Use `<choose>` to give preference to `A`. Add a data source for `_id` as fallback (the record ID literal `_id` is guaranteed to occur in every record).

```xml
<choose name="out">
  <data source="A" />
  <data source="_id">
    <constant value="x" />
  </data>
</choose>
```
A variation is to emit for every entity `E` the value of `A` if `A` occurs, but "x" if `A` is missing in `E`:

```xml
<choose name="out" flushWith="E">
  <data source="E.A" />
  <data source="E">
    <constant value="x" />
  </data>
</choose>
```

In this case, the fallback is `E`. Note that `<choose>` needs to be flushed with every occurrence of `E`.

## Emitting value of A whenever B occurs

**Please note that this example is outdated:** As of Metafacture version 1.2.0 you can use the new `if`-statement to conditionally emit a value. See [this commit](https://github.com/metafacture/metafacture-core/commit/0530d6ad72ced992b479bff94d6f56bbef77bb2d) for an example.

If `A` happens only once and before `B`s:

```xml
<combine name="" value="${a}" reset="false">
  <data source="A" name="a" />
  <data source="B" />
</combine>
```

Note that `reset` is set to `false` in order to retain the value of `A`.

If `A` happens only once but after `B`s, the `B`s must be delayed by buffering them:

```xml
<combine name="" value="${a}" reset="false">
  <data source="A" name="a" />
  <data source="B">
    <buffer />
  </data>
</combine>
```

## Emitting value of A whenever B *not* occurs

**Please note that this example is outdated:** As of Metafacture version 1.2.0 you can use the new `if`-statement to conditionally emit a value. See [this commit](https://github.com/metafacture/metafacture-core/commit/0530d6ad72ced992b479bff94d6f56bbef77bb2d) for an example.

```xml
<combine name="" value="${a}" reset="false">
  <data source="A" name="a" />
  <choose>
    <data source="B">
      <constant value="FOUND" />
    </data>
    <data source="_id">
      <constant value="NOTFOUND" />
    </data>
    <postprocess>
      <equals string="NOTFOUND" />
    </postprocess>
  </choose>
</combine>
```

## Avoid reset of a single value in a collector

This is a variation of "Emitting value of A whenever B occurs".

Imagine a record which stores all variant names of a person in the entity `028@`. We want to combine the name with the person ID which occurs only once per record in `003@.0`. We need to flush the collector to avoid the mixing of name parts between different name, but would like to retain the ID.

The solution is:

```xml
<combine name="name" value="${surname}${forename}, ${id}" flushWith="028@" reset="true">
  <combine name="id" value="${value}" reset="false">
    <data source="028@" />
    <data source="003@.0" name="value" />
  </combine>

  <data source="028@.a" name="surname" />
  <data source="028@.d" name="forename" />
 </combine>
```
The ID is re-emitted for every entity `028@`. The `reset="false"` in the inner `<combine>` assures that the ID is retained for the next occurrence of entity `028@`.

[↑ TOC](#toc)

# [Framework](https://github.com/metafacture/metafacture-core/wiki/Framework-User-Guide)

This page explains how to create Metafacture objects and how to assemble them to form a processing pipeline. We use as an example a simple pipeline containing a Metamorph instance.

## Building a Flow

A Flow consists of a data source, an arbitrary number of pipe elements and finally a data sink.
The individual elements are connected by calling the `setReceiver()` method. The following code snippet shows an example.

```java
// create necessary objects
final PicaReader reader = new PicaReader();
final Metamorph metamorph = new Metamorph("definition.xml");
final ListMapWriter writer = new ListMapWriter();

// connect them
reader.setReceiver(metamorph).setReceiver(writer);

// start processing
reader.read(input);
```

Note that `setReceiver()` returns
its argument, preserving the respective type. Thus the calls can be chained to
build up a pipeline as shown in the listing. Finally the processing is started
by calling the respective method on the data source/reader. The method name
depends on the reader. In the Metamorph project `read()` is used by
convention.

The following code snippet shows a few more sophisticated connection patterns, such
as adding an additional element, junctions or splitters.

```java
// adding logging
reader.setReceiver(new LogPipe()).setReceiver(metamorph).setReceiver(writer);

// adding a tee junction
reader.setReceiver(new Tee()).setReceivers(writer1, writer2);

// splitting based on a metamorph description
final Splitter splitter = new Splitter("morph/typeSplitter.xml");
reader.setReceiver(splitter).setReceiver("Tn", writer1);
splitter.setReceiver("Tp", writer2);
```

## Objects as Eventstream

```java
public interface StreamSender {
  <R extends StreamReceiver> R setReceiver(R streamReceiver);
}
```

```java
public interface StreamReceiver {
  void startRecord(String identifier);
  void endRecord();
  void startEntity(String name);
  void endEntity();
  void literal(String name, String value);
}
```

## Error Handling

If an exception occurs during the processing of a stream of records, it is back
propagated to the first element in the chain. This normally means that
processing is terminated which may not be the preferred action. Imagine
processing a million records. One normally prefers to log any error but continue
the processing.
For this reason an error handler may be registered with the Metamorph object. It
catches all exceptions occurring in the Metamorph object and below.

```java
metamorph.setErrorHandler(new MetamorphErrorHandler() {
  @Override
  public void error(final Exception e) {
    // TODO fill in your error handling code
  }
});
```

[↑ TOC](#toc)

# [Testing](https://github.com/metafacture/metafacture-core/wiki/Testing-Framework-for-Metamorph)

Testing Metamorph definition files follows a simple pattern. Given the
respective definition and an input, a specific output is expected. This can
easily be expressed in XML:

```xml
<metamorph-test version="1.0"
    xmlns="http://www.culturegraph.org/metamorph-test"
    xmlns:mm="http://www.culturegraph.org/metamorph"
    xmlns:cgxml="http://www.culturegraph.org/cgxml">
  <test-case name="My Testcase1">
    <input type="text/x-cg+xml">
      <!-- your test input goes here -->
    </input>
    <transformation type="text/x-metamorph+xml">
      <!-- the metamorph definition you want to test goes here  -->
    </transformation>
    <result type="text/x-cg+xml">
      <!-- the expected result goes here  -->
    </result>
  </test-case>
</metamorph-test>
```

As of Metafacture 3.0.0, arbitrary data formats can be used to define the input and the expected result. The only requirement is that a reader for the specified mime-type is registered in [metastream-readers.properties](https://github.com/metafacture/metafacture-core/blob/master/metamorph-test/src/main/resources/test-readers.properties).

In the example above, the Metamorph transformation was part of the test case. In real world scenarios it is much more likely that you want to test transformations in an existing file. This can be achieved by specifying a `src` attribute on the `<transformation>` element:

```xml
<metamorph-test version="1.0"
    xmlns="http://www.culturegraph.org/metamorph-test">
  <test-case name="My Testcase1">
    <input type="text/x-formeta">
      record-id {
        literal1: input-value
      }
    </input>
    <transformation type="text/x-metamorph+xml" src="path/to/metamorph/resource.xml" />
    <result type="text/x-formeta">
      record-id {
        literal1: result-value
      }
    </result>
  </test-case>
</metamorph-test>
```

By default, the test framework requires that the order of records, literal and entity keys and values is as specified in the result. You can use the `strict-*-order` attributes on the `<result>` element to relax this requirement. There is one attribute for each level of ordering:

* `strict-record-order`: The order of records emitted by the transformation must match the result data (based on their ID).
* `strict-key-order`: The order of keys must be the same for the transformation output and the result data.
* `strict-value-order`: Within equally named keys, the order of values must be the same.

## Integrate with JUnit

How to integrate such a test definition written in XML into JUnit? JUnit feeds
on Java classes. Thus we need to provide such a class as a binding point:

```java
import org.metafacture.metamorph.test.MetamorphTestSuite;
import org.metafacture.metamorph.test.MetamorphTestSuite.TestDefinitions;
import org.junit.runner.RunWith;

@RunWith(MetamorphTestSuite.class)
@TestDefinitions({"My Testcase1.xml", "My Testcase2.xml"})
public final class MyTest {/*bind to xml test*/}
```

The `RunWith` annotation instructs JUnit to let `org.metafacture.metamorph.test.MetamorphTestSuite` handle the testing.
Use the `TestDefinitions` annotation to tell `MetamorphTestSuite` were to look
for tests. If no such annotation is found, `MetamorphTestSuite` looks for an XML
file with the same name as the binding class. The XML files are expected to be
located in the same folder as the binding class. The rationale is that both
belong together and separating them would be confusing. Collocating the XML
files with the class files is causing trouble with some build environments,
though. In the case of Maven, there is a straightforward remedy. Add the following code to your POM:

```xml
<testResources>
  <testResource>
    <directory>src/test/java</directory>
    <excludes><exclude>**/*.java</exclude></excludes>
  </testResource>
  <testResource>
    <directory>src/test/resources</directory>
  </testResource>
</testResources>
```

Here is an example test output in Eclipse:

![screenshot](https://github.com/metafacture/metafacture-core/wiki/img/junit.png)

The root element is the binding class. Its children are the XML files, with the actual
tests as leafs.

[↑ TOC](#toc)