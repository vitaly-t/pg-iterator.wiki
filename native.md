Complete example of asynchronous, strongly-typed query processing, using JavaScript native syntax:

```ts
import {Pool} from 'pg'; // or from "pg-pool"
import {QueryIterable, QueryIterablePool} from 'pg-iterator';

const pool = new Pool({/* connection details */});

interface IUser {
    id: number;
    name: string;
}

const qi = new QueryIterablePool<IUser>(pool); // strongly-typed pool container

(async function() {
    const data = qi.query('SELECT * FROM users WHERE id < $1', [100]);

    for await (const row of data) {
        // "row: is strongly-typed here, as IUser
        // "qi.fields" contains all fields details

        console.log(row);
    }
})();
```
