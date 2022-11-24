```ts
import {Pool} from 'pg';
import {QueryIterable, QueryIterablePool} from 'pg-iterator';
import {from, finalize, Observable} from 'rxjs';

const pool = new Pool({/* connection details */});

// RxJs helper for properly closing interrupted streams:
function fromQuery<T>(qi: QueryIterable<T>, text: string, params?: any[]): Observable<T> {
    return from(qi.query(text, params)).pipe(finalize(() => {
        qi.release();
    }));
}

interface IUser {
    id: number;
    name: string;
}

const qi = new QueryIterablePool<IUser>(pool); // strongly-typed pool container

fromQuery(qi, 'SELECT * FROM users WHERE id < $1', [100])
    .subscribe(row => {
        // "row: is strongly-typed here, as IUser
        // "qi.fields" contains all fields details

        console.log(row);
    });
```
