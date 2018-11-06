Steps:
1) Build ejabberd with debug mode: make ejabberd_debug=true && make install
2) Enter the debug console
```
cd ~/my-ejabberd
./sbin/ejabberdctl start
./sbin/ejabberdctl debug
> debugger:start().
```
3)  Follow this guide http://erlang.org/doc/apps/debugger/debugger_chapter.html

4)  To connect locally, follow this https://sites.google.com/a/lookoutgaming.com/skillz-wiki/engineering/sdk-team/charles-proxy