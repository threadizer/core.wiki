# Install
The project is published on npm so you simply need to install it:
```
npm install @threadizer/core
```

# Creating
There are two ways to create a stream:
1) Using the Threadizer class:
```javascript
import Threadizer from "@threadizer/core";
// ...
const stream = Threadizer.createPool(thread, 4);
```
2) Or calling the stream class:
```javascript
import { Pool } from "@threadizer/core";
// ...
const pool = await new Pool(thread, 4);
```

# Usage
After what you can make your first pool pretty easily:

```javascript
import Threadizer from "@threadizer/core";

const thread = await new Threadizer(( thread )=>{

	thread.on("any-event", async ({ detail, complete })=>{

		console.log(detail.any);

		complete();

	});

});

const pool = new Pool(thread, 4);

pool.transfer("any-event", { any: "data" });

```
Dont forget to call the `complete` callback within the thread to free it in the pool.