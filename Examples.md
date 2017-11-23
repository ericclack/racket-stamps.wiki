```
Welcome to DrRacket, version 6.10.1 [3m].
Language: racket/base, with debugging [custom]; memory limit: 400 MB.
> (circle)
#<procedure:...rivate/shape.rkt:33:6>
> (circle [s 0.5])
. . s: undefined;
 cannot reference an identifier before its definition
> (circle [s 0.5])
. . s: undefined;
 cannot reference an identifier before its definition
> (require "adjustments.rkt")
> (circle [s 0.5])
. . s: undefined;
 cannot reference an identifier before its definition
> (circle [saturation 0.5])
#<procedure:...rivate/shape.rkt:33:6>
> ((circle [saturation 0.5]))
. . ...rivate/shape.rkt:33:6: arity mismatch;
 the expected number of arguments does not match the given number
  expected: 1
  given: 0
> (circle [saturation 0.5])
#<procedure:...rivate/shape.rkt:33:6>
> ((circle [saturation 0.5]) identity)
#<procedure:...rivate/shape.rkt:34:8>
> (define bmp (make-bitmap (100) (100)))
. . make-bitmap: undefined;
 cannot reference an identifier before its definition
> (require "path-record.rkt")
> (define pr (new path-record%))
> (((circle [saturation 0.5]) identity) pr)
ctx-adj: #(struct:adjustment #<array #(3 3) #[1 0 0 0 1 0 0 0 1]> 0 0 0 1)

in combine-adjustments with #(struct:adjustment #<array #(3 3) #[1 0 0 0 1 0 0 0 1]> 0 0 0 1)
 and deltas: (#(struct:color-delta 0 0.5 0 0))adj: #(struct:adjustment #<array #(3 3) #[1 0 0 0 1 0 0 0 1]> 0 0.5 0 1)

'()
> (send pr get-paths-count)
1
> 
```