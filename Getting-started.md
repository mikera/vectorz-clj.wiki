### Adding vectorz-clj as a dependency

Step one is to ensure that you have set up `vectorz-clj` as a library dependency in your project.

Follow the instructions to install with Leiningen / Maven from Clojars: 

 - https://clojars.org/net.mikera/vectorz-clj

### Use/require the `core.matrix` implementation

This is needed to make the `core.matrix` API available. Often the most convenient way to do this is to add a `:use` clause in your namespace statement, e.g.

```clojure
(ns your.brilliant.namespace
  (:use [clojure.core.matrix]))
```

However you can also do this at the REPL, e.g. with

```clojure
(use 'clojure.core.matrix)
```

### Start using vectorz-clj

Once `core.matrix` is available, you can start using `vectorz-clj` directly via the core.matrix API. You can now directly use the `core.matrix` API to do whatever you like:

```clojure
(def a (array :vectorz [1 2 3])
=> #vectorz/vector [1.0,2.0,3.0]

(def M (outer-product a a))
=> #vectorz/matrix [[1.0,2.0,3.0],[2.0,4.0,6.0],[3.0,6.0,9.0]]

(mmul M a)
=> #vectorz/vector [14.0,28.0,42.0]
```

For more usage examples see the [[Examples]] page.

### Optional: setting vectorz-clj as the default core.matrix implementation

If you want to use `vectorz-clj` as the default implementation, then you can do:

```clojure
(set-current-implementation :vectorz)
```
This will ensure that the `core.matrix` functions use `vectorz-clj` matrices and vectors by default. For example, the `array` API function will now automatically return [Vectorz](https://github.com/mikera/vectorz) instances:

```clojure
(def B (array [[1 2] [3 4]]))
=> #vectorz/matrix [[1.0,2.0],[3.0,4.0]]
```

**WARNING** the default implementation is a global setting. Only do this if you are sure it won't interfere with any other code. In general, it is OK to do this in your own application code, but it's a bad idea to do it if you are writing a library that will be used by others, because it may cause conflicts with users that want to set a different `core.matrix` implementation