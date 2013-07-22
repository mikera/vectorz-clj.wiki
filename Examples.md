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

### Example 2: mutating a vector

```clojure
;; vectorz-clj vectors are mutable by default. This is a double-edged sword: 
;; normally you should not mutate vectors as it can introduce extra
;; complexity and concurrency-related issues. However the features are there
;; if you need them. All core.matrix API functions that mutate their operands
;; are clearly indicated with a "!" at the end of the name.

(def v (array (range 10)))
; => #<Vector [0.0,1.0,2.0,3.0,4.0,5.0,6.0,7.0,8.0,9.0]>

(def s (subvector v 2 5))
; => #<ArraySubVector [2.0,3.0,4.0,5.0,6.0]>

;; this mutates both s and v, since s is a view over a subvector of v!
;; this is why you need to be careful with mutation!!
(fill! s 3.0)
; s => #<ArraySubVector [3.0,3.0,3.0,3.0,3.0]>
; v => #<Vector [0.0,1.0,3.0,3.0,3.0,3.0,3.0,7.0,8.0,9.0]>
```