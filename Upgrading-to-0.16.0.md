Upgrading from version 15 should be pretty straightforward and your application should work with no to minimal changes required.

## Updating dependencies & fixing build
Update dependencies in ``package.json``. Don't be alarmed, most of these are just a `PATCH` versions and some have moved from `dependencies` to `devDependencies`.
```diff
  "devDependencies": {
+    "babel-eslint": "10.0.1",
+    "enzyme": "3.7.0",
+    "enzyme-adapter-react-16": "1.7.0",
+    "enzyme-to-json": "^3.3.5",
+    "eslint": "5.9.0",
+    "eslint-config-prettier": "3.3.0",
+    "eslint-plugin-jasmine": "2.10.1",
+    "eslint-plugin-jest": "22.1.2",
+    "eslint-plugin-prettier": "3.0.0",
+    "eslint-plugin-react": "7.11.1",
+    "ima-examples": "^0.16.0-alpha.1",
+    "ima-gulp-tasks": "^0.16.0-alpha.5",
+    "jest": "23.6.0",
+    "prettier": "1.15.3"
  },
  "dependencies": {
+    "body-parser": "1.18.3",
+    "compression": "1.7.3",
+    "express": "4.16.4",
+    "express-http-proxy": "1.5.0",
+    "helmet": "3.15.0",
+    "ima": "0.16.0-alpha.10",
+    "ima-server": "0.16.0-alpha.1",
+    "method-override": "3.0.0",
+    "multer": "1.4.1",
+    "prop-types": "15.6.2",
+    "react": "16.6.3",
+    "react-dom": "16.6.3",
-    "jest-serializer-enzyme": "1.0.0",
-    "react-test-renderer": "16.2.0",
  }
```

### Updating Jest config
First add path to a new jest setup file which we called ``jest.setup.js`` into `setupFiles` array in ``jest.conf.json``. After that add new `snapshotSerializers` field with `["enzyme-to-json/serializer"]` value, which loads module, which converts Enzyme wrappers into format compatible with Jest snapshots.
```diff
  "setupFiles": [
     "ima/test.js",
     "ima/polyfill/imaLoader.js",
     "ima/polyfill/imaRunner.js",
+    "<rootDir>/jest.setup.js"
   ],
+  snapshotSerializers": ["enzyme-to-json/serializer"]
```
The content of ``jest.setup.js`` is as follows.
```js
const enzyme = require('enzyme');
const Adapter = require('enzyme-adapter-react-16');

enzyme.configure({ adapter: new Adapter() });
```

### Updating ``gulpFile.js``
Optionally, you can update `gulpFile.js` with a new path to our custom optional gulp tasks folder.
```diff
  module.exports = require('ima-gulp-task-loader')(
    ['./node_modules/ima-gulp-tasks/tasks', './app/gulp/tasks'],
    [
      './node_modules/ima-gulp-tasks/tasks',
      './node_modules/ima-examples/tasks',
+     './app/gulp/tasks'
    ],
    gulpConfig
  );
```

## Using new features
For more information about new features and how to incorporate them into your application follow these links to the official documentation.
