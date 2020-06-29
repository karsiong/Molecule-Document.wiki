# Advanced IndexedDB For angular

[Library page](https://www.npmjs.com/package/@ngx-pwa/local-storage)

## Manual installation
```shell
# For Angular 10:
npm install @ngx-pwa/local-storage@10

# For Angular 9:
npm install @ngx-pwa/local-storage@9

# For Angular 8:
npm install @ngx-pwa/local-storage@8
```

****Do not use ng add to install, must use NPM with version 9 due to angular CLI use in this project**

## StorageMap Approach
**Service**
```shell
import { StorageMap } from '@ngx-pwa/local-storage';
 
@Injectable()
export class YourService {
  constructor(private storage: StorageMap) {}
}
```
**Class Function**
```shell
class StorageMap {
  // Write
  set(index: string, value: any): Observable<undefined> {}
  delete(index: string): Observable<undefined> {}
  clear(): Observable<undefined> {}
 
  // Read (one-time)
  get(index: string): Observable<unknown> {}
  get<T>(index: string, schema: JSONSchema): Observable<T> {}
 
  // Observe (version >= 9)
  watch(index: string): Observable<unknown> {}
  watch<T>(index: string, schema: JSONSchema): Observable<T> {}
 
  // Advanced
  size: Observable<number>;
  has(index: string): Observable<boolean> {}
  keys(): Observable<string> {}
}
```

