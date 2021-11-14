# Methods

## constructor( `application`, `extension`, `insideMainThread` )
Leave `application` empty if you dont want the worker to be automaticaly created.

 - `application`: *(Function|URL)* **Optional** The application (Function) to run within the worker or the worker direct file itself.
 - `extension`: *(Function)* **Optional** Function launched to extends the worker-manager (add global methods, libraries, variables, ...).
 - `insideMainThread`: *(Boolean)* **Optional** Set to `true` if the application must run in main thread (no Worker involved). Default `false`.

## async compile( `application`, `extension` )
Compile the application, manager and its extension.
That method is called by the constructor if `application` is defined or you can call it at any moment.
 - `application`: *(Function|URL)* **Optional** The application (Function) to run within the worker or the worker direct file itself.
 - `extension`: *(Function)* **Optional** Function launched to extends the worker-manager (add global methods, libraries, variables, ...).

## async run()
Run the previously compiled application.

## async transfer( `type`, `data` )
Send data as event from main thread to application
Return a promise which is resolved when the `complete` event is called within the worker.
 - `type`: *(String)* The name of the event to transfer to the worker.
 - `data`: *(Any)* **Optional** Data or content to transfer to the worker.

## clone()
Create a clone of the current thread and return it.

## close( `timeout` )
Send a close event to the worker so it can stop softly. It destroy the worker if timeout expired.
 - `timeout`: *(Number)* Milliseconds after what the worker will be forced destroyed.

## destroy()
Terminate the application immediatly.

## on( `type`, `action`, `options` )
Add event listener to the class.
 - `type`: *(String)* The name of the event to listen.
 - `action`: *(Function)* The action to run when event is dispatched.
 - `options`: *(Boolean|Object)* Prevent bubbling with `false` or make non-passive with `{ passive: false }` or make it callable once with `{ once: true }`.

## off( `type`, `action`, `options` )
Remove event listener from the class that match one or all parameters.
 - `type`: *(String)* The name of the event to remove.
 - `action`: *(Function)* **Optional** The action registered to the event.
 - `options`: *(Boolean|Object)* **Optional** The options registered to the event.

## dispatch( `type`, `options`, `callback` )
Dispatch event that match one or all parameters.
Return a `Promise`.
 - `type`: *(String)* The name of the event to remove.
 - `options`: *(Any)* **Optional** The options passed to the creation of the [`CustomEvent`](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent)
 - `callback`: *(Function)* **Optional** A callback triggered inside the event action by calling `event.complete()`.

## static createStream( `data` )
Create and return a Stream class. See [`Stream`](https://github.com/threadizer/core/wiki/Stream-Quick-Start) for more info about how to use streams.

 - `data` *(Any)* **optional** Mutable data transfered (and transferable) along pipes. Default null.

## static createPool( `thread`, `count` )
Create and return a Pool class. See [`Pool`](https://github.com/threadizer/core/wiki/Pool-Quick-Start) for more info about how to use streams.
 - `thread`: *(Threadizer)* The thread to use in the pool transfer.
 - `count` : *(Number)* **optional** The number of thread to create in the pool (default to `navigator.hardwareConcurrency` if supported or 8)