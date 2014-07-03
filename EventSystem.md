**Cleared for editing**

The goal of this page is to determine the usage of the event system. This includes the places where events should be offered and the way how to do it (look at Symfony doc for that).

### General placement of events

Events allow the inclusion of new code in existing old code without modifying it. They can be used to add features (e.g. do something when a new user is registered) or to extend the existing functionality (modify a restricted set of variables). They are NOT to be used to redefine the execution and change the behaviour of the code that hosts the events. Therefore they are not allowed to change the state of the class/object (alter it's properties).

This leads to these placements:
* before changes of persistent data
* after changes of persistent data
* before showing a new page to the user
* before form validation
* after form validation

Sometimes you want to add additional fields to a form. For this you have to modify the template, or not? No you don't have to modify it. But this goal is not easy to achieve either. Twig allows extending a template but what if two plugins are loaded at the same time that both add fields in the same form? How does that work?
The answer is straightforward: template events. These events allow for the inclusion of templates at certain places and are integrated with Twig and therefore easy to use. All you need to provide is a block at the appropriate position.

The linking between plugin templates and this block is done by database relations which are used for compiling Twig templates.

For templates follow this placement guide:
* block at the end of each form
* block at the end of each structural list (e.g. menu)
* block for the information area
* block for javascript loading area
* block for javascript initialization area

### General Usage

Now that we know where to find events, we will go into how to use them. This does not mean the technical usage but the semantic usage. It also explains when alternative solutions are at hand. 

You can use the PHP events for mere execution points of your functionality (e.g. do A when B happens) or for specific additions to the functionality providing the event. In the case of a form you could add a form field. This includes several things:

* creating template with field
* using template event (defined in templateListeners.xml in meta directory of package)
* adding code to validate the input (includes reading the parameters and throwing an exception if input invalid)
* saving the input
* assigning the input to the template (ensures that input is not lost on validation exception and is required anyway in an edit form)

All the PHP code is assigned to different events, so it is perfectly viable to have one plugin being stretched over multiple events in one class or even multiple classes. 

In some circumstances the event system falls short. That's when the promised alternative solutions come in. Such examples are the top menu or menus in general, the registration process or the search system. All these examples have in common that they are cross-package and cross-feature and therefore specific events in specific classes won't work. In these cases there will be one unit (small chunk of functionality, could be one or more classes) that manages the systems and incorporates all qualified output. Output can be registered by a package during package installation (each such system offers a package installatin plugin).

### Bringing it to life

The event system uses the EventDispatcher component of Symfony. Each controller will use the dispatcher to dispatch events as described above. Services will do the same. So far so easy. The listener part is covered by the respective bundles themselves. The listeners are defined as services in the services.yml and are connected to the events with tags.

The listeners themselves will get the provided Event object, the event name and a reference to the EventDispatcher itself. Via the EventObject they have the chance to communicate with the providing class.
