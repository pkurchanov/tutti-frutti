![[3d-projection.png|342]]
One magical application of [projective geometry](projective-geometry), with incantations like
```scheme
;;; TODO: state the coordinate system assumed

(define (focal-length fov)
  (/ 1
     (tan (/ fov
             2))))

(define (x-prime focal-length fov)
  (/ (* focal-length x)
     z))

(define (y-prime focal-length fov)
  (/ (* focal-length y)
     z))
```
