Complete example of asynchronous, strongly-typed query processing, in native JavaScript:

```ts
import {Pool} from 'pg'; // or from 'pg-pool'
import {QueryIterable, QueryIterablePool} from 'pg-iterator';

const pool = new Pool({/* connection details */});

interface IUser {
    id: number;
    name: string;
}

const qi = new QueryIterablePool<IUser>(pool); // strongly-typed pool container

const i = qi.query('SELECT * FROM users WHERE id < $1', [100]); //=> AsyncIterable<IUser>

try {
    for await (const row of i) {
        // "row" is strongly-typed here, as IUser
        // "qi.fields" contains all fields details from the query
        // "qi.stream" is the current stream (you can PAUSE/RESUME it)
        console.log(row);
    }
} catch(err) {
     // all connection+query errors arrive here;
     console.error(err);
     qi.release(); // release connection of an interrupted stream
}
```
