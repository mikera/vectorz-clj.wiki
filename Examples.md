Here are some examples of using `vectorz-clj` with the `core.matrix` API. These examples assume that you have `use`d the key `core.matrix` namespaces and set `vectorz-clj` to be the default implementation as follows:

```clojure
(use 'clojure.core.matrix)
(use 'clojure.core.matrix.operators)  ;; for +, -, * etc.
(set-current-implementation :vectorz)
```

### Example 1: basic vector operations

```clojure
(def v (array [1 2 3]))
; => #<Vector3 [1.0,2.0,3.0]>

(* v 2)
; => #<Vector3 [2.0,4.0,6.0]>

(+ v 1)
; => #<Vector3 [2.0,3.0,4.0]>

(join v v)
; => #<JoinedVector [1.0,2.0,3.0,1.0,2.0,3.0]>

(dot v v)
; => 14.0
```