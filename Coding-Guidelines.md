Uniform coding style helps ease code ownership among multiple developers.

In general, follow the [PEP8](https://www.python.org/dev/peps/pep-0008/) coding guidelines.

In addition to PEP8, follow the additional guidelines:

* Use underscores to separate words in non class names
* Avoid putting multiple statements on a single line.
* Never use `from <name> import *`. 
As this is [considered harmful](https://docs.python.org/3.1/howto/doanddont.html#at-module-level) 
to the code base.
Use import methods that explicitly link the imports and modules.
* Adhere to `numpydoc` docstring standards.

A good example of code can be found 
[here](https://gist.github.com/nateGeorge/5455d2c57fb33c1ae04706f2dc4fee01).