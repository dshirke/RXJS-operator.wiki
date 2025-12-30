Welcome to the RXJS-operator wiki!
Some important RXJS Operators
* Merge (Combinational operator)
* Concat (Combinational operator)
* CombineLatest (Combinational operator)
* MergeMap (Higher order mapping operator)
* SwitchMap
* ConcatMap
* ExhaustMap
* WithLatestMap
* ForkJoin
* Zip

### **# 1) Merge (Combinational operator)**
It is a combinational operator that takes multiple observables and combines them into one observable that emits whenever any source emits value.

`_merge($obs1,$obs2,$obs3).subscribe((res)=>{console.log(res)});_`

`_merge(of(1,2),of(3,4)).subscribe((res)=>{_`
`_console.log(res);_`
`_});_`
`_output= 1 ,2 ,3 ,4_`

Error behaviour
* errors immediately
* unsubscribes from remaining streams

### **# 2) Concat (Combinational operator)**
It is a combinational operator that joins multiple Observables sequentially.
It subscribes to the first Observable, waits for it to complete, then subscribes to the next, and so on.
Only one Observable is active at a time.

_ Observable A -> Observable B -> Observable C_

_ concat(of(1,2),of(3,4)).subscribe((res)=>{_
_console.log(res);_
_});_
_output= 1 ,2 ,3 ,4_

### **# 3) CombineLatest (Combinational operator)**
It is a combinational operator that combines the latest emitted value from each observable and emits whenever any observable emits (after all have emitted once)

Commonly can be used for
* Forms(multiple inputs)
* filters + search text
* UI state aggregation
* livedashboards

_**Form fields**_
_combineLatest([_
  _username.valueChanges,_
  _password.valueChanges_
_]).subscribe(([u, p]) => {_
  _this.isValid = u.length > 3 && p.length > 6;_
_});_

_**Button + state**_
_combineLatest([_
  _fromEvent(button, 'click'),_
  _state$_
_]).subscribe(([_, state]) => {_
  _console.log(state);_
_});_

_**Search + filters**_
_combineLatest([_
  _searchText$,_
  _category$,_
  _sort$_
_]).pipe(_
  _switchMap(([text, cat, sort]) =>_
    _fetchResults(text, cat, sort)_
  _)_
_).subscribe();_

_**Object syntax**_
_combineLatest({_
  _user: user$,_
  _settings: settings$_
_}).subscribe(({ user, settings }) => {_
  _console.log(user, settings);_
_});_

**NOTE - IT EMITS ARRAY AND TAKES ARRAY**

### **# 3) MergeMap (Higher order mapping operator)**

MergeMap is a higher-order mapping operator that
takes each value from a source variable
maps it to a new observable
subscribes to all of them immediately(in parallel)
merges their output into one stream.

When to use mergeMap
1. When we want parallel execution
1. order does not matter
1. each value triggers asyn work
1. high throughput is desired
1. Http requests for list
1. background tasks