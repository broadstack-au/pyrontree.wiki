I was having a look into the [pyron](https://github.com/cswinter/pyron/tree/main) library and it's a 'ron' (JSON like) specific wrapper of PyO3 (which does the mapping between Rust and Python). 
In the PyO3 [docos'](https://pyo3.rs/main/class) it states some restrictions:

"To integrate Rust types with Python, PyO3 needs to place some restrictions on the types which can be annotated with #[pyclass]. In particular, they must:"

1. Have no lifetime parameters
- the id_tree library thankfully doesn't have lifetime parameters.

2. Have no Generic parameters 
- this wouldn't be too hard to overcome since we are working only with python Structs, but the id_tree source code would need to be updated.

3. Implement Send
- [Send](https://doc.rust-lang.org/nomicon/send-and-sync.html) would be an added challenge as it apparently uses 'unsafe' rust components that ensure the data can be happily sent between threads (according to the doco python does this willy nilly), which I haven't touched.

This approach seems to be way outside my league atm... I'll keep poking around tho.

