## Description
After add and update on MySQL Angular does not show the data change.

## Reason
Angular keeps scanning these; angular does not know the data change
1. event
2. async pipe
3. on push

## Result
**Expected**

(Change) --> (load) --> (Show)

**Reality**

(Show) --> (load) --> (change) or (load) -- (Show) --> (change)

randomly call!!

## Solution

We need to let angular know the data change and **FORCE** the data flow sequence as expected.

`Async - Await` was used to solve this problem

## Example coding

**add**
```shell
  sql_add_header(name:string,title:string,addr:string,hp:string,email:string,bkn:string,ba:string){
      let filter = [name,title,addr,hp,email,bkn,ba];
      return new Promise(resolve => {
        this.pool.query('INSERT INTO INV_header_book (header_name,title,addr,hp,email,bkn,ba) VALUES (?,?,?,?,?,?,?)',filter,
              function (err, result, fields) {
                if (err) throw err;
                if(result)
                  resolve(true);
                else
                  resolve(false);
        });
      });
  }
```
**load**
```shell
  sql_headerbook_load(){
    let headerbook: HeaderBook[] = [];
    return new Promise(resolve => {
      this.pool.query('SELECT * FROM INV_header_book', function (err, data, fields) {
          if (err) throw err;
            Object.keys(data).forEach(function(key) {
              var row = data[key];
              headerbook.push({
                id: row.id,
                header_name: row.header_name,
                title: row.title,
                addr:row.addr,
                hp: row.hp,
                email: row.email,
                bkn: row.bkn,
                ba: row.ba
              });
            });
            if(data)
              resolve(true);
            else
              resolve(false);
        });
      this.headerbook.next(headerbook);
    });
  }
```
**Call after data change (Here also force flow add then load)**
```shell
  async add_sql_header(name:string,title:string,addr:string,hp:string,email:string,bkn:string,ba:string){
    if(this.chk_input(name))
      return;
    if(this.chk_input(title))
      return;
    if(await this.sql.sql_add_header(name,title,addr,hp,email,bkn,ba)){
      if(await this.sql.sql_headerbook_load())
        this.addmodal.closeAll();
    }
  }
```