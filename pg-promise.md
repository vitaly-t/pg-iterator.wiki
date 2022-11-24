Complete example of asynchronous, strongly-typed query processing with [pg-promise] + [RxJs].

To stream query results, [pg-promise] has a dedicated method [Database.stream],
which is great when you just want to pipe the result into another stream. But when you want
to process large data in your app, the following solution is better.

```ts
import * as pgPromise from 'pg-promise';
import {QueryIterable, QueryIterablePool} from 'pg-iterator';
import {from, finalize, Observable} from 'rxjs';

const pgp = pgPromise({/* initialization options */});
const db = pgp({/* connection details */});

// RxJs helper for completing queries safely:
function fromQuery<T>(qi: QueryIterable<T>, text: string, params?: any[]): Observable<T> {
    return from(qi.query(text, params)).pipe(finalize(() => qi.release()));
}

interface IUser {
    id: number;
    name: string;
}

const q = new QueryIterablePool<IUser>(db.$pool as any); // strongly-typed pool container

fromQuery(q, 'SELECT * FROM users WHERE id < $1', [100])
    .subscribe(row => {
        // "row" is strongly-typed here, as IUser
        // "q.fields" contains all fields details from the query
        // "q.stream" is the current stream (you can PAUSE/RESUME it)
        console.log(row);
    });
```

This will work perfectly well with the rest of your app code that uses [pg-promise], and improve the scalability
by processing large record sets separately, row by row, without overloading the process.

When using it with [Client], you should have `{allowExitOnIdle: true}` in your connection parameters.

[RxJs]:https://github.com/ReactiveX/rxjs
[pg-promise]:https://github.com/vitaly-t/pg-promise
[Database.stream]:http://vitaly-t.github.io/pg-promise/Database.html#stream
[Client]:https://node-postgres.com/apis/client
