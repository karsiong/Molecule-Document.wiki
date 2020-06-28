[Angular Electron sqlite3 Install procedure](https://morioh.com/p/70e2077b4b8e)

### Typeorm Lib Bug

Message
1. AuroraDataApiPostgresDriver was not found

Solution 1
1. .\node_modules\typeorm\browser\driver\DriverFactory.js
2. Delete unnecessary driver

Solution 2 (Typeorm lib switch case driver not handle properly)
1. Add the connection type on `main.ts`

****Schma.ts must include in `tsconfig` for the compiler found**