Welcome to the RXJS-operator wiki!
Some important RXJS Operators
* Merge (Combinational operator)
* Concat
* CombineLatest
* MergeMap
* SwitchMap
* ConcatMap
* ExhaustMap
* WithLatestMap
* ForkJoin 

**# 1) Merge (Combinational operator)**
   It is a combinational operator that takes multiple observables and combines them into one observable that emits whenever any source emits value.
`
merge($obs1,$obs2,$obs3).subscribe((res)=>{console.log(res)});

merge(of(1,2),of(3,4)).subscribe((res)=>{
console.log(res);
});
output= 1 ,2 ,3 ,4

`