# General 

Following the principle of "separation of concerns" kvlang enables a clean
separatation of the user interface definition,"the dashboard", from the
rest of the code, "the engine". However, when the user interface is
configurable, kvlang is inadequate. Rather than create a *.kv / *.py mix
the following method that uses the
[pyexpander](http://pyexpander.sourceforge.net/ "preprocessor") module let
us do "everything" within the kvlang file.

For comments contact [ixew](https://github.com/wexi).

# Software versions

The following has been tested with kivy 1.10.0 (400) and pyexpander 1.8.0
(1).


# project.py pieces

  * Since pyexpander.expand() output goes to sys.stdout we need to capture it.
  * Thanks to kivy.lang Builder use of kivy.context we can modify the Builder instance.

``` python
from kivy.context import get_current_context
from kivy.lang.builder import Builder, BuilderBase

from copy import copy
from contextlib import contextmanager
from StringIO import StringIO
from pyexpander.lib import expand

# ...

class ExpanderBuilder(BuilderBase):
    def __init__(self, app, builder):
        super(BuilderBase, self).__init__()
        self.app = app
        self.files = builder.files
        self.dynamic_classes = builder.dynamic_classes
        self.templates = builder.templates
        self.rules = builder.rules
        self.rulectx = builder.rulectx

    def load_string(self, string, **kwargs):
        config = self.app.config
        out = StringIO()
        with redirect_stdout(out):
            expand(string, external_definitions={'config': config})
        output = out.getvalue()
        out.close()
        return super(ExpanderBuilder, self).load_string(output, **kwargs)


class ProjectApp(App):
    def __init__(self):
        super(ProjectApp, self).__init__()
        context = copy(get_current_context())
        context['Builder'] = ExpanderBuilder(self, Builder)
        context.push()

    def build(self):
        context = get_current_context()
        context.pop()
        return super(ProjectApp, self).build()
```

# project.kv example

``` text
$py(many = config.getint('general', 'devices'))

ScreenManager:
$for(x in range(many))
    Device:
        prev: g$(((x-1) % many) + 1).name
        name: g$(x + 1).name
        next: g$(((x+1) % many) + 1).name
$endfor\
```

Having two devices the builder load_string() would get the following
expanded input:

``` text
ScreenManager:
# ...
    Device:
        prev: g2.name
        name: g1.name
        next: g2.name

    Device:
        prev: g1.name
        name: g2.name
        next: g1.name
```
