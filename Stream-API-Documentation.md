# Methods

## constructor( `data` )
 - `data`: *(Any)* **Optional** The data that will be transferred (and maybe mutated as your wish) along all pipes.

## pipe( `thread` )
Ask the stream to transfer its data to a `Threadizer` instance.
Return a promise, resolved when the thread completed the pipe event.

 - `thread` *(Threadizer)* The thread to which the data is sent.