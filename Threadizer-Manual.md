# Good to know (worker or main thread)
The word `application` refer to the function you wrote and gave to run into the thread.

In your application, `self` refer to the current context: `worker` or `window` if running on main-thread.

You can access the global variable `thread` within your application code which also contains the methods `on()`, `off()`, `dispatch()` and `transfer()`.
