# Install
The project is [published on npm](https://www.npmjs.com/package/@threadizer/core) so you simply need to install it:
```
npm install @threadizer/core
```

# Usage
After what you can make your first thread pretty easily:
```javascript
import Threadizer from "@threadizer/core";

// ...

const thread = new Threadizer(( thread )=>{

	console.log("Worker initialized", thread);

	thread.on("any-event", ({ detail: data, complete })=>{

		console.log("Processing data", data);

		//...

		complete(data);

	});

});

const results = await thread.transfer("any-event", someData);

```
See more interactive examples on the [github page](https://threadizer.github.io/core/)