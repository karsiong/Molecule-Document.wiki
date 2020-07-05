# Implement to Electron

**Install API package**

`npm install mysql`

[API function](https://www.npmjs.com/package/mysql)

Must use `remote` from Electron API to require mysql instead of using import.

**Reason**

Angular(Frontend) --> Backend (Node/http.post/electron API) --> Server

In molecule project, we have electron API as a bridge (remote).

**Method 1**

Remote global variable on index.html
```shell
......
<body>
<script>
var remote = require('electron').remote;
</script>
.....
</body>
```
**Method 2 (programmatic also Molecule used)**

electron.service.ts
```shell
import { remote } from 'electron';
......
@Injectable({
  providedIn: 'root'
})
export class ElectronService {
 remote: typeof remote;
 ......
 constructor() {
   this.remote = window.require('electron').remote;
 }
 .....
}
```
app.component.ts
```shell
import { ElectronService } from './core/services';
.....
export class AppComponent {
 connection: any;
 constructor(
    private electronService: ElectronService
 ){
     let mysql = this.electronService.remote.require('mysql'); //require mysql with electron remote
      this.connection = mysql.createConnection({
          host     : 'xxxxxxx.com',
          port     :  3306,
          user     : 'xxxxx',
          password : 'xxxxx',
          database : 'xxxxxx'
        });

      this.connection.connect((err) => {
          if (err) {
              console.log('error connecting', err);
          }else{
              console.log("connection was a success ");
              this.connection.query('UPDATE test_tb SET asda = 510 WHERE test_tb.id = 3');
              this.connection.end();
              console.log("connect end ");
          }
      });
  }
}

```
## Issue to solve in future

****Issue timeout when connecting too long time**

**Solution found**

using pool connection with config
```shell
        connectTimeout  : 60 * 60 * 30000,
        acquireTimeout  : 60 * 60 * 30000,
        timeout         : 60 * 60 * 30000,
````
**It will happen again after hot reload due TCP connect overflood just recompile it**

**if using a single connection, MySQL not support to idle it may need pulse connection setinterval and clearinterval**
 




