![[3d-projection.png|342]]
One magical application of [projective geometry](projective-geometry), with incantations like
```scheme
;;; Assuming the origin point at the center of the screen,
;;; x, y = 1 at the right and upper edge respectively,
;;; and positive z stretching away from the viewer.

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
