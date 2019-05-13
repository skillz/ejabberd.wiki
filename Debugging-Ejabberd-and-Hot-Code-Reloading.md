## Debugging

The ejabberd debugger is useful, but sometimes confusing to access and use.  In this example, I am going to debug the `send_stanza` ejabberdctl/http api call.

- First, compile and install ejabberd in debug mode.
    - `make debug=true && make install`
- Next, cd to the install directory
    - `cd ~/my-ejabberd/`
- Open a debug console into the server
    - For erlang: `./sbin/ejabberdctl debug`
    - For elixir: `./sbin/ejabberdctl iexdebug`
- Next, we need to open up the debugger
    - `debugger:start().`
-  Now, to actually debug the code I load the module that is the 'entry point' and the module that I want to debug.  The debugger does not hit the code section without first hitting the entry point I've discovered.
    - Module -> Interpret -> Go to `<ejabberd git dir>/src`
    - For my example I loaded `mod_admin_extra.erl` and the `ejabberd_muc_room.erl` files.
- Set the breakpoints on the `send_stanza` function, and in the `send_wrapped` methods in their respective files.
- Run the command to trigger them
    - In this case, I used `./sbin/ejabberdctl send_stanza <to> <from> <stanza>`
- The first breakpoint should be hit, seen in the main monitor window.  Double clicking the process opens the file.
    - Click continue
- In the main monitor window the muc_room process should be hit now, double clicking that process should open the debugger on the breakpoint, and the rest should continue as normal!

## Tracing through iex
Tracing sometimes his helpful to see how things work on a running system.  Don't do this in prod, but qa is fine.
* Start the `dbg` module
  * `:dbg.start`
* Tell `dbg` to print to the console.
  * `:dbg.tracer(:process, {fn (msg, _) -> :io.format("~p\n", [msg]) end, []})`
* Add a function to trace, of any airty
  * `:dbg.tpl(:mod_roster, :process_subscription, '_', [])`
* Get traces from all processes:
  * `:dbg.p :all, :c`
* Once you're done, be sure to stop the `dbg` module
  * `:dbg.stop_clear`

## Hot Code Reloading

### Method 1:  Commandline Compile
- Enter the debug console
- You must compile `.erl` file using the [c/2](http://erlang.org/doc/man/c.html#c-2) function, which will also reload the module code into the server
    - You must include all of the required headerfile locations for that module.
```
cd("<ejabberd_path>/src/").
c(mod_muc_room, [{i, "<ejabberd_path>/include/"}, 
                 {i, "<ejabberd_path>/deps/xmpp/include/"}, 
                 {i, "<ejabberd_path>/deps/fast_xml/include/"}]).
```

- If you wish to also compile it with debuggability, then you must include the `debug_info` option

```
cd("<ejabberd_path>/src/").
c(mod_muc_room, [{i, "<ejabberd_path>/include/"}, 
                 {i, "<ejabberd_path>/deps/xmpp/include/"}, 
                 {i, "<ejabberd_path>/deps/fast_xml/include/"},
                 debug_info]).
```

### Method 2:  Commandline Load
- The [l/1](http://erlang.org/doc/man/c.html#l-1) function loads precompiled beam code into the server.
    -  First, `make` the server.  `make debug=true` if you want to debug live.
    - Enter the debug console
```
cd("<ejabberd_path>/ebin").
l(mod_muc_room).
```

Either of these methods loads the code into the server.