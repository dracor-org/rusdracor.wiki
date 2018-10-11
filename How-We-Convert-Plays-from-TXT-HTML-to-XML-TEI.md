# Elevator Pitch
We take a play from one of our sources and convert it to TEI. For example: http://az.lib.ru/o/ostrowskij_a_n/text_0130.shtml was converted to https://raw.githubusercontent.com/dracor-org/rusdracor/master/tei/ostrovsky-les.xml.

Overview over our corpus: https://dracor.org/rus

# Sources
Our sources are:
* Wikisource (ru.wikisource.org)
* Библиотека Максима Мошкова (lib.ru)
* Русская виртуальная библиотека (rvb.ru)
* Интернет-библиотека Алексея Комарова (ilibrary.ru)
* СовЛит (ruthenia.ru)

Plays we convert have to be **in modern orthography** and have to provide information on the **print source** that was used as original for the scan. In the TEI document, the bibliographic record will go into:
```xml
<bibl type="originalSource">
  <title>…</title>
```
