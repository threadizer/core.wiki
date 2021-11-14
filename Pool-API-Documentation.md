# Methods

## constructor( `thread`, `count` )
 - `thread`: *(Threadizer)* The thread to use in the pool transfer.
 - `count` : *(Number)* **optional** The number of thread to create in the pool (default to `navigator.hardwareConcurrency` if supported or 8)

## transfer( `type`, `data` )
Send data as event to an available thread in the pool.
Dont forget to call the `complete` callback inside the thread to free it in the pool.
 - `type`: *(String)* The name of the event to transfer to the worker.
 - `data`: *(Any)* **Optional** Data or content to transfer to the worker.

## clone()
Return a clone of this pool.
