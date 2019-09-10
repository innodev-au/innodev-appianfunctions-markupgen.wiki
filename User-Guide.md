The usage pattern is as follows:
* Use the ``MarkupGen_html_newElem`` function to generate as many HTML elements.
  * This produces an intermediate representation.
  * Nest as many elements as needed
  * For the contents of an element, you may pass another element, an Appian primitive such as text or number, or an array combining any of those.
* As a final step, use ``MarkupGen_html_toText``. This produces text with all the content
  * For input, you may provide an element, an Appian primitive such as text or number, or an array combining any of those.

Note that for XML generation, the pattern is the same. All you need to do is to use the functions that start with ``MarkupGen_xml`` instead.