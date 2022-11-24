Complete example of asynchronous, strongly-typed query processing with [RxJs]:

```ts
import {Pool} from 'pg'; // or from 'pg-pool'
import {QueryIterable, QueryIterablePool} from 'pg-iterator';
import {from, finalize, Observable} from 'rxjs';

const pool = new Pool({/* connection details */});

// RxJs helper for completing queries safely:
function fromQuery<T>(qi: QueryIterable<T>, text: string, params?: any[]): Observable<T> {
    return from(qi.query(text, params)).pipe(finalize(() => qi.release()));
}

interface IUser {
    id: number;
    name: string;
}

const q = new QueryIterablePool<IUser>(pool); // strongly-typed pool container

fromQuery(q, 'SELECT * FROM users WHERE id < $1', [100])
    .subscribe(row => {
        // "row" is strongly-typed here, as IUser
        // "q.fields" contains all fields details from the query
        // "q.stream" is the current stream (you can PAUSE/RESUME it)
        console.log(row);
    });
```

Note that above we created a helper for [RxJs], because a query stream can be interrupted with any row-limiting operator, like `take`, etc. otherwise, you could just use `from(q.query(text, params))` directly, and it will work the same.

It gets even simpler when using a [Client] object:

```ts
import {Pool} from 'pg'; // or from 'pg-pool'
import {QueryIterableClient} from 'pg-iterator';
import {from} from 'rxjs';

interface IUser {
    id: number;
    name: string;
}

const pool = new Pool({/* connection details */});

(async function () {
    const client = await pool.connect();
    const q = new QueryIterableClient<IUser>(client); // strongly-typed client container

    const s = q.query('SELECT * FROM users WHERE id < $1', [100]);

    from(s).subscribe(row => {
        console.log(row);
    });
})();
```

When using it with [Client], you should have `{allowExitOnIdle: true}` in your connection parameters.

[RxJs]:https://github.com/ReactiveX/rxjs
[Client]:https://node-postgres.com/apis/client

