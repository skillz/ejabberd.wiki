Here is how you run tests:

## Integration
First you must build with these configurations:
```
#!/bin/bash

./autogen.sh
./configure --prefix=$HOME/my-ejabberd --enable-all
make ejabberd_debug=true
```

* Then run this from the ejabberd root directory.  It could take...a while.
  * `CT_BACKENDS=mysql,mnesia rebar ct suites=ejabberd groups=mysql,mnesia`
  * This runs tests against mysql and mnesia only.  No PostreSQL or Riak.
* Then, run `open logs/index.html` to see the test report in a nice pretty html format.

## Unit
Coming soon to theaters near you.