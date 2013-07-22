### Adding vectorz-clj as a dependency

Step one is to ensure that you have set up `vectorz-clj` as a library dependency in your project.

Follow the instructions to install with Leiningen / Maven from Clojars: 

 - https://clojars.org/net.mikera/vectorz-clj

### Require the vectorz-clj code in your source file

This is needed to load the `vectorz-clj` implementation, and optionally provide a convenient alias for the functions in `mikera.vectorz.core`. Usually the easiest way to do this is to add the `vectorz-clj` require in your namespace statement, e.g.

```clojure
(ns your.brilliant.namespace
  (:require [mikera.vectorz.core :as v]))
```

However you can also do this at the REPL, e.g. with

```clojure
(require 'mikera.vectorz.core)
```