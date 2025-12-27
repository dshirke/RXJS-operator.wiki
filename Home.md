Welcome to the RXJS-operator wiki!
Some important RXJS Operators
* Merge (Combinational operator)
* Concat (Combinational operator)
* CombineLatest
* MergeMap
* SwitchMap
* ConcatMap
* ExhaustMap
* WithLatestMap
* ForkJoin 

**# 1) Merge (Combinational operator)**
   It is a combinational operator that takes multiple observables and combines them into one observable that emits whenever any source emits value.

_merge($obs1,$obs2,$obs3).subscribe((res)=>{console.log(res)});_

_merge(of(1,2),of(3,4)).subscribe((res)=>{_
_console.log(res);_
_});_
_output= 1 ,2 ,3 ,4_

Error behaviour
* errors immediately
* unsubscribes from remaining streams

**# 2) Concat (Combinational operator)**
    It is a combinational operator that joins multiple Observables sequentially.
    It subscribes to the first Observable, waits for it to complete, then subscribes to the next, and so on.
    Only one Observable is active at a time.

_    Observable A -> Observable B -> Observable C_

_ concat(of(1,2),of(3,4)).subscribe((res)=>{_
_console.log(res);_
_});_
_output= 1 ,2 ,3 ,4_

