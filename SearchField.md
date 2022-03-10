The search field is a standard text field with auto suggest capabilities
and a selection model for a specific type of object. This type is defined by the
generic type argument. The main difference to other auto suggest text fields is that
the main outcome of this field is an object and not just the text entered by the
user. Another difference is how the text field automatically finds and selects the
first object that matches the text typed by the user so far. A third feature of
this control is its ability to create new instances of the specified object type if
no matching object can be found in the list of objects returned by the suggestion
provider. This last feature allows an application to let the user either pick an
existing object or to create a new one on-the-fly (but only if a new item producer
has been set).
