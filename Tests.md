# Required Reading
These links will get you familiar with the erlang `ct` (common test) framework.  It takes alot of magic away from all of the tests.
* https://learnyousomeerlang.com/common-test-for-uncommon-tests
* http://erlang.org/documentation/doc-10.0-rc1//lib/common_test-1.16/doc/html/run_test_chapter.html

Here is how you run tests:

# Integration
First you must build with these configurations:
```
#!/bin/bash

./autogen.sh
./configure --prefix=$HOME/my-ejabberd --enable-all
make ejabberd_debug=true
```

## Full Suite
* Run this from the ejabberd root directory.  It could take...a while.
  * `CT_BACKENDS=mysql,mnesia rebar ct suites=ejabberd groups=mysql,mnesia`
  * This runs tests against mysql and mnesia only.  No PostreSQL or Riak.
* Then, run `open logs/index.html` to see the test report in a nice pretty html format.

## Single Test
When running the full suite and you see a failure in the HTML from the full suite, it will appear as something like this:
```
71	ejabberd_SUITE	muc_single	muc_service_disco_items	< >	120.000s	FAILED	{timetrap_timeout,{suite,recv_presence,530}}
Set room config: [{persistentroom,true}]
```

This means that the case: `muc_service_disco_items` failed in the group: `muc_single` under the suite: `ejabberd`.

To run the individual test:
* Run this from the ejabberd root directory.  It shouldn't take so long.
  * `CT_BACKENDS=mysql,mnesia rebar ct suites=ejabberd groups=<GROUP> cases=<CASE>`
  * Where...
    * GROUP is the group that failed.  In our case from above its `muc_single`
    * CASE is the case that failed.  In our case from above its `muc_service_disco_items`
  * Putting them together you should run:
    * `CT_BACKENDS=mysql,mnesia rebar ct suites=ejabberd groups=muc_single cases=muc_service_disco_items`

* Some tests may fail because of 'timeout'.  To shorten iteration locally, change the timeout value in `test/ejabberd_SUITE.erl` line 47
# Unit
Coming soon to theaters near you.

# Debugging ct Tests
* It often isn't helpful to run the debugger on these integration tests.
* Instead, printing is the current recommended approach, unfortunately.
* It is easiest to use `ct:pal("<message>")`, then go to the failing test under the tests page from above.
* You should see your message printed between the messages sent!