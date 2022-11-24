Complete example of asynchronous, strongly-typed query processing with [RxJs]:

```ts
import {Pool} from 'pg'; // or from "pg-pool"
import {QueryIterable, QueryIterablePool} from 'pg-iterator';
import {from, finalize, Observable} from 'rxjs';

const pool = new Pool({/* connection details */});

// RxJs helper for running queries safely:
function fromQuery<T>(qi: QueryIterable<T>, text: string, params?: any[]): Observable<T> {
    return from(qi.query(text, params)).pipe(finalize(() => {
        qi.release(); // release in case stream was interrupted
    }));
}

interface IUser {
    id: number;
    name: string;
}

const qi = new QueryIterablePool<IUser>(pool); // strongly-typed pool container

fromQuery(qi, 'SELECT * FROM users WHERE id < $1', [100])
    .subscribe(row => {
        // "row" is strongly-typed here, as IUser
        // "qi.fields" contains all fields details from the query
        // "qi.stream" is the current stream (you can PAUSE/RESUME it)
        console.log(row);
    });
```

Note that above we created a helper for [RxJs], because a query stream can be interrupted with any row-limiting operator, like `take`, etc. otherwise, you could just use `from(qi.query(text, params))` directly, and it will work the same.

[RxJs]:https://github.com/ReactiveX/rxjs

