This Appian plugin can be used to generate HTML and XML.

It can be used wherever there's a need to generate either HTML or XML dynamically.

Use cases include:
* HTML generation
  * HTML email content
  * dynamic HTML reports
* XML generation
  * content interacting with an external service
  * providing dynamic input to a plugin

On alternative to this plugin is to concatenate text. However, that comes with potential problems.

By **escaping characters by default rather than by exception**, the function provided by this represent a better abstraction that minimises the effort and risk compared to using text concatenation and selectively calling functions such as _toHtml_. It also provides a mechanism for less error-prone content generation, by automatically opening and closing tags and attributes.
 