# Simple time check with [dchester/jsonpath](https://github.com/dchester/jsonpath)

`jsonpath` is dchester/jsonpath `jsonpath-rs` is freestrings/jsonpath's native addon for NodeJs

### NodeJs

* NodeJS: 11.0


```bash
$..book[?(@.price<30 && @.category==fiction)] (loop 100000)

Rust - select: 

real	0m1.339s
user	0m1.339s
sys	0m0.000s

NodeJs - jsonpath - query: 

real	0m5.809s
user	0m6.273s
sys	0m0.037s

NodeJs - jsonpath-rs - select:

real	0m2.899s
user	0m3.108s
sys	0m0.020s
```

#### selector, compile

```bash
Rust - selector: 

real	0m0.978s
user	0m0.978s
sys	0m0.000s

Rust - compile: 

real	0m1.735s
user	0m1.731s
sys	0m0.004s

NodeJs - jsonpath - query: 

real	0m5.927s
user	0m6.372s
sys	0m0.064s

NodeJs - jsonpath-rs - selector: 

real	0m1.483s
user	0m1.690s
sys	0m0.022s

NodeJs - jsonpath-rs - compile: 

real	0m2.706s
user	0m2.918s
sys	0m0.012s
```