In order to operate over a numeric range, we have the `for`
form. However, sometimes you want an iterator; for instance when using
`icollect` or `accumulate`, you can't use `for` directly; you need
something like this:

```fennel
(fn range [...]
  (let [(lower upper step)
        (match (values (select :# ...) ...)
          (0) (values 0 (/ 1 0) 1)
          (1 ?upper) (values 0 ?upper 1)
          (2 ?lower ?upper) (values ?lower ?upper 1)
          _ ...)
        next (if (= step 0)
                 (fn [_ x]
                   (when (not= upper lower)
                     x))
                 (< step 0)
                 (fn [_ x]
                   (let [x (+ x step)]
                     (when (> x upper)
                       x)))
                 (fn [_ x]
                   (let [x (+ x step)]
                     (when (< x upper)
                       x))))]
    (values next nil (- lower step))))
```

This iterator supports infinite ranges (limited by Lua number precision), negative and stepped ranges:

```fennel
(icollect [v (range) :until (= v 10)] v) ; => [0 1 2 3 4 5 6 7 8 9]
(icollect [v (range 10)] v)              ; => [0 1 2 3 4 5 6 7 8 9]
(icollect [v (range 1 5)] v)             ; => [1 2 3 4]
(icollect [v (range 1 -5)] v)            ; => []
(icollect [v (range -1 5)] v)            ; => [-1 0 1 2 3 4]
(icollect [v (range -1 -5)] v)           ; => []
(icollect [v (range -5 -1)] v)           ; => [-5 -4 -3 -2]
(icollect [v (range -5 -1 -1)] v)        ; => []
(icollect [v (range -1 -5 -1)] v)        ; => [-1 -2 -3 -4]
(do (var n 0)
    (icollect [v (range -1 -5 0)
               :until (= n 10)]
      (do (set n (+ n 1))
          v)))                   ; => [-1 -1 -1 -1 -1 -1 -1 -1 -1 -1]
(do (var n 0)
    (icollect [v (range -5 -1 0)
               :until (= n 10)]
      (do (set n (+ n 1))
          v)))                   ; => [-5 -5 -5 -5 -5 -5 -5 -5 -5 -5]
(do (var n 0)
    (icollect [v (range -5 0 0)
               :until (= n 10)]
      (do (set n (+ n 1))
          v)))                   ; => [-5 -5 -5 -5 -5 -5 -5 -5 -5 -5]
(icollect [v (range 0)] v)       ; => []
(icollect [v (range 0 0)] v)     ; => []
(icollect [v (range 0 0 0)] v)   ; => []
```
