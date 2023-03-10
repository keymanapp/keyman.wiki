Very quick notes on using Chrome Dev Tools + NodeJS to debug wasm versions of Core and kmcmplib:

1. Do a debug build (see [#8393](https://github.com/keymanapp/keyman/pull/8393/files#diff-72f8dac5a826c66c2902a7253b1d3cf84c4d8d2591af3fc4488a78fa02ba55a9) for how debug builds can be setup to support debugging)
2. Install [C/C++ DevTools Support (DWARF) Chrome extension](https://chrome.google.com/webstore/detail/cc%2B%2B-devtools-support-dwa/pdcpmagijalfljmkmjngeonclgbbannb/related), per https://developer.chrome.com/blog/wasm-debugging-2020/
3. `Run node --enable-sourcemaps --inspect-brk <cmdline>`
4. In Chrome, open chrome://inspect, then open the node inspector when it is listed.
5. In order to set breakpoints in the C++ code, you will need to break on the C++ `main()` entry point in the js bootloader. The location of this can vary so YMMV, but look for `main`.

Then, it "should just work".

Refs:

* https://developer.chrome.com/blog/wasm-debugging-2019/
* https://developer.chrome.com/blog/wasm-debugging-2020/