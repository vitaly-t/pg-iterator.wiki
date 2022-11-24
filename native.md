Complete example of asynchronous, strongly-typed query processing, in native JavaScript:

```ts
import {Pool} from 'pg'; // or from 'pg-pool'
import {QueryIterable, QueryIterablePool} from 'pg-iterator';

const pool = new Pool({/* connection details */});

interface IUser {
    id: number;
    name: string;
}

const q = new QueryIterablePool<IUser>(pool); // strongly-typed pool container

const i = q.query('SELECT * FROM users WHERE id < $1', [100]); //=> AsyncIterable<IUser>

try {
    for await (const row of i) {
        // "row" is strongly-typed here, as IUser
        // "q.fields" contains all fields details from the query
        // "q.stream" is the current stream (you can PAUSE/RESUME it)
        console.log(row);
    }
} catch(err) {
     // all connection + query errors arrive here;
     console.error(err);     
} finally {
    q.release(); // release an interrupted stream
}
```

If your code throws an error or uses `break` from the iteration loop, it will interrupt the query stream, which then needs to be released manually, by calling `q.release()`, which is why we have it there.

You can always further wrap it, for cleaner reusability, similar to the [RxJs example](https://github.com/vitaly-t/pg-iterator/wiki/rxjs).

Note that if the client invokes `stream.destroy()`, it will force-close the stream and release the connection at the same time. And it can be used inside an iteration loop like a safe version of `break`:

```ts
// below will result in just one row shown:
for await (const row of i) {
    console.log(row);
    q.stream.destroy(); // closes the stream, releases the connection and ends iteration
}
```
