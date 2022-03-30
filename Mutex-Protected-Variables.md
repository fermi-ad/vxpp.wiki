The `vwpp` library supports an experimental[^1] API which ties a variable to a specific mutex. This API enforces -- at compile time -- that the mutex is held before the variable is accessed.

## API

---

### `vwpp::MVar<class T, vwpp::Mutex& mtx>()`
### `vwpp::MVar<class T, vwpp::Mutex& mtx>(T const&)`

Creates a variable of type `T` which requires mutex `mtx` to be held before the variable can be read or written. Both the default constructor and the copy constructor are defined.

---

### `vwpp::MVar<T, mtx>.operator(Mutex::Lock<mtx>&) const` (read accessor)

Returns the value of the variable.

---

### `vwpp::MVar<T, mtx>.operator(Mutex::Lock<mtx>&, T const&)` (write accessor)

Sets the variable to the new value.

## Example

An example may make this clearer.

```c++
vwpp::Mutex mtx;

vwpp::MVar<int, mtx> intData;
vwpp::MVar<double, mtx> doubleData;

// Function which sets 'intData' to the passed parameter and
// sets 'doubleData' to 10x the passed value.

void f(int v)
{
    vwpp::Mutex<mtx> lock;

    intData(lock, v);
    doubleData(lock, (double) v * 10.0);
}
```

## Limitations

There are still serious issues with this particular interface which need to be solved. Future versions of the library should hopefully remove the loopholes.

- The read accessor returns a copy of the value, which is cheap if it is of a primitive type. If it's an object, the copy constructor is used. We return a value (rather than a reference to the underlying location) to prevent the address from leaking out to the application, allowing it to access the variable without acquiring the mutex.
- Using this with container objects (like `std::vector<>`) allows too many loopholes: subscript operators return references to underlying data; all containers have `begin()`/`end()` methods and we can't force them out of scope when the mutex is released.

---

[^1]: Experimental in that a better API may be used. Suggestions are welcome!