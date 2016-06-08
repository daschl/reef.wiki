Reef provides benchmarks in the `benches` directory. Since reefs goal is to run on stable rust and benchmarks right now can only be run on unstable it is recommended to run them with `rustup run nightly` like so:

```
$ rustup run nightly cargo bench --bench=wheel
       Fresh libc v0.2.11
       Fresh linked-list v0.0.3
       Fresh bit-vec v0.4.3
       Fresh winapi-build v0.1.1
       Fresh winapi v0.2.7
       Fresh num-traits v0.1.32
       Fresh num-integer v0.1.32
       Fresh num-iter v0.1.32
       Fresh kernel32-sys v0.2.2
       Fresh num v0.1.32
       Fresh time v0.1.35
       Fresh chrono v0.2.22
       Fresh reef v0.1.0 (file:///Users/daschl/code/rust/reef)
     Running `/Users/daschl/code/rust/reef/target/release/wheel-077f26ae3f48cbd6 --bench`

running 2 tests
test insert_one_timer ... bench:          54 ns/iter (+/- 13)
test remove_one_timer ... bench:          33 ns/iter (+/- 9)

test result: ok. 0 passed; 0 failed; 0 ignored; 2 measured
```