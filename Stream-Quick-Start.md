# Install
The project is published on npm so you simply need to install it:
```
npm install @threadizer/core
```

# Create a stream
There are two ways to create a stream:
1) Using the Threadizer class:
```javascript
import Threadizer from "@threadizer/core";

const stream = Threadizer.createStream(/* any data */);
```
2) Or calling the stream class:
```javascript
import { Stream } from "@threadizer/core";

const stream = new Stream(/* any data */)
```

# Using a stream
After what you can make your first stream pretty easily:

```javascript
import Threadizer from "@threadizer/core";

const stream = Threadizer.createStream("hello world!");

const thread = new Threadizer(( thread )=>{

	thread.on("pipe", ({ detail: data, complete })=>{

		complete([...data].reverse().join(""));

	});

});

const results = await stream.pipe(thread);
console.log(results); // Output "!dlrow olleh"
```
You can chain `pipe` calls as many as you want.