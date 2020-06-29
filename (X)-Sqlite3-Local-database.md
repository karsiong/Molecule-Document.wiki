## (abandon approach due to IPC not handle for non electron-forge CLI)

[Angular Electron sqlite3 Install procedure](https://morioh.com/p/70e2077b4b8e)

### Typeorm Lib Bug
**Bug 1**

Message
1. AuroraDataApiPostgresDriver was not found

Solution 1
1. .\node_modules\typeorm\browser\driver\DriverFactory.js
2. Delete unnecessary driver.

Solution 2 (Typeorm lib switch case driver not handle properly)
1. Add the connection type on `main.ts`

**Bug 2**

Message

Module not found: Error: Can't resolve 'react-native-sqlite-storage' in 'A:\RnD\004_development\molecule\node_modules\typeorm\browser\driver\react-native'

Solution
1. To .\node_modules\typeorm\browser\driver\react-native\ReactNativeDriver.js
2. Delete content of `ReactNativeDriver.prototype.loadDependencies` function (Molucule project not using it)

****Schma.ts must include in `tsconfig` and `tsconfig-serve` for the compiler found. eg: `"src/**/*.schma.ts"`.**