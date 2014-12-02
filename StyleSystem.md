**Cleared for editing**

This page has the goal to determine how the style system will work.

IMPORTANT: The particular usage of different elements (controllers, templates, events, etc.) will be determined during early implementation to evaluate what works and what doesn't. Therefore this general idea will remain open until that time.

# Layout

Each style will provide a main layout with a minimum of required blocks. In each of those blocks will be a call to a service of the style system that gathers all template output for that particular block.

Each bundle with templates needs a TemplateService that utilizes the provided events as a listener to render the templates and add their output to the event object. This event object will then be used to collect the output of all bundles for that block. With this solution it is quite easy to implement the style system without sacrificing it's potency.
