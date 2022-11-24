```ts
import {Pool} from 'pg';
import {QueryIterablePool} from 'pg-iterator';
import {from finalize, Observable} from 'rxjs';

const pool = new Pool({/* connection details */});

const qi = new QueryIterablePool(pool);

// RxJs helper for properly closing interrupted streams:
function fromQuery<T>(text: string, params?: any[]): Observable<T> {
    return from(qi.query(text, params)).pipe(finalize(() => {
        qi.release();
    }));
}

fromQuery('SELECT * FROM users WHERE id = $1', [123]).subscribe(row => {
    // qi.fields contains all the fields
    console.log(row); // print row
});
```
