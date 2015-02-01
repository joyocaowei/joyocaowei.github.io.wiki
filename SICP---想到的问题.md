##### 取消自定义的函数

``` lisp
1 ]=> (cons 1 2)    
;Value: (1 . 2)

1 ]=> (define (cons a b) (+ a b))
;Value: cons

1 ]=> (cons 1 2)
;Value: 3

1 ]=> (unbind-variable (the-environment) 'cons)
;Value: #t

1 ]=> (cons 1 2)
;Value: (1 . 2)
```